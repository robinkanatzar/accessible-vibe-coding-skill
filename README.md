# Accessible vibe coding: a free skill for Lovable, Bolt, v0 and Claude

A free [agent skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) that teaches the AI building your website to make it **accessible as it builds**: pages that work with a keyboard, a screen reader, zoom and reduced motion. Written for the stack most AI site builders start from: React, Tailwind CSS and shadcn/ui.

Someone opens your site with a screen reader, or uses only a keyboard, or zooms to 200% to read. This skill stops the mistakes AI builders make most often from locking those people out:

- clickable `div`s instead of buttons, and icon buttons with no name
- focus rings removed, so keyboard users can't see where they are
- faint grey text that fails contrast, especially in dark mode
- placeholders instead of labels, and form errors that only show in a toast
- autoplaying carousels and animation that ignores "reduce motion"
- single-page apps that never tell a screen reader the page changed
- "accessibility overlay" widgets, which don't fix the code

It has two modes: **Build** (applied whenever the AI writes a page or component) and **Review** (ask "check this page for accessibility" for a ranked list of problems and fixes). It covers the basics of WCAG 2.2 AA.

## Install

**Lovable:** Workspace settings → **Skills** → **Add** → **Import from GitHub**, and paste:

```text
https://github.com/robinkanatzar/accessible-vibe-coding-skill/tree/main/accessible-vibe-coding
```

You need to be a workspace owner or admin. Or upload [accessible-vibe-coding.zip](https://zerotoaccessible.com/ai/downloads/accessible-vibe-coding.zip) with **Add** → **Upload ZIP**.

**Bolt:** import this repository's URL from the Skills settings, or upload the zip.

**Claude Code** (every project):

```bash
git clone https://github.com/robinkanatzar/accessible-vibe-coding-skill.git
cp -R accessible-vibe-coding-skill/accessible-vibe-coding ~/.claude/skills/
```

**Claude app:** download [accessible-vibe-coding.zip](https://zerotoaccessible.com/ai/downloads/accessible-vibe-coding.zip), then in Claude open **Customize**, then **Skills**, and upload the zip file.

## What it can't do

A skill reads and writes code. It can't open your site in a browser, so it can't measure rendered contrast, walk the real keyboard order, or hear what a screen reader says. Before you launch, test with a keyboard and a screen reader, or run a browser audit.

The [Web Sidekick](https://zerotoaccessible.com/ai/web/) does that: it audits your published site in a real browser, explains each finding by WCAG rule, and gives you a report you can share. It works in Lovable, Bolt, v0, Replit, Claude and Cursor. [How to set it up in Lovable](https://zerotoaccessible.com/ai/web/lovable/).

Made by [Robin Kanatzar](https://zerotoaccessible.com/about/) at [Zero to Accessible](https://zerotoaccessible.com). Ideas and requests: the [public ideas board](https://github.com/robinkanatzar/sidekicks-feedback/discussions/categories/ideas).
