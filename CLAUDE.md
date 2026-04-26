# CLAUDE.md

Claude project instructions for this chat workspace.

## Required Reading

Before working on this project, read:

1. `CHAT_PROJECT_KNOWLEDGE.md`
2. `chat-service/DOCUMENT.md`
3. `.cursor/rules/floating-chat-tab-sync.mdc` when editing `floating-chat/src`

`CHAT_PROJECT_KNOWLEDGE.md` is the shared knowledge base for Claude, Codex, and Cursor. Keep it updated when new business rules, protocol behavior, production observations, or doc-vs-code mismatches are discovered.

## Chat System Summary

This repo contains one connected chat system:

- `chat-service`: backend WebSocket/REST service and persistence layer
- `floating-chat`: customer widget
- `backoffice-frontend`: agent chat UI

The system is token-routed. A customer's `token` maps them into the target agent context. Conversations are stored by `(agentId, customerId)`.

## Critical Operational Constraint

Tab sync is extremely important because it prevents many browser tabs from opening many sockets and overloading `chat-service`.

For `floating-chat`:

- leader tab owns the real WebSocket
- follower tabs must not open their own sockets
- follower tabs use `BroadcastChannel`
- message deduplication must survive live-message and history-message ID differences

When changing floating-chat tab-sync or dedup behavior, validate with at least two tabs.

## Source of Truth

- Current code wins over docs when there is a mismatch.
- `chat-service/DOCUMENT.md` explains intended business/API behavior.
- `CHAT_PROJECT_KNOWLEDGE.md` records the current shared understanding and should be updated over time.
