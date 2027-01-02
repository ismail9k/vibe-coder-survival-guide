# Vibe Coder's Survival Guide

> The opinionated, AI-friendly stack and learning path for people who build with AI.

📖 **Read it online:** https://vibecoders.ismail9k.com/

## What it is

You're shipping real things with an AI assistant. But there's a whole layer of tooling a real project needs that nobody told you about — the reason you ask the AI to "make my code neat" instead of installing a [formatter](./glossary.md#formatter), because you didn't know formatters exist. This guide closes that gap.

## Who it's for

People building software with AI who **don't know what they don't know.** You can describe what you want and get working code, but you're unsure which tools to use, what's missing from your setup, or what to learn next. No computer-science degree assumed.

## How to run it

There is nothing to install: read it here or [online](https://vibecoders.ismail9k.com/). To run your own copy of the site, see [Running the site locally](./CONTRIBUTING.md#running-the-site-locally).

## Docs

- [Architecture](./docs/architecture.md): how the site is built and published
- [Project glossary](./docs/glossary.md): the words this project uses
- [Decisions](./docs/decisions.md): what was decided, and why
- [Contributing](./CONTRIBUTING.md): how to suggest a change

## How to use this

- **New to this?** Start with the [Learning Path](./learning-path.md) — a leveled, ordered route from fundamentals to shipping.
- **Know what you're building?** Jump straight to your domain: [Web](./web.md), [Mobile](./mobile.md), [Backend](./backend.md), or [AI Apps](./ai-apps.md).
- **Everyone, regardless:** read the [Universal Toolbelt](./universal-toolbelt.md). It's the tools every project needs and the ones beginners most often miss.
- **Stuck on a word?** The [Glossary](./glossary.md) defines the main terms in plain language.

## The opinion

This guide gives you **one default pick per job**, not a menu. The picks follow three rules, in order:

1. **AI-friendly** — popular, well-documented tools that AI assistants handle well. Your speed depends on how well the AI knows the tool.
2. **Beginner-friendly** — gentle learning curve, great docs, big community.
3. **Free tier** — ship without a credit card.

And one rule above all three: **buy or glue, don't build.** Almost everything your project needs — auth, payments, image hosting, email, an affiliate program, scaling — is a solved problem that someone hosts better than you will. Use it. Build it yourself only when you've actually hit a wall the service can't clear, not before. Your time is the scarce resource; spend it on the one thing that's actually *your* idea. See **[Buy, Don't Build](./buy-dont-build.md)** for the job-by-job picks.

One language end to end — **[TypeScript](./glossary.md#type-checker--typescript)** — so the same knowledge carries across web, mobile, backend, and AI. The bias is **ship fast and learn**, not enterprise scale. When something is overkill for a beginner, we say so in a "Don't bother yet" list rather than pretending it doesn't exist.

## Index

- **[Universal Toolbelt](./universal-toolbelt.md)** — the tools every project needs (read this first)
- **[Buy, Don't Build](./buy-dont-build.md)** — the jobs to outsource instead of building yourself
- **[Web](./web.md)** — the default web stack
- **[Mobile](./mobile.md)** — the default mobile stack
- **[Backend](./backend.md)** — the default backend / API stack
- **[AI Apps](./ai-apps.md)** — the default LLM-app stack
- **[Skills & Plugins](./skills-plugins.md)** — extending your AI assistant 🚧 *(todo)*
- **[Learning Path](./learning-path.md)** — what to learn, in what order
- **[Glossary](./glossary.md)** — plain-language definitions
