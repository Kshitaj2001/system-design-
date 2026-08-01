# Scaling WebSockets to Millions of Connections

The design so far quietly assumed "everyone editing a given document
connects to the same server." That's actually fine *within* one document
(bounded at ≤100 editors, per the non-functional requirements) — the
problem is doing this for **millions of documents simultaneously** across a
fleet of servers, without a single server being a bottleneck or a single
point of failure.

## The fundamental tension of WebSockets in a distributed system
Normal stateless HTTP services don't care which instance handles a given
request. WebSockets break that: a connection is **stateful and long-lived**,
tied to one specific server process. So for any given document, one of two
things must be true:
- (a) every editor of that document is connected to the *same* server, or
- (b) servers know how to forward messages to whichever server holds the
  relevant connections.

Option (a) is simpler and is what this design uses — it avoids needing a
cross-server message bus just to fan out edits within a single document's
small (≤100-person) audience.

## Design principle: terminate statefulness at the edge
Keep the WebSocket-handling layer (Document Service) as the *only* stateful
part of the system. Everything behind it (Postgres, Cassandra) stays
stateless/shared and doesn't need to know or care about live connections.
The recurring mistake to avoid: only thinking about client → server arrows.
The harder half is **server → client**: how do you push a message to a
specific, already-connected client from anywhere else in your system?

## Routing: consistent hashing + ZooKeeper

1. Every Document Service instance joins a **consistent hash ring**, each
   owning a range of hash values.
2. **ZooKeeper** stores the ring membership/configuration and coordinates
   changes — nodes watch it for ring updates (joins, leaves, failures).
3. **Connection flow**:
   - Client opens an initial HTTP request to *any* Document Service node
     (e.g. via round-robin load balancer) naming the `docId`.
   - That node hashes `docId`, checks the ring: if it doesn't own that
     range, it responds with a redirect to the node that does.
   - Client reconnects directly to the correct node; the HTTP connection
     upgrades to a WebSocket there.
   - That node loads the document's operation history (if not already
     cached in memory) and is ready to process/broadcast operations.

```mermaid
sequenceDiagram
    participant C as Client
    participant LB as Any Document Service node
    participant Owner as Owning node (per hash ring)
    participant ZK as ZooKeeper

    C->>LB: HTTP connect, docId=X
    LB->>ZK: (cached) ring lookup for hash(X)
    LB-->>C: redirect -> Owner's address
    C->>Owner: upgrade to WebSocket
    Owner->>Owner: load ops / attach to in-memory doc state
    Owner-->>C: init (existing ops + presence)
```

## Why consistent hashing specifically
Adding or removing a server only requires **remap** a small fraction of the
hash space, not a full reshuffle — critical because in this design,
remapping a hash range means *forcibly disconnecting and migrating live
WebSocket connections*, which is expensive and disruptive. Plain mod-N
hashing would remap almost everything on every scaling event.

## What's still hard here (worth raising proactively in an interview)

**Scaling events (adding/removing nodes)**:
- Nodes need to track both the old and new ring briefly during a
  transition, since in-flight requests may be routed under either.
- Displaced clients must be disconnected and forced to reconnect to their
  new owning node — and the *document state* (recent ops) needs to be
  available there too, either by reloading from the Operations DB or by
  proactively transferring in-memory state before dropping the connection.

**Failure handling**:
- Need heartbeats/health checks to detect a dead node quickly.
- ZooKeeper watches propagate ring changes; other nodes react to
  redistribute the dead node's hash range.
- Clients need their own reconnection logic (backoff + retry against the
  new correct node) since a mid-edit disconnect is otherwise a bad UX.

**Capacity / hotspots**:
- Because per-document concurrency is capped (~100 editors), a single
  *document* can't overwhelm a node — but a node could still end up with an
  unlucky concentration of many simultaneously-hot documents. Monitor
  connection/document distribution per node, not just raw connection count.
