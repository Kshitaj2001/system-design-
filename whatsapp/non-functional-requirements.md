# WhatsApp — Non-Functional Requirements (NFRs)

> Notes written for someone new to system design. The goal is not to memorise a list,
> but to learn **how NFRs are derived** from functional requirements and scale.

---

## 0. The functional requirements we start from

1. Users can start group chats with multiple participants (**limit 100**).
2. Users can send/receive messages.
3. Users can receive messages sent while they were offline (**up to 30 days**).
4. Users can send/receive **media** in messages.

Everything below is derived from these four lines. Nothing is invented out of thin air.

---

## 1. First, what *is* a non-functional requirement?

| | Functional Requirement (FR) | Non-Functional Requirement (NFR) |
|---|---|---|
| Question it answers | **What** does the system do? | **How well** must it do it? |
| Example | "User can send a message" | "Message reaches the recipient in < 500 ms at p99" |
| If violated | Feature is missing | Feature exists but the product is unusable / untrustworthy |
| Tested by | Unit / integration tests | Load tests, chaos tests, SLO dashboards |

**The key intuition:** FRs decide *what boxes appear on your whiteboard*.
NFRs decide *what goes inside each box* — which database, how many replicas,
sync or async, which consistency model, one region or many.

A system with the right FRs and wrong NFRs is a demo, not a product.
An FR of "send a message" is satisfied by an HTTP endpoint writing to MySQL.
It becomes WhatsApp only after you add "1M messages/sec, 99.99% uptime,
never lose an acknowledged message, end-to-end encrypted, works on 2G".

---

## 2. How to *derive* NFRs (the repeatable method)

Do not memorise a list. Ask these five questions in order. This works for any system.

### Q1. Who uses it, how many, and from where?
→ gives you **Scale** and **Geo-distribution** requirements.

### Q2. What breaks the user's trust if it is slow?
→ gives you **Latency** and **Throughput** requirements.

### Q3. What breaks the user's trust if it is down?
→ gives you **Availability** requirements.

### Q4. What breaks the user's trust if data is lost, duplicated, or reordered?
→ gives you **Durability**, **Consistency**, and **Ordering** requirements.

### Q5. What breaks the user's trust if data leaks?
→ gives you **Security / Privacy** requirements.

Then add two engineering-side constraints:
**Cost** (can the company afford it?) and **Operability** (can a team run it at 3 AM?).

Let us run this method on WhatsApp.

---

## 3. Back-of-the-envelope: making NFRs concrete

NFRs are worthless as adjectives ("must be scalable"). They are useful as **numbers**.
State your assumptions out loud — in an interview, a stated assumption is never wrong,
an unstated one always is.

**Assumptions (order-of-magnitude, not exact):**

| Quantity | Assumption |
|---|---|
| Registered users | 2 B |
| Daily active users (DAU) | 1 B |
| Messages sent per DAU per day | ~100 |
| Total messages sent / day | **100 B** |
| Fraction of messages that are group messages | ~40%, avg 10 recipients |
| Fraction of messages carrying media | ~10%, avg 300 KB after compression |

**Derived numbers:**

```
Message SENDS
  100 B / day  ÷ 86,400 s  ≈  1.16 M sends/sec  (average)
  peak ≈ 2–3× average       ≈  3 M sends/sec

Message DELIVERIES (this is the number that actually sizes the system)
  fan-out multiplier ≈ 0.6×1 + 0.4×10 ≈ 4.6
  ≈ 5 M deliveries/sec average, ~15 M/sec at peak

CONCURRENT CONNECTIONS
  ~30–50% of DAU connected at peak → 300–500 M live TCP connections
  at 100 K connections per gateway box → ~3,000–5,000 gateway servers
  (WhatsApp famously pushed ~1–2 M conns/box with Erlang → far fewer boxes)

STORAGE — undelivered message queue (NOT full chat history!)
  metadata + small ciphertext ≈ 500 bytes/message
  worst case, everyone offline 30 days:
      100 B × 30 × 500 B  ≈  1.5 PB   ← the hard ceiling you design headroom for
  realistic (≈10% undelivered, held ≈2 days):
      100 B × 0.10 × 2 × 500 B ≈ 10 TB   ← what you actually run with

STORAGE — media
  10 B media msgs/day × 300 KB ≈ 3 PB/day ingested
  × 30-day retention           ≈ 90 PB stored
  ingest bandwidth ≈ 3 PB/86,400 s ≈ 35 GB/s ≈ 280 Gbps (egress is several× more)
```

**Two conclusions fall straight out of these numbers, and they are the two
most important design decisions in the whole problem:**

1. **The server is a relay, not an archive.** FR #3 says "30 days *while offline*",
   it does **not** say "store my chat history forever". Chat history lives on the
   **device**. The server stores only *undelivered* messages and deletes them the
   moment they are delivered. That turns a 100+ PB/year archival problem into a
   ~10 TB queue. Read the functional requirement literally — it saved you a data centre.
2. **Media never travels through the messaging path.** 280 Gbps of photos must not
   flow through the same servers doing 3 M msgs/sec of routing. Media goes to a blob
   store/CDN; the *message* carries only a pointer + decryption key + hash. A control
   plane / data plane split.

---

## 4. The NFRs, with justification

Each one below is stated as: **target number → why → what it forces in the design.**

### NFR 1 — Low latency (the headline NFR)

> **Target:** end-to-end delivery (sender's device → recipient's device, both online)
> **p50 < 100 ms, p99 < 500 ms** same-region; **p99 < 1 s** cross-continent.
> Send-to-server-ACK ("one grey tick") **p99 < 200 ms**.

**Why:** chat is a conversational medium. Humans perceive delay above ~300 ms as
"laggy". If the tick does not appear quickly, users retype and resend — which
*increases* your load. Latency failures are self-amplifying.

**What it forces:**
- **Persistent connections, not polling.** HTTP polling at this scale is impossible
  (500 M devices × 1 poll/sec = 500 M RPS of mostly-empty responses). Use a long-lived
  TCP connection with a lightweight binary protocol (WhatsApp used a custom XMPP
  variant; WebSocket/MQTT are the common answers).
- **Push, not pull.** Server pushes down the open socket.
- **Edge PoPs + regional routing** so the TCP/TLS handshake terminates near the user.
- Nothing slow in the hot path: no synchronous cross-region write, no fan-out to
  100 members before ACKing the sender.

**Latency budget** (a very useful habit — split the 500 ms and spend it deliberately):

| Hop | Budget |
|---|---|
| Device → edge gateway (mobile RTT) | 50–150 ms |
| Auth + session/route lookup | < 5 ms |
| Durable write of the message | 10–20 ms |
| Enqueue / fan-out | < 10 ms |
| Cross-region hop to recipient's gateway | 0–150 ms |
| Gateway → recipient device | 50–150 ms |

Now you can see instantly that "add a 200 ms spam-check RPC in the send path"
is not affordable — it must be asynchronous.

---

### NFR 2 — High availability

> **Target: 99.99%** for the send/deliver path (≈ 52 min/year of downtime).
> Degraded-but-working beats fully-down: if media upload is broken, text must still flow.

**Why:** WhatsApp is used for emergencies, for work, as a primary phone replacement
in many countries. There is no "come back later" for a chat app.

**What it forces:**
- No single point of failure: N+2 redundancy on gateways, multi-AZ replication,
  multi-region for the datastore.
- **Graceful degradation** designed in: presence ("online"/"typing") and read receipts
  are *optional* — shed them under load, never shed message delivery.
- Client-side retry with exponential backoff + jitter, and an **outbox** on the device
  so an offline/failed send is queued locally, not lost.
- Health-checked connection draining: when a gateway dies, 100 K devices reconnect —
  make sure that reconnect storm does not take down the next gateway (backoff + jitter,
  connection admission control).

---

### NFR 3 — Durability of accepted messages (the strictest NFR here)

> **Target:** once the server has ACKed a message (grey tick shown), the probability
> of losing it must be effectively zero — **no message loss after acknowledgement**.

**Why:** losing a message is worse than being slow or briefly down. Users can see and
remember downtime; silent message loss destroys trust permanently and invisibly.

**What it forces:**
- The server may only ACK **after** the message is committed to durable, replicated
  storage (write to ≥2 replicas / quorum) — never after an in-memory enqueue.
- This is exactly why NFR 1's latency budget reserves 10–20 ms for a durable write:
  durability is paid for *inside* the latency budget, not traded away.
- Delivery is **at-least-once** on the wire (retry until the recipient ACKs).
- At-least-once ⇒ **duplicates will happen**. So: every message carries a
  **client-generated unique message ID**, and the recipient de-duplicates on it.
  At-least-once delivery + idempotent client = exactly-once *user experience*.
  (True exactly-once on a network is not achievable; this is the standard trick.)

---

### NFR 4 — Consistency and ordering (be precise, this separates good answers)

Do **not** say "the system must be strongly consistent". Say *which* data needs *what*.

| Data | Required guarantee | Reasoning |
|---|---|---|
| Messages within one conversation | **Ordering / causal consistency** — all participants see the same order, and a reply never appears before the message it replies to | A reordered conversation is a *wrong* conversation |
| Messages across different conversations | No global ordering needed | Nobody can tell, and global ordering would cost enormously |
| Group membership (who is in the group) | **Stronger consistency** (linearizable-ish, single authoritative owner per group) | If two servers disagree on membership, a removed member keeps receiving messages — a security bug, not a UX bug |
| Presence, "typing…", last-seen | **Eventual / best-effort**, may be stale or dropped | Cheap, disposable, extremely high write volume |
| Read receipts (blue ticks) | Eventual | Delay is acceptable |

**CAP framing:** during a network partition, the message-delivery path chooses
**availability over consistency (AP)** — better to deliver and reconcile order later
than to refuse to send. Group-membership changes lean **CP** — better to reject a
membership edit than to end up with two divergent member lists.

**How ordering is actually achieved:** per-conversation sequence numbers assigned by a
single owner (the conversation/group is *sharded by conversation ID*, so one shard is
the authority for its order). Wall-clock timestamps across devices are **not** reliable
for ordering — phone clocks are wrong.

---

### NFR 5 — Retention policy (a real NFR, straight from FR #3)

> **Target:** an undelivered message is retained **up to 30 days**, then permanently
> deleted. A delivered message is deleted from the server **immediately** after the
> recipient ACKs. Media follows the same 30-day TTL.

**Why:** it is stated in the requirements, and it is also a privacy stance and a
massive cost lever (see §3 — it is the difference between ~10 TB and ~100 PB/year).

**What it forces:**
- A storage engine with cheap TTL/expiry and a delete-heavy, write-heavy workload
  (an LSM-tree store like Cassandra/ScyllaDB/RocksDB fits; watch out for tombstones).
- Object-store lifecycle rules for media (auto-expire at 30 days).
- Backups must respect the TTL too — otherwise "deleted" data lives on in backups.

---

### NFR 6 — Scalability and elasticity

> **Target:** handle ~3 M sends/sec and ~15 M deliveries/sec at peak, ~500 M concurrent
> connections; scale **horizontally** (add machines) with no change in architecture;
> absorb a 3× spike (New Year's Eve, a World Cup goal) without redesign.

**What it forces:**
- **Stateless** application services wherever possible; the *only* inherently stateful
  tier is the connection gateway (it owns live sockets).
- **Shard by user ID / conversation ID**, consistent hashing, so growth = more shards.
- A **session registry** ("which gateway currently holds user X's socket?") that is
  fast and highly available — this is a hot lookup on every delivery.
- Queues to absorb bursts (fan-out is async and buffered).
- Beware the **hot shard**: a 100-member group is fine, but a celebrity or a
  100-member group where everyone replies at once concentrates load on one shard.

**Note how FR #1's "limit 100" is itself an NFR-driven decision:** capping group size
bounds the fan-out amplification (1 send → ≤100 deliveries) and bounds the
per-message encryption work. Product limits are often just NFRs in disguise.

---

### NFR 7 — Security and privacy (end-to-end encryption)

> **Target:** **E2E encryption by default** for all messages and media (Signal protocol),
> forward secrecy, TLS on every hop, no plaintext at rest or in transit on the server.

**Why:** it is WhatsApp's core product promise, and in many jurisdictions a legal one.

**What it forces — and this is the part freshers usually miss, because E2EE
*constrains the architecture*, it is not a checkbox:**
- The server **cannot read message content**. Therefore: no server-side search, no
  server-side spam filtering on content, no server-side "smart reply", no
  content-based compression or dedupe of the ciphertext.
- **Media** is encrypted **on the sender's device** before upload. The blob store holds
  opaque bytes. The decryption key travels *inside* the E2E-encrypted message. So even
  the CDN cannot read the photo.
- **Groups** need a group encryption scheme (e.g. **sender keys**): naively encrypting
  separately for each of 100 members costs 100 encryptions and 100 payloads per
  message. Sender keys make it one encryption + one ciphertext, with the key
  distributed pairwise once. Again: the 100-member cap is partly an encryption-cost cap.
- A **key distribution / identity service** (pre-key bundles) is now a required
  component on your diagram.
- **Multi-device** becomes genuinely hard: each device is a separate cryptographic
  identity that must be included in the group's key distribution.

Also under this heading: authentication (phone number + OTP), abuse/rate limiting
(done on *metadata* — who sends to how many how fast — since content is invisible),
and **regional data residency** compliance for some markets.

---

### NFR 8 — Efficiency on constrained networks and devices

> **Target:** works acceptably on 2G/3G and flaky mobile links; minimal battery drain;
> minimal mobile-data usage.

**Why:** WhatsApp's growth came from emerging markets on cheap Android phones and
metered data. This NFR is arguably *why* WhatsApp won.

**What it forces:**
- Compact **binary** wire protocol, not verbose JSON/XML.
- Aggressive **media compression/transcoding** before upload; thumbnails first, full
  media on demand.
- **Long-lived connections** with tuned keepalives — too frequent drains battery and
  wakes the radio, too infrequent lets NATs drop the connection.
- **Resumable/chunked** media upload & download (a 5 MB video on a flaky link must not
  restart from zero).
- **Piggy-back** ACKs and batch small frames.
- Fall back to **mobile push (APNs/FCM)** to wake the app when the socket is dead.

---

### NFR 9 — Cost efficiency

> **Target:** cost per message must stay near-zero; storage and egress are the dominant
> line items.

**What it forces:** the 30-day TTL, device-side history, **media deduplication by
content hash** (a forwarded meme should be stored once and downloaded from CDN cache,
not re-uploaded a million times — note this must be done on the *encrypted* blob with
a deterministic key scheme, or it conflicts with NFR 7 — a genuine trade-off worth
naming out loud), CDN caching to cut egress, and cheap cold storage tiers.

---

### NFR 10 — Operability and observability

> **Target:** SLO dashboards for delivery latency and delivery success rate; a rollout
> mechanism (canary / staged) since you cannot force 2 B clients to upgrade at once.

**What it forces:** **protocol version negotiation and backward compatibility** —
old client versions will exist in the wild for years. This is a real constraint that
shapes your message schema (use a forward/backward-compatible format).

---

## 5. Prioritising them (interviewers care about this more than the list)

You cannot maximise everything. State your ranking and defend it:

```
1. Durability of accepted messages   ← never trade this away
2. Security / E2E encryption         ← product promise, shapes the architecture
3. Availability of the delivery path
4. Latency
5. Ordering within a conversation
6. Scalability / cost
7. Presence, receipts, "typing…"     ← first thing to shed under load
```

**The three trade-offs to say out loud:**

- **Consistency vs Availability:** delivery path = AP (deliver now, order later);
  group membership = CP (never diverge on who is a member).
- **Latency vs Durability:** we pay ~10–20 ms for a quorum write before ACK.
  We do *not* ACK from memory. Durability wins.
- **Privacy vs Features/Cost:** E2EE costs us server-side search, content moderation,
  and content-based dedupe. We accept that; abuse handling moves to metadata signals.

---

## 6. Common fresher mistakes (worth internalising)

1. **Adjectives instead of numbers.** "Highly scalable and available" says nothing.
   "3 M sends/sec peak, 99.99%, p99 < 500 ms" says everything.
2. **Asking for strong consistency everywhere.** It is expensive and mostly unnecessary.
   Be specific per data type (see §4).
3. **Forgetting that E2EE constrains the design.** It is not a bullet point at the end;
   it deletes entire design options.
4. **Storing full chat history server-side** when the requirement never asked for it.
   Read FR #3 literally: 30 days, *while offline*.
5. **Routing media through the message path.** Split control plane and data plane.
6. **Ignoring the mobile client.** Retry, local outbox, dedupe by message ID, and
   battery/bandwidth are half the design.
7. **Listing NFRs without ranking them or naming trade-offs.**

---

## 7. The 90-second version (how to actually say it in an interview)

> "Before designing, let me pin the NFRs, since they drive the choices.
>
> Scale: ~1 B DAU, ~100 B messages/day ≈ 1 M sends/sec average, ~3 M at peak, and with
> group fan-out roughly 15 M deliveries/sec at peak, over ~500 M concurrent connections.
>
> The hard guarantees: **durability** — once we ACK a message we must never lose it, so
> we commit to replicated storage before the tick; and **end-to-end encryption**, which
> means the server is a blind relay and cannot search, filter or transform content.
>
> Then: **availability 99.99%** on the send/deliver path with graceful degradation —
> presence and read receipts are sheddable, message delivery is not. **Latency** p99
> under 500 ms end-to-end, which rules out polling and forces persistent connections
> and edge termination.
>
> On consistency I want ordering *within a conversation*, not global ordering, and
> stronger consistency only for group membership. During a partition the delivery path
> is AP.
>
> Retention is 30 days for undelivered messages only — chat history lives on the device,
> which turns a 100-PB archival problem into a ~10-TB queue. And media (~3 PB/day) never
> touches the messaging path; it goes to a blob store/CDN and the message carries only a
> pointer, a hash, and the decryption key.
>
> Finally, the client must work on 2G and be battery- and data-frugal — binary protocol,
> compression, resumable uploads, local outbox with retries and message-ID dedupe."

---

## 8. One-page summary table

| # | NFR | Target | Main design consequence |
|---|---|---|---|
| 1 | Latency | p99 < 500 ms e2e; ACK < 200 ms | Persistent connections, push not poll, edge PoPs, latency budget |
| 2 | Availability | 99.99% on send/deliver | Multi-AZ/region, N+2, graceful degradation, client retry+outbox |
| 3 | Durability | zero loss after ACK | Quorum write *before* ACK; at-least-once + client-ID dedupe |
| 4 | Consistency | ordered per conversation; CP for group membership | Shard by conversation ID, per-conversation sequence numbers |
| 5 | Retention | 30 days undelivered; delete on delivery | TTL store, device-side history, object lifecycle rules |
| 6 | Scalability | 3 M sends/s, 15 M deliveries/s, 500 M conns | Stateless services, consistent hashing, session registry, queues |
| 7 | Security | E2EE by default + TLS | Blind server, sender keys for groups, key/pre-key service, encrypt-before-upload |
| 8 | Network/device efficiency | usable on 2G, low battery/data | Binary protocol, compression, resumable transfer, tuned keepalives, FCM/APNs fallback |
| 9 | Cost | near-zero per message | 30-day TTL, dedupe by hash, CDN, cold tiers |
| 10 | Operability | SLOs, staged rollout | Version negotiation, backward-compatible schema |
