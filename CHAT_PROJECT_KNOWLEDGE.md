# Chat Project Knowledge

This file is our running knowledge base for the chat system in this repo.
It should be updated whenever we learn something important from code, docs, bugs, or behavior in production/staging.

## Purpose

- Keep one shared understanding of the real chat architecture across projects.
- Capture business rules, technical flow, and important caveats.
- Record code-vs-doc mismatches so future work starts from reality, not assumptions.

## Shared AI Entry Points

This file is the canonical shared knowledge base for Claude, Codex, and Cursor.

Tool-specific entrypoints:

- `AGENTS.md` for Codex
- `CLAUDE.md` for Claude
- `.cursor/rules/shared-chat-knowledge.mdc` for Cursor
- `.cursor/rules/floating-chat-tab-sync.mdc` for floating-chat tab-sync safety

Keep detailed project knowledge here, then keep tool-specific files thin and pointed back to this file.

## Scope

This repo contains three relevant parts of the same chat domain:

1. `chat-service`
   The backend source of truth for chat transport, storage, unread logic, presence, image upload, and cleanup.
2. `floating-chat`
   The customer-facing embeddable chat widget.
3. `backoffice-frontend`
   Only the native WebSocket chat module is in scope for this knowledge note.

Out of scope:

- `backoffice-frontend/src/views/line/LineChat.vue`
- old or unrelated backoffice features that happen to contain the word "chat"

## High-Level Model

This is a token-routed support chat platform, not a general peer-to-peer chat system.

Core rule:

- A customer is routed to an agent context by `token`.
- The backend stores each conversation as one `(agentId, customerId)` session.
- The agent UI only sees customers inside that token scope.
- The customer only talks to the agent associated with that token.

In practice:

- `chat-service` is the chat engine.
- `floating-chat` is the customer client.
- `backoffice-frontend` chat is the agent client.

## Backend Summary

Main backend entry:

- `chat-service/src/index.ts`

Main backend responsibilities:

- Fastify app bootstrap
- MongoDB connection
- WebSocket route registration
- REST chat routes
- multipart image upload
- heartbeat, cleanup, graceful shutdown

Main routes:

- `chat-service/src/routes/websocket.ts`
- `chat-service/src/routes/chat-api.ts`
- `chat-service/src/routes/image-upload.ts`
- `chat-service/src/routes/health.ts`

Important services:

- `auth-service.ts`
  Handles WebSocket authentication and initial status broadcast.
- `message-service.ts`
  Routes WebSocket message types and enforces message-level rules.
- `chat-service.ts`
  Core business logic for recipient validation, persistence, history, customer lists, active users, unread counts, and read receipts.
- `connect-service.ts`
  Maintains in-memory active users and token-to-customer grouping.
- `disconnect-service.ts`
  Handles disconnect cleanup and offline status propagation.
- `connection-pool.ts`
  Connection limits and connection-attempt rate limiting.
- `heartbeat-manager.ts`
  Ping/pong lifecycle and dead connection cleanup.
- `image-upload-service.ts`
  Image validation plus S3-compatible upload to DigitalOcean Spaces.
- `data-cleanup-service.ts`
  Retention-based cleanup of sessions, images, and orphaned users.

Important in-memory state:

- `websocketMap: Map<userId, Set<WebSocket>>`
  Real source of truth for active sockets per user.
- `activeUsers: Map<userId, ActiveUserData>`
  Active authenticated users and metadata.
- `tokenCustomerMap: Map<token, Set<customerId>>`
  Which customers belong to which token/agent scope.

## Core Business Rules

Validated from code and `chat-service/DOCUMENT.md`:

- Authentication is required before normal messaging.
- Clients must send `authenticate` quickly after connection.
- `role` must be `agent` or `customer`.
- `token` is required and acts as the routing/group key.
- Customers are scoped to an agent/token context.
- Agents see only customers in their token scope.
- Messages are persisted even when recipients are offline.
- Real-time delivery has no later push retry; offline recipients recover via history fetch.
- Unread counts are timestamp-based using `lastReadByAgent` and `lastReadByCustomer`.
- Images are sent as normal chat messages whose content is an uploaded image URL.
- Sessions are retained temporarily and cleaned up by retention policy.

## WebSocket Contract

Primary message types used by the shared system:

- `authenticate`
- `authenticated`
- `message`
- `message_sent`
- `history`
- `get_customers`
- `customers`
- `get_active_users`
- `active_users`
- `user_status_update`
- `mark_read`
- `read_confirmed`
- `ping`
- `pong`
- `error`

Important behavior:

- `message_sent` is broadcast to the sender's own connections.
- `message` is broadcast to the recipient's active connections if online.
- `broadcastToUser` supports multi-tab/multi-device by sending to all sockets for a user.
- Agent and customer history payloads are not identical.

History response difference:

- Agent history is returned as a plain message array.
- Customer history is wrapped and also includes `unreadByCustomer`.

## Persistence Model

Main collections:

- `users`
- `chat_sessions`

Chat session shape, conceptually:

- one row/document per `(agentId, customerId)`
- embedded `messages[]`
- `lastUpdated`
- retention field `expireAt`
- `lastReadByAgent`
- `lastReadByCustomer`

This means:

- conversation history is session-centric
- unread logic is computed from timestamps, not a per-message read flag
- data retention is a first-class business behavior

## Customer Widget Summary

Relevant area:

- `floating-chat/src`

Main facade:

- `floating-chat/src/service.ts`

What the widget does:

- opens a customer WebSocket session
- authenticates as `customer`
- loads history
- sends text and image messages
- marks messages read
- queues messages when disconnected
- handles reconnect and heartbeat
- maintains unread badge/UI behavior

Important contract:

- For the widget, the customer `token` must map to the target agent context.
- `DOCUMENT.md` explicitly states the widget should use the target agent's user ID as token.

Important architecture detail:

- The widget uses browser tab leadership with `BroadcastChannel`.
- Only one tab should own the real WebSocket.
- Follower tabs proxy through the leader.
- This is a high-priority operational safeguard, not just a UX pattern.
- The reason is to prevent duplicate socket connections from many tabs and reduce server load.

Tab sync risk note from `.cursor/rules/floating-chat-tab-sync.mdc`:

- tab sync is considered fragile and high risk
- any change in `floating-chat/src/` that affects leadership, socket role switching, or shared event flow must be treated carefully
- changes should be tested with 2 or more tabs open

Critical floating-chat files for tab sync safety:

- `floating-chat/src/services/tab-leader.ts`
- `floating-chat/src/services/connection-manager.ts`
- `floating-chat/src/services/tab-sync.ts`
- `floating-chat/src/service.ts`
- `floating-chat/src/main.ts`

Important principle:

- leader tab owns the real WebSocket
- follower tab must not open its own socket
- follower tab receives events through `BroadcastChannel`
- preserving this invariant is important to stop socket fan-out and protect the backend

## Backoffice Chat Summary

Relevant area:

- `backoffice-frontend/src/services/chat`
- `backoffice-frontend/src/components/chat/Main.vue`

Ignore for this shared system:

- `backoffice-frontend/src/views/line/LineChat.vue`

Main backoffice chat service:

- `backoffice-frontend/src/services/chat/chat-service.js`

What the agent chat does:

- opens/authenticates an agent WebSocket connection
- polls `get_customers`
- loads history per selected customer
- sends text and image messages
- marks conversations read
- tracks reconnect state and connection limits
- merges server chat customers with backoffice member search/list data

Key state:

- connection status
- customers list
- messages by conversation
- unread counts
- active chat
- member search and pagination state

Important UI behavior:

- customers are sorted primarily by latest message activity
- unread counts are maintained locally and refreshed from server payloads
- backoffice members without sessions can still be surfaced as potential chat targets

Important architecture detail:

- Backoffice chat also uses single-tab leadership with `BroadcastChannel`
- only one tab should own the real WebSocket connection

## Image Flow

Shared image flow:

1. Client uploads image via `POST /api/upload-image`
2. Backend validates file type and limits
3. Backend stores file in DigitalOcean Spaces
4. Backend returns `imageUrl`
5. Client sends a normal WebSocket `message` with `messageType: "image"` and `content = imageUrl`

Business implications:

- chat transport does not send raw image binary over WebSocket
- uploaded image URLs are part of stored conversation history

## Presence and Unread Logic

Presence:

- online/offline is determined from in-memory connection state
- not from a durable boolean field in MongoDB

Unread:

- agent unread count = customer messages after `lastReadByAgent`
- customer unread count = agent messages after `lastReadByCustomer`

Read marking:

- agents must specify which conversation they are marking
- customers mark their own conversation context

## Operational Behaviors

Observed/Documented operational patterns:

- message rate limiting exists
- connection-attempt rate limiting exists
- heartbeat keeps connections alive and closes dead sockets
- graceful shutdown closes sockets before process exit
- daily cleanup removes expired sessions and related storage artifacts

## Important Caveats and Mismatches

Always prefer current code over docs when they disagree.

Known mismatch discovered during review:

- `chat-service/DOCUMENT.md` says admin REST routes require `x-chat-api-secret`
- current `chat-service/src/routes/chat-api.ts` does not enforce that header

Potential caution:

- `DOCUMENT.md` describes some connection limit behavior more broadly than the current route flow suggests
- current runtime behavior should be verified from code before relying on the doc wording

General rule for future work:

- treat `DOCUMENT.md` as business intent plus API guidance
- treat current source code as actual implemented behavior

Additional floating-chat safety rule from `.cursor/rules/floating-chat-tab-sync.mdc`:

- treat tab sync and message deduplication as fragile subsystems
- do not casually add new `loadHistory()` call sites
- do not break content-based message dedup fallback

Why this matters:

- live messages may not carry the same stable ID as history messages
- history can double-fire if `loadHistory()` is triggered twice close together
- broken dedup or broken tab sync can create duplicate messages and unnecessary socket pressure

Mandatory floating-chat validation mindset:

- single tab should still work
- two tabs must not create duplicate message display
- reconnect flow must not duplicate messages
- multi-tab behavior must continue using one effective WebSocket owner

## Files Worth Re-Reading First

When starting future chat work, begin with these:

- `chat-service/src/routes/websocket.ts`
- `chat-service/src/services/message-service.ts`
- `chat-service/src/services/chat-service.ts`
- `chat-service/src/services/connect-service.ts`
- `chat-service/src/utils/ws-utils.ts`
- `chat-service/DOCUMENT.md`
- `.cursor/rules/floating-chat-tab-sync.mdc`
- `floating-chat/src/service.ts`
- `floating-chat/src/services/connection-manager.ts`
- `backoffice-frontend/src/services/chat/chat-service.js`
- `backoffice-frontend/src/services/chat/websocket/message-handler.js`
- `backoffice-frontend/src/components/chat/Main.vue`

## Update Rule for This File

Update this file whenever we learn:

- a new business rule
- a protocol detail
- a code path that changes the mental model
- a doc-vs-code mismatch
- a production/staging behavior that changes implementation assumptions

Keep additions short, concrete, and reality-based.
