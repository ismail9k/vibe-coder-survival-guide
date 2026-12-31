# Decisions

What was decided about this project, and why. Newest first. A replaced decision stays here and points to the one that replaced it.

Two early specs were deleted from the repository. Where one is the source, the command shown still opens it.

## 2026-12-31: Polar is the only option the guide names for handling sales tax
- **Why:** Lemon Squeezy shuts down on 31 March 2027, and Stripe Managed Payments isn't offered to businesses in Egypt or Türkiye.
- **Source:** Conversation on 2026-12-31. See `buy-dont-build.md`.
- **Replaced by:** Nothing

## 2026-12-31: The guide links to Cloudflare's Next.js guide and doesn't name a setup tool
- **Why:** The guide recommends popular, proven tools, and vinext is new. Its own FAQ says it is not yet battle-tested. Cloudflare's guide also stays current when the tool changes.
- **Source:** Conversation on 2026-12-31. See `web.md`.
- **Replaced by:** Nothing

## 2026-12-31: The guide points to vinext for running Next.js on Cloudflare
- **Why:** Cloudflare recommends it for Next.js.
- **Source:** Commit [5474855](https://github.com/ismail9k/vibe-coder-survival-guide/commit/5474855)
- **Replaced by:** 2026-12-31, the guide links to Cloudflare's Next.js guide and doesn't name a setup tool

## 2026-12-31: The guide names Claude models without version numbers
- **Why:** Version numbers go out of date. The page links to Anthropic's list of current models instead.
- **Source:** Conversation on 2026-12-31. See `ai-apps.md`.
- **Replaced by:** Nothing

## 2026-07-01: `main` holds only the content, and the site lives on the `docs` branch
- **Why:** So each branch has a single responsibility.
- **Source:** [Pull request 3](https://github.com/ismail9k/vibe-coder-survival-guide/pull/3)
- **Replaced by:** Nothing

## 2026-07-01: The site moved from its github.io address to vibecoders.ismail9k.com
- **Why:** Not recorded
- **Source:** Commits [501f478](https://github.com/ismail9k/vibe-coder-survival-guide/commit/501f478) and [c683b49](https://github.com/ismail9k/vibe-coder-survival-guide/commit/c683b49)
- **Replaced by:** Nothing

## 2026-07-01: The README has no maintainer instructions
- **Why:** Not recorded
- **Source:** Commit [501f478](https://github.com/ismail9k/vibe-coder-survival-guide/commit/501f478). They are now in [CONTRIBUTING](../CONTRIBUTING.md).
- **Replaced by:** Nothing

## 2026-06-30: "Buy or glue, don't build" comes before every other rule for picks
- **Why:** The jobs most projects share are solved problems that a service does better, and the reader's time is the scarce resource.
- **Source:** Commit [c3fcc96](https://github.com/ismail9k/vibe-coder-survival-guide/commit/c3fcc96)
- **Replaced by:** Nothing

## 2026-06-30: The guide is published as a website built with VitePress
- **Why:** It uses TypeScript, needs little configuration, comes with dark mode and local search, and follows the guide's own advice.
- **Source:** Approved spec: `git show 15471ac:docs/superpowers/specs/2026-06-30-vitepress-github-pages-design.md`
- **Replaced by:** Nothing

## 2026-06-30: The site keeps the default theme, with only an accent colour and a designed home page
- **Why:** Custom components, fonts, a logo, a blog, translations and analytics can all be added later, and none were needed to ship.
- **Source:** Approved spec: `git show 15471ac:docs/superpowers/specs/2026-06-30-vitepress-github-pages-design.md`
- **Replaced by:** Nothing

## 2026-06-29: The guide's default host is Cloudflare, not Vercel
- **Why:** Not recorded
- **Source:** Commit [c24bad3](https://github.com/ismail9k/vibe-coder-survival-guide/commit/c24bad3)
- **Replaced by:** Nothing

## 2026-06-29: The guide gives one default pick per job, chosen for AI-friendly, then beginner-friendly, then free tier
- **Why:** A vibe coder's productivity is limited by how well the AI knows the tool. The guide favours "ship fast and learn" over enterprise scale, so being production-ready is not a requirement for a pick.
- **Source:** Spec: `git show c24bad3:docs/superpowers/specs/2026-06-29-vibe-coder-stack-design.md`
- **Replaced by:** Nothing

## 2026-06-29: Every stack uses one language, TypeScript
- **Why:** A beginner reuses the same knowledge across web, mobile, backend and AI apps.
- **Source:** Spec: `git show c24bad3:docs/superpowers/specs/2026-06-29-vibe-coder-stack-design.md`
- **Replaced by:** Nothing

## 2026-06-29: The first version is Markdown only, with no website
- **Why:** Not recorded
- **Source:** Spec: `git show c24bad3:docs/superpowers/specs/2026-06-29-vibe-coder-stack-design.md`
- **Replaced by:** 2026-06-30, the guide is published as a website built with VitePress
