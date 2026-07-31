# TODO App Design

Date: 2026-07-31

## Purpose

A new standalone TODO app, independent from the existing `todo-next` (Next.js) and `todo` (Vite) projects in the user's home directory. Same stack as `todo-next` for consistency, but its own separate project.

## Stack

- Next.js 16 (App Router), React 19, TypeScript
- Tailwind CSS v4 (via `@tailwindcss/postcss`, no `tailwind.config.js`)

## Architecture

- `src/app/layout.tsx` — root layout: metadata, fonts
- `src/app/page.tsx` — server component; renders `<TodoApp />` only
- `src/components/TodoApp.tsx` — single `'use client'` component holding all state, handlers, and UI

No routing beyond the single page. No backend. No auth.

## Data Model

```ts
type Todo = {
  id: string;
  text: string;
  completed: boolean;
};
```

Stored as a JSON array in `localStorage` under the key `todos`. Loaded on mount via `useEffect`, saved on every change via a second `useEffect` watching the todos array.

## Features (basics only)

- Add a todo (text input + submit button / Enter key)
- Toggle complete/incomplete (checkbox)
- Delete a todo
- Edit todo text (click into inline edit mode, save on blur/Enter)

## Error Handling

- Ignore submissions with empty/whitespace-only text
- Wrap `localStorage` read in try/catch; fall back to an empty list if the stored value is missing or fails to parse

## Testing / Verification

No automated test suite (matches existing todo apps, which have none). Verify manually via `npm run dev`:
- add a todo
- toggle complete
- edit text
- delete
- reload the page and confirm todos persist
