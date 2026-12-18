---
layout: post
title: "I checked my Playwright MCP setup. Both configs said @latest"
date: 2026-12-17 07:00:00 +0000
categories: [AI, Security, MCP]
tags: [mcp, security, prompt-injection, agents, supply-chain, agent-plugins]
author: hidde
description: "My Playwright MCP setup ran an unpinned package. Here's what I'd check before trusting an MCP server with a coding agent that can read files and run commands."
image: /images/playwright-mcp-preview.png
featured: true
toc: true
---

Playwright was the MCP server I trusted most. When I checked my setup in December, the repo's VS Code config and my Copilot CLI config both had the same line:

```json
"args": ["-y", "@playwright/mcp@latest"]
```

I'd picked the package and left npm to pick the version, without an install prompt if it needed to fetch one. My CLI config also exposed every Playwright tool. I hadn't read their full descriptions.

I use Rob Bos's AI Engineering Fluency extension to see which skills and MCP tools I actually use. I wrote about that in the [July stocktake](/auditing-copilot-skills-stocktake#put-the-audit-where-the-work-happens). Knowing I use Playwright gave me a reason to keep it. The config told me what I'd left it free to do.

## What that preview actually needed

I used Playwright to preview an earlier draft of this post at 390 pixels. The cover loaded, and the page didn't overflow horizontally. All three tables in that draft fit in a 338-pixel content column. For that check, all I needed was a browser that could open the local preview. I didn't need GitHub credentials or a tool that could push a change.

I did need a shell to build the site and start serving it. But that happened before Playwright opened the page. I could keep the build in my usual repo session and give a separate session the preview URL. If the browser found a layout problem, I'd want a note about what didn't fit. I could take that back to the repo session to fix it.

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"monospace","fontSize":"15px","textColor":"#e6f4f4","primaryTextColor":"#e6f4f4","lineColor":"#64868a","edgeLabelBackground":"#17363c"},"flowchart":{"htmlLabels":false,"padding":20,"rankSpacing":44}}}%%
flowchart TD
    accTitle: Proposed browser-only preview workflow
    accDescr: The repo session builds the site and hands off a preview URL. A separate browser session checks it at 390 pixels without a shell or repo credentials. I take any findings back to the repo session.
    Build("Repo session<br/>Build and serve")
    Preview("Browser-only session<br/>Check at 390 px<br/>No shell or repo access")
    Review("Back to the repo<br/>Decide what to fix")
    Build -->|Preview URL| Preview
    Preview -.->|Cover and layout notes| Review

    classDef repo fill:#17363c,stroke:#54868b,stroke-width:2px,color:#e6f4f4
    classDef browser fill:#372a24,stroke:#d69a72,stroke-width:2px,color:#fff1e6
    class Build,Review repo
    class Preview browser
```

I'd configured the session around a tool I wanted to add. Looking at the task gave me a better way to choose what access it needed. This was my own page on localhost. If I point the same browser at somebody else's site, the agent can read text I didn't write. If the agent also has a shell, a page can try to talk it into doing something outside the browser. The preview doesn't need that option in the first place.

There's also the process I start with `npx`. Hiding tools from the agent doesn't change which files that process can read. A fresh browser profile keeps my usual cookies out of the preview, but I'd still want to run the process somewhere it can't see my private repos or credential files.

For my local preview, I'd start with a short list: reach the preview URL, set the viewport, and inspect the page. I'd check the second session's actual tool list before opening the page. If it still has a shell, telling the agent not to use it hasn't changed the setup. I'd also check what files the browser process can access; a short tool list won't tell me which directories were mounted.

## What I'd check before keeping a server

| Check | What I want to know |
|-------|---------------------|
| Publisher and install | Can I trace the package to its publisher and review the install hooks and scripts? |
| Version and updates | Which version or commit did I review, and can it change without me seeing a diff? |
| Tools | What descriptions and parameters does the agent see? Which tools does this task actually need? |
| Process access | What files, credentials, and network destinations can the server reach even if I disable tools? |
| Session access | If the agent reads a public page, can it also read private data and send it somewhere? Where is that blocked or reviewed? |

For my setup, I'd start by reviewing a version and replacing `@latest` in both configs. Changing the repo file alone would leave my CLI launching whatever npm resolves as `latest`. I'd check both launch commands after the change, then review the diff before bumping either one. The pin covers the top-level package; for the same dependency tree each time, I'd install from a reviewed lockfile.

The repo config still says `@latest`, and I haven't rerun the preview in isolation. My next check is the same one at 390 pixels, with no mounted credentials, no access to private repos, and no shell tool. If the agent can still tell me whether the cover loaded and the checklist fits, that's the setup I'd keep for previews.
