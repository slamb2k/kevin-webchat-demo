# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build & Dev Commands

```bash
npm install        # Install dependencies
npm run dev        # Start Vite dev server (hot reload) — usually http://localhost:5173
npm run build      # Production build via Vite
```

No test runner or linter is configured.

## Architecture

This is a standalone demo app that embeds a **real `botframework-webchat` instance** connected to a **mock DirectLine transport** (no live bot needed). It demonstrates the `Action.Execute` vs `Action.Submit` adaptive card problem when using the **M365 Agents SDK** (Copilot Studio) with WebChat.

**Core problem:** WebChat does not support `Action.Execute` — clicks are silently dropped. The `AdaptiveCardRenderer` logs "received unknown action" and discards it. The action never reaches `cardActionMiddleware`, so a card action middleware fix is impossible.

**Two solutions demonstrated:**
1. **Action.Submit** (Recommended) — Bot sends `Action.Submit` for WebChat channels. Works natively, no middleware needed.
2. **Store middleware workaround** — A Redux store middleware intercepts `DIRECT_LINE/INCOMING_ACTIVITY` and rewrites `Action.Execute` → `Action.Submit` before WebChat renders cards. Use this when you can't control what the bot sends (e.g. Copilot Studio's built-in auth/consent flows).

### Source Files

- **`src/main.tsx`** — React entry point, renders `<App />` into `#root`.

- **`src/App.tsx`** — Main UI with two major parts:
  - `WebChatInstance` — Wrapper that creates a fresh `MockDirectLine` and WebChat `store` per config change (remounted via React key). Composes middleware chains conditionally based on toggle state.
  - `App` — Control panel (left sidebar) with card-type radio, middleware toggles, and status display. All UI components (`Section`, `Toggle`, `RadioOption`, `StatusLine`) are defined inline at the bottom of the file.

- **`src/MockDirectLine.ts`** — Implements the DirectLine interface using a custom `SimpleSubject<T>` (minimal Observable, no RxJS dependency). Simulates a Copilot Studio bot that sends a consent card using either `Action.Execute` or `Action.Submit`. Users can type "reset" to re-trigger the card.

- **`src/middlewares.ts`** — Three middleware factories:
  1. `createDiagnosticStoreMiddleware()` — Redux store middleware; logs all `DIRECT_LINE/POST_ACTIVITY` and `DIRECT_LINE/INCOMING_ACTIVITY` actions.
  2. `createDiagnosticCardActionMiddleware()` — Card action middleware; logs button clicks. Cannot fix Action.Execute because WebChat never routes Execute actions through `cardActionMiddleware`.
  3. `createActionExecuteFixStoreMiddleware()` — The fix. Converts `Action.Execute` → `Action.Submit` in incoming adaptive cards before rendering.

### Key Pattern

The execute fix and diagnostics are both **store middlewares** passed to `createStore()`. The diagnostic card action middleware is a separate middleware type — it only observes clicks. The fix must be a store middleware because WebChat drops Action.Execute before it ever reaches card action middleware.

### Production Use

In a real app, replace `MockDirectLine` with the M365 Agents SDK (`@microsoft/agents-copilotstudio-client`). The WebChat component and store middleware stay the same — the SDK only replaces the transport layer.

### TypeScript Config

`strict` is set to `false` in `tsconfig.json`. The codebase uses `any` liberally for WebChat middleware signatures and DirectLine types, as `botframework-webchat` has limited type exports.

### Tech Stack

- React 18 + TypeScript
- botframework-webchat 4.17
- Vite 5
