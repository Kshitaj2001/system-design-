# API Design

Two kinds of API are needed: a plain REST API for document lifecycle
management, and a WebSocket protocol for the live collaborative session.

## REST: document management

```
POST /docs
{ title: string }
-> { docId: string }
```

Simple CRUD, horizontally scaled, fronted by an API gateway/load balancer —
nothing exotic here. It's worth mentioning to an interviewer that a real
system would separate **document metadata** (title, owner, permissions,
tags — relational, low write-volume) from **document content** (the
collaborative text itself — high write volume, different storage needs).
This API only deals with the metadata half.

## WebSocket: the live editing session

```
WS /docs/{docId}

SEND { type: "insert", position: number, content: string, opId: string, baseVersion: number }
SEND { type: "delete", position: number, length: number, opId: string, baseVersion: number }
SEND { type: "updateCursor", position: number }

RECV { type: "update", op: Operation }          // a transformed op to apply
RECV { type: "presence", editors: EditorCursor[] }  // cursor/presence broadcast
RECV { type: "init", ops: Operation[] | snapshot }  // full state on connect
```

Notes on the fields that matter for correctness later:
- `baseVersion` — the document version/sequence number the client believed
  it was editing against. The server needs this to know which prior
  operations (if any) it must transform the incoming op against (see
  [03-operational-transformation.md](03-operational-transformation.md)).
- `opId` — lets the server (and other clients) deduplicate if a message is
  retried/redelivered.

In an interview, it's fine to leave these message bodies somewhat opaque
("there's a type, a position, some content — I'll firm up the exact schema
if needed") unless the interviewer specifically wants to go low-level on the
wire protocol.
