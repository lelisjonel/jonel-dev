---
title: "Webflow MCP: How I Use Claude on Real Webflow Work"
description: "How I use the Webflow MCP server with Claude on client work: scheduled publishes, CMS exports and site checks, plus its limits and the rules I follow."
pubDate: 2026-12-11
tags: [Webflow, AI]
cover: ./images/cover-claude-webflow-mcp.png
coverAlt: "Cover: Webflow MCP, how I use Claude on real Webflow work, with a terminal showing an AI agent running pre-publish checks on a Webflow site"
---

The **Webflow MCP** server lets an AI assistant like Claude read and change a
Webflow site for you: pages, CMS items, assets, publishing. It got a lot of
attention this year, so I want to show what it actually does on real Webflow
work, where it falls short, and the rules I follow when I let it near a client
site. This post is for Webflow developers and agencies deciding whether it
belongs in their workflow.

## What is the Webflow MCP server?

MCP stands for Model Context Protocol. It's an open standard that gives AI tools
a safe, structured way to use other apps. Webflow's
[MCP server](https://developers.webflow.com/mcp) exposes a site's pages, CMS,
assets, styles and publishing as tools an AI agent can call.

You connect it once, approve which sites it can see, and then you can ask
things like "which pages on this site were changed since the last publish?" in
plain English. The agent can only do what your own Webflow account is allowed
to do.

## Webflow MCP 2.0 and 2.1: what changed in 2026

The server grew up fast this year:

- **MCP 2.0 (July 2026)** added governance: reusable agent instructions for
  brand and tone, design system rules, branch-based workflows, roles and
  permissions per site, page and locale, and an activity log that marks which
  changes came from AI.
- **MCP 2.1 (fall 2026)** added
  [GSAP interactions, Webflow Cloud and Campaigns](https://developers.webflow.com/home/changelog/2026/9/21),
  plus filtering and sorting CMS items by custom fields.
- Webflow says
  [more than 30% of its enterprise customers use MCP](https://www.cmswire.com/digital-experience/webflow-mcp-20-brings-governance-to-ai-site-building/),
  and nearly 90% of them connect through Claude.

Webflow's CEO, Linda Tong, put the risk well: "When an agent edits your
website, it's live the second it publishes." That line shapes how I use it.

## How to use Claude with the Webflow MCP server

Setup takes a few minutes:

1. In Claude, add the **Webflow** connector (or add the server to Claude Code).
2. Sign in to Webflow and authorize **only the sites you're working on**.
3. Ask Claude to list your sites to confirm it can see the right ones.
4. For canvas work (selecting elements, snapshots), open the site in the
   Designer and launch the **MCP Bridge App** from the Apps panel. Most other
   tasks, like CMS, pages and publishing, run without the Designer open.

One thing that caught me early: one authorization covers **one workspace**. If
a client's site lives in a different workspace, the agent won't see it until
you authorize that workspace too.

## How I use it on real Webflow work

These are tasks I've actually done with it. Client names are left out on
purpose.

### 1. A scheduled publish while I was asleep

A client needed a set of holiday promo landing pages to go live at 8 AM US
Eastern time. That's 9 PM in the Philippines, and the site also had an
unfinished page in progress that must **not** go live.

The MCP has no "publish at this time" action, so I scheduled an agent run
that used the MCP to:

1. **Check first:** confirm the unfinished page was still a draft, and that the
   promo pages were set to publish. If either check failed, stop and publish
   nothing.
2. **Publish the whole site**, because the new nav link and promo ribbon were
   site-wide, so a single-page publish wasn't enough.
3. **Check after:** open the new pages to confirm they were live, and confirm
   the unfinished page was still hidden.
4. **Report back** in the project's ticket.

It also caught something I'd have missed. Part of the unfinished work was
hidden with visibility off, and a hidden element in Webflow is **still in the
page's HTML**. Its copy is in the page source and a script embed inside it can
still load. Fine for a few days while waiting for assets, but worth knowing
before you rely on "hidden".

### 2. Exporting a CMS to rebuild a site in Astro

For a Webflow-to-Astro rebuild, I used the MCP to read the site's CMS
collections and save them as content files in the new project. It was
**read-only**: nothing on the Webflow site was changed or published. That's the
kind of job where the MCP is at its best: tedious, structured, and easy to check.

### 3. Checking sites before I link to them

When I add a project to my [Work page](/work), I link to the live site. I used
the MCP to list each site's custom domains and last publish date, so every link
points to the real production domain, not an old staging URL.

## Where the Webflow MCP falls short

From my own use and from agencies writing about theirs:

- **The Designer has to stay open for canvas work.** When the Bridge App isn't
  running, the agent can't see what's on the canvas, so I check those parts myself.
- **Classic interactions are invisible.** It only works with GSAP-based
  interactions.
- **Localization is partial.** It can update existing localized pages and CMS
  items, but can't create new localized CMS items yet.
- **A full-site publish ships everything pending,** including a teammate's
  unfinished changes.
- **Large results can be too big** for the assistant to read at once, so big
  audits work better in batches.

## My rules for using AI on a client's Webflow site

1. **Authorize only the sites I'm working on.** Nothing else.
2. **The agent drafts, I decide.** Nothing goes live until I've reviewed it and
   said go.
3. **Check before and after every publish,** with a plan that stops if
   something looks wrong.
4. **I still do the QA by hand,** in real browsers, using my
   [Webflow QA checklist](/blog/webflow-qa-checklist).
5. **The build stays clean.** Anything the agent touches still has to follow
   [Client-First](/blog/client-first-explained), so the next developer can
   find their way around.

## FAQ

**Is the Webflow MCP server free?**
Webflow doesn't charge separately for the MCP server. You need an AI client
like Claude, and some data (such as Analyze or Optimize) needs Webflow add-ons.

**Can the Webflow MCP build a whole site for me?**
It can create pages, styles and CMS items, but it can't create a new site, and
it still needs a developer to review layout, interactions and QA.

**Is it safe to connect AI to a client's Webflow site?**
It's as safe as the access you give it. The agent can only do what your account
can do, so limit it to the right sites and review everything before publishing.

## Final thoughts

The Webflow MCP doesn't replace knowing Webflow. What it does well is the
careful, repetitive work around a build: checks before a publish, exports,
audits. Used with clear rules, it lets me spend more time on the parts that
need a person. If you're weighing Webflow against a code-based stack, I compared
them in [Webflow vs Astro](/blog/webflow-vs-astro).
