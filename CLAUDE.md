# CLAUDE.md — apex of `anysigma.com` monorepo

Standing brief lives in **[`AGENTS.md`](./AGENTS.md)**. Read it before doing anything in this repo.

## Canonical visual-discipline recipe (mandatory)

For any visual work in **any subdomain** (Zunou, Wonderful, IVS, future), the binding rules are:

📘 **[`docs/deck-recipes.md`](./docs/deck-recipes.md)** — 13 hard gates at the top: source-pill anchored bottom-right, one source per slide, ≤160 char source budget, no card extends past source strip, slide-tone vs accent never same family, HIGH rung first, multi-visual alignment, cards size to content, shared-data CSS vars aliased, deck matches reader narrative, headless-Chrome verification, nav controls + slide counter pinned, "Open the presentation" button label. Read first.

📘 **[`docs/recipes/visual-discipline.md`](./docs/recipes/visual-discipline.md)** — reader-page addendum (hero stack, section header shape, container width, card-grid consistency).

These two documents apply to every subdomain under `subdomains/`. Per-subdomain `AGENTS.md` files defer to them and may only add subdomain-specific tokens (e.g. brand palette).

## Per-subdomain briefs

Each subdomain has its own `AGENTS.md` (and sometimes `CLAUDE.md`) inside `subdomains/<slug>/`. Read that next for stack and conventions specific to the site you're touching.

## Claude Code specifics

- Prefer `Edit` over `Write` for incremental changes — only `Write` when creating a new file.
- Batch independent tool calls in a single message (e.g. parallel reads of multiple components).
- Don't run `pnpm dev` in the foreground from Bash — start it with `run_in_background: true` if you need it, otherwise just `pnpm build` to verify.
- Each subdomain is **static-only**. If the user asks for something that would need a server runtime, surface that constraint before writing code.
- When generating new mini-site content or slide-bearing routes, follow the data-flow pattern documented in `docs/deck-recipes.md` (single `src/data/<page>.ts` source of truth, reader at `src/pages/<page>.astro`, deck at `src/pages/<page>/present.astro`).
- Every claim with a number needs a primary-source citation in the data file.

## Verification before merging visual work

1. Render via headless Chrome at the target viewport (1280×720 for deck, desktop width for reader)
2. Run the deck audit (`/tmp/zunou-audit.mjs` or equivalent) to check gates programmatically
3. Squint at the slide from 2 m back. If any element is wrong-hierarchy or unreadable, the recipe is being violated

## Deploy discipline

Each subdomain has its own `deploy:check` script. The pattern is non-negotiable:
1. `pwd` — must end in `subdomains/<slug>`
2. `pnpm run deploy:check` — confirms `dist/<landing>/index.html` title, cwd, and `public/_redirects`
3. `pnpm wrangler pages deploy dist --project-name=<exact-cf-name> --branch=main`

CF Pages project names are set on Cloudflare side and passed via `--project-name`. The `name` field in `wrangler.toml` is decorative.

## When in doubt

Read **[`docs/deck-recipes.md`](./docs/deck-recipes.md)**. It has hard gates with verification recipes. The rules there govern every subdomain.
<!-- homelab-agent-workflow:begin -->
## Local and frontier implementation workflow

Use this workflow in Claude Code, Codex, Qwen Code, Pi and other supported
cluster clients. Existing user instructions, approvals, trust boundaries,
secret controls and the Definition of Done still apply. A model's answer
never grants permission, credentials, tools, tenant access or native authority.

1. Define the outcome, scope, protected paths and observable acceptance checks.
   Select the strongest **qualified standard local route** for this task from
   the canonical registry and runtime qualification evidence. Consider task
   quality, qualification freshness, current load, measured RAM headroom and
   competing work on the regular s1/p1 services. Do not select a model from its
   name, advertised size or availability alone, or invent a route or model ID.
2. Let that local route prepare the plan and risks. The current subscription
   frontier CLI validates the plan and boundaries before implementation starts.
   Claude and Codex use their signed-in subscription CLI sessions; no provider
   API key, raw provider API or metered cloud alias is a fallback.
3. Give local implementation one bounded step at a time, with an explicit
   deadline, retry budget, allowed files, revision and expected tests. The
   runtime selects operational limits; these instructions invent no numeric
   SLO. Never let a local attempt expand its own authority or silently continue
   after a failed tool, test, deadline or quality check.
4. At each checkpoint, the frontier reviewer inspects the **actual diff and
   test results** against the recorded revision. A local summary or successful
   process exit is insufficient. Replan or repair before the next step when
   evidence fails. Final review is independent and binds to the exact HEAD;
   follow the repository's applicable merge and deployment gates.
5. If a local route is unknown, stale, unavailable, slow or inadequate, stop
   that attempt at its bounded limit. Write a durable handoff with goal,
   revision, changed files, test evidence, remaining work and fallback reason.
   Transfer to the current subscription frontier only through the authorized
   runtime, or report the block. Never silently switch to an uncensored lane,
   a different model, an API-key cloud service or another identity. Explicit
   user-selected profiles remain explicit; no fallback creates that opt-in.

On reconnect, inspect the verified existing session and its durable checkpoint;
never start a duplicate implementation or lose pending work because a client
reconnected. Keep failures and handoffs visible. Registry/runtime enforcement
and native client loading need separate live evidence: copied rules or a model
name are not proof. Claim improvements only from measurements, not a promised
speed multiplier.
<!-- homelab-agent-workflow:end -->
