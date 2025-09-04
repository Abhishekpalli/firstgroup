# Live Collaborative AI Editor (Next.js + Tiptap)

A small demo where users can chat with an AI assistant, apply AI-powered edits directly inside the editor, and (bonus) run a web-search agent to insert summaries.

> Built for quick demo — not production-hardened.

## Features
- **Tiptap editor** with selection-based **floating AI toolbar** (Shorten, Lengthen, To Table, Fix Grammar).
- **Right-hand chat**. Ask questions or request edits; the AI can optionally return an `{apply: {find, replace}}` directive that modifies the editor content.
- **Preview modal** shows *Original vs AI Suggestion* before confirm.
- **Bonus**: `/api/search` supports Tavily (if `TAVILY_API_KEY` is set) or a no-key DuckDuckGo fallback.

## Stack
- Next.js (App Router) + Tailwind
- Tiptap (StarterKit + Table)
- OpenAI or Anthropic (configure either key)
- Optional Tavily key for richer web search

## Quick Start (Local)
```bash
pnpm i # or npm i / yarn
cp .env.local.example .env.local
# add OPENAI_API_KEY=sk-... or ANTHROPIC_API_KEY=...
pnpm dev
```

## Deploy (Vercel)
1. Push this repo to GitHub.
2. Create new project on **Vercel**, import the repo.
3. In *Environment Variables*, add `OPENAI_API_KEY` (or `ANTHROPIC_API_KEY`). Optionally add `TAVILY_API_KEY`.
4. Deploy. That’s it.

## Deploy (Netlify)
- Use the **Next.js** preset. Add the same environment variables in Site settings → Environment.
- Build command: `next build` ; Publish directory: `.next`.

## Agent Example
Ask in chat: *"Find latest news on Next.js 15 and insert summary into editor."*
- The app will call `/api/search?q=Next.js 15 latest` (Tavily if key is present).
- The assistant can reply with a summary and `{apply: {find: "...", replace: "<p>Summary…</p>"}}` to inject into the editor.

## Notes
- The `{apply}` contract is deliberately simple (string replace on HTML) for demo speed.
- The floating toolbar uses a minimal prompt and shows a modal before replacing text.
- This demo is client-side heavy and not multi-user realtime; to make it *truly collaborative*, add CRDT (e.g., Y.js + tiptap-yjs) and a websocket relay (e.g., y-websocket or partykit).

## License
MIT — use freely for your test assignment.
