<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

<!-- BEGIN:nextjs-agent-upgrade -->

## Next.js upgrade reminders

Upgrade reminders emitted by this project's installed Next.js CLI during `next dev` or `next build` are part of the `experimental.agentUpgrade` workflow. Follow these reminders' instructions while respecting user instructions declining upgrades.

<!-- END:nextjs-agent-upgrade -->

## Project: Port Burger

A small food ordering demo. Frontend only, 3 pages, phone first.

### Read before any work

| File             | Decides                                                                            |
| ---------------- | ---------------------------------------------------------------------------------- |
| `docs/SCOPE.md`  | What to build, how it works, prices of options, delivery, pickup, WhatsApp message |
| `docs/DESIGN.md` | Tokens, components, screens, exact words, the 12-item menu                         |

- Use the exact words, prices and addresses from these files. Don't make up any.
- If something is missing or the two files disagree, ask. Don't guess.
- If it is not in SCOPE.md section 3, don't build it.
- DESIGN.md section 12 lists old content that is still in the Doop design. Never use it.

### Structure

```
src/
├── app/
│   ├── layout.tsx
│   ├── globals.css            # Tokens from DESIGN.md section 2
│   ├── page.tsx               # Menu
│   ├── checkout/page.tsx
│   └── order/[id]/page.tsx
├── components/                # One component per file
├── config/shop.ts             # Name, WhatsApp, address, hours, collection points, fees
├── data/menu.ts               # 12 items and burger options
└── lib/
    ├── types.ts
    ├── price.ts               # Totals and RM formatting
    ├── slots.ts               # Delivery and pickup times
    ├── store.ts               # Cart and orders in localStorage
    └── whatsapp.ts            # Message text and link
public/images/                 # 12 JPG photos, names in DESIGN.md section 9
```

### Code rules

- TypeScript only, no `any`.
- Style with Tailwind and the tokens. No hardcoded colours, font sizes or radius in components.
- Keep money in sen as whole numbers. Format it only when showing it.
- Keep shop details in `config/shop.ts` and menu items in `data/menu.ts`, never inside components.
- Keep price, time slot and WhatsApp logic in `lib/`, as plain functions without React.
- Use Server Components by default. Add `"use client"` only where there is state or a click.
- Read `localStorage` and the current time in the browser only, after the first render, so the page doesn't mismatch.
- Use `next/image` for photos. If a photo is missing, show the fallback from DESIGN.md. Don't download or generate photos.
- Use a real `<button>`, `<a>`, `<label>` and `<dialog>`. Everything must work with a keyboard.
- Ask before adding any package. `@fontsource-variable/archivo` is already approved.

### How to work

1. Follow the build order in SCOPE.md section 7, one step at a time.
2. After each step, run the lint and build scripts in `package.json` and fix every error. The linter is Biome.
3. Check the screen at 390 and 1440 wide against DESIGN.md section 13.
4. Say what you built and what to check, then stop and wait before the next step.

Don't commit, push or deploy unless asked.
