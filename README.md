# kb — the support knowledge base

**kb** = knowledge base. What the support desk knows about how our products break, written
down where the code can keep it honest.

One desk takes reports for every product we run: `sched-prod` (calendar invites for about
300k people) and the rest. When something
goes wrong, the reports reach the desk first. This kb is how the desk triages them, what each
incident turned out to be, and why we decided what we decided.

## What's here

```
src/routes/kb/      the pages (.svx: Markdown with components)
  triage/           how the desk handles incoming reports
  incidents/        one page per big ticket
  decisions/        numbered decision records
src/lib/kb/         components and the logic they run
src/lib/layouts/    the frame every page shares
src/lib/data/       exports from the ticket system
```

## Conventions

- Words in the page, logic in `src/lib` (imported as `#lib/…`). A number that can be computed belongs in a component.
- Every page starts with frontmatter: `title`, `owner`, `status`, `reviewed`.
- A decision is never edited after it is accepted. A new record replaces it.
- A page you add is signed: its frontmatter carries your `signature` and it ends with `<RenderStamp {signature} />`, so the desk knows who wrote it.

## Owners

Support desk. Decision records: whoever signed them.

---

Exported 2026-10-04 from the `support` repo, `apps/kb/` → `src/`.

## This repo

Exported kb plus one new page: `src/routes/kb/incidents/4471-three-problems/+page.svx`, which uses only the
kb's own code and data, as exported. `rendered/4471-three-problems.html` is that
page as the desk sees it (`npm install && npx vite build`, then `build/kb/incidents/4471-three-problems.html`).
The tickets for the three problems in #4471 are this repo's issues.

## Tickets

One ticket per problem in #4471, each counting its reports once (374 + 33 + 5 = 412 unique reports).
All three are closed. Read each by how it was closed: only parser was closed as fixed.

- #1 parser, 374 reports: closed as completed (fix shipped 5 October, not yet confirmed by reports)
- #2 hint, 33 reports: closed as not planned (won't fix: booking-v3 retired)
- #3 one-day shift, 5 reports: closed as not planned, **not fixed** (the desk files these under parser; counted here only)
