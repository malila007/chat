# AGENTS.md

Codex project instructions for this chat workspace.

## Required Reading

Before making chat-related changes, read these files in order:

1. `CHAT_PROJECT_KNOWLEDGE.md`
2. `chat-service/DOCUMENT.md`
3. `.cursor/rules/floating-chat-tab-sync.mdc` when touching `floating-chat/src`

`CHAT_PROJECT_KNOWLEDGE.md` is the shared source of truth for Claude, Codex, and Cursor. Update it whenever we learn a new business rule, protocol detail, production behavior, or doc-vs-code mismatch.

## Project Scope

This workspace has three connected chat projects:

- `chat-service`: Fastify WebSocket/REST backend, MongoDB persistence, DigitalOcean Spaces image upload.
- `floating-chat`: embeddable customer chat widget.
- `backoffice-frontend`: agent/operator chat UI. Ignore unrelated backoffice code unless it directly affects chat.

The shared chat system is token-routed. The token/agent context controls which customers an agent can see and where customer messages are routed.

## High-Priority Rule: Tab Sync

Tab sync is a server-protection requirement, not just a UI feature.

- For `floating-chat`, only the leader tab may own the real WebSocket.
- Follower tabs must communicate through `BroadcastChannel`.
- Do not break leader/follower behavior or message deduplication.
- Any change to `floating-chat/src/services/tab-leader.ts`, `connection-manager.ts`, `tab-sync.ts`, `service.ts`, or `main.ts` requires multi-tab validation.

Minimum validation for floating-chat tab-sync work:

- single tab still works
- two tabs do not duplicate messages
- reconnect does not duplicate messages
- `npm run build` passes in `floating-chat`

## Workflow

- Prefer current source code over documentation when they disagree.
- Treat `chat-service/DOCUMENT.md` as business intent and API reference.
- Record mismatches in `CHAT_PROJECT_KNOWLEDGE.md`.
- Keep changes scoped to the relevant sub-project.
- Run tests/builds in the modified sub-project when feasible.
