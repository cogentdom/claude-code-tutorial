# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository layout

The repo contains a single app at `uigen/` — an AI-powered React component generator with live preview. All commands below assume you are inside `uigen/`.

## Commands

```bash
# First-time setup (installs deps, generates Prisma client, runs migrations)
npm run setup

# Development server (Turbopack)
npm run dev

# Build for production
npm run build

# Lint
npm run lint

# Run all tests
npm test

# Run a single test file
npx vitest run src/components/chat/__tests__/ChatInterface.test.tsx

# Reset the database
npm run db:reset

# Regenerate Prisma client after schema changes
npx prisma generate

# Run a new migration after schema changes
npx prisma migrate dev
```

> **Do not run `npm audit fix`.** Dependencies are pinned to specific versions. Known vulnerabilities are addressed by bumping pinned versions directly.

## Environment

Copy `.env` and set `ANTHROPIC_API_KEY` to a real key from console.anthropic.com. If the key is missing or still `your-api-key-here`, the app falls back to `MockLanguageModel` in `src/lib/provider.ts`, which returns canned counter/form/card components without calling the API.

Auth tokens use `JWT_SECRET` from `.env` (defaults to a hardcoded dev secret). Prisma uses SQLite at `prisma/dev.db`.

## Architecture

### AI generation pipeline

1. Client sends `POST /api/chat` with `{ messages, files, projectId? }` (`src/app/api/chat/route.ts`).
2. Server reconstructs a `VirtualFileSystem` from the serialized `files` payload, then streams a response via Vercel AI SDK's `streamText`.
3. Claude operates through two tools: `str_replace_editor` (view/create/str_replace/insert on virtual files) and `file_manager` (delete/rename/list). Both are defined in `src/lib/tools/` and mutate the server-side `VirtualFileSystem`.
4. On `onFinish`, the updated file system and full message history are saved to the `Project` row in SQLite (only for authenticated users with a `projectId`).

### Virtual file system

`VirtualFileSystem` (`src/lib/file-system.ts`) is an in-memory tree of `FileNode` objects. It is never written to disk. It is serialized to a plain `Record<string, FileNode>` for transport (sent in every request body, saved as a JSON string in the DB `data` column).

The client side keeps its own instance in `FileSystemContext` (`src/lib/contexts/file-system-context.tsx`). Tool calls streamed back from the API are applied client-side via `handleToolCall`, keeping the client in sync without a round-trip.

### Live preview

`PreviewFrame` (`src/components/preview/PreviewFrame.tsx`) renders an `<iframe srcdoc>` that is regenerated whenever `refreshTrigger` fires from `FileSystemContext`. The iframe content is built by:

- `transformJSX` — transpiles each `.jsx/.tsx/.ts/.js` file with Babel standalone.
- `createImportMap` — builds an ES module import map; maps `@/` aliases and resolves third-party packages to `esm.sh` URLs; creates placeholder stub modules for missing local imports.
- `createPreviewHTML` — assembles the full HTML document with the import map, Tailwind CDN, inline styles from `.css` files, and a React error boundary.

Entry point resolution order: `/App.jsx` → `/App.tsx` → `/index.jsx` → `/index.tsx` → `/src/App.jsx` → first `.jsx`/`.tsx` found.

### Auth

JWT-based session stored in an `httpOnly` cookie (`auth-token`). `src/lib/auth.ts` handles sign/verify using `jose`. Middleware (`src/middleware.ts`) guards `/api/projects` and `/api/filesystem`. Anonymous users can generate components; projects are only persisted for authenticated users.

Anonymous work (messages + file system snapshot) is kept in `sessionStorage` via `src/lib/anon-work-tracker.ts` so it can be offered for save after sign-up.

### Data model

- `User` — email + bcrypt password.
- `Project` — belongs to an optional `User`; stores `messages` (JSON array) and `data` (serialized `VirtualFileSystem`) as text columns. Anonymous projects have no `userId`.

### Key contexts

- `FileSystemContext` — owns the client-side `VirtualFileSystem`, exposes `handleToolCall` and `refreshTrigger`.
- `ChatContext` — wraps Vercel AI SDK's `useChat`; passes `files` snapshot and optional `projectId` in every request body.

### System prompt / model

The generation system prompt lives in `src/lib/prompts/generation.tsx` and is sent with `cacheControl: { type: "ephemeral" }` for prompt caching. The model is `claude-haiku-4-5` (set in `src/lib/provider.ts`).

### Testing

Tests use Vitest + jsdom + React Testing Library. Test files live in `__tests__/` directories adjacent to the code they test.
