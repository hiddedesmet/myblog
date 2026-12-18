---
layout: post
title: "I checked my Playwright MCP setup. Both configs said @latest"
date: 2026-12-17 07:00:00 +0000
categories: [AI, Security, MCP]
tags: [mcp, security, playwright, github-copilot, prompt-injection]
author: hidde
description: "My Playwright MCP server ran whatever npm called latest, with all 25 tools enabled. One of them describes itself as RCE-equivalent. Here's what I found, what a mobile preview actually needed, and the config I use now."
image: /images/playwright-mcp-preview.png
featured: true
toc: true
---

Playwright was the MCP server I trusted most. When I checked my setup in December, the repo's VS Code config and my Copilot CLI config both had the same line:

```json
"args": ["-y", "@playwright/mcp@latest"]
```

I'd picked the package and left npm to pick the version, without an install prompt if it needed to fetch one. My CLI config also exposed every Playwright tool with `"tools": ["*"]`. I hadn't read their descriptions.

I use Rob Bos's AI Engineering Fluency extension to see which skills and MCP tools I actually use. I wrote about that in the [July stocktake](/auditing-copilot-skills-stocktake#put-the-audit-where-the-work-happens). Knowing I use Playwright gave me a reason to keep it. It didn't tell me what I'd left it free to do.

## What `@latest` and `"*"` added up to

So I read the list. On the day I checked, `latest` resolved to `@playwright/mcp` 0.0.88. That release exposes 25 tools by default. Most are what you'd expect from a browser: navigate, click, type, take a screenshot. One is `browser_run_code_unsafe`, and the package README describes it like this:

> Run a Playwright code snippet. Unsafe: executes arbitrary JavaScript in the Playwright server process and is RCE-equivalent.

That's not hidden. It's in the README and in the tool description the agent receives. But with `"*"`, every CLI session that loaded Playwright could call it. I'd added a browser so an agent could look at web pages, and the same server could run code on my machine.

The package itself was cleaner than I expected. It has no install scripts, and it pins its two Playwright dependencies to exact versions. That also showed me what `latest` was pulling in that day: an alpha build of Playwright, `1.67.0-alpha-2026-12-17`. I'd have taken the next one without noticing.

## What a preview actually needed

The job I use Playwright for most is checking a post on a phone-sized screen before I publish it. For this post, that meant a 390-pixel viewport: does the cover load, does anything overflow, do the table and the diagram below fit?

That check needs a browser that can open the local preview. It doesn't need GitHub credentials, a shell, or a way to run code in the server process. Building the site does need a shell, but that happens before the browser opens the page. So the two jobs can live in different sessions:

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"monospace","fontSize":"15px","textColor":"#e6f4f4","primaryTextColor":"#e6f4f4","lineColor":"#64868a","edgeLabelBackground":"#17363c"},"flowchart":{"htmlLabels":false,"padding":20,"rankSpacing":44}}}%%
flowchart TD
    accTitle: Browser-only preview workflow
    accDescr: The repo session builds the site and hands off a preview URL. A separate browser session checks it at 390 pixels with four tools and no shell. I take any findings back to the repo session.
    Build("Repo session<br/>Build and serve")
    Preview("Browser-only session<br/>Check at 390 px<br/>Four tools, no shell")
    Review("Back to the repo<br/>Decide what to fix")
    Build -->|Preview URL| Preview
    Preview -.->|Cover and layout notes| Review

    classDef repo fill:#17363c,stroke:#54868b,stroke-width:2px,color:#e6f4f4
    classDef browser fill:#372a24,stroke:#d69a72,stroke-width:2px,color:#fff1e6
    class Build,Review repo
    class Preview browser
```

This was my own page on localhost. When I point the same browser at someone else's site, the agent reads text I didn't write. If that session also has a shell or `browser_run_code_unsafe`, a page can try to talk the agent into using them. Keeping those tools out of a preview session costs nothing, because the preview never needed them.

## Running the preview with four tools

I tried it on this post. I started 0.0.88 with:

```bash
npx -y @playwright/mcp@0.0.88 --isolated --headless --ignore-roots --viewport-size 390x844
```

from an empty directory. `--isolated` keeps the browser profile in memory, so none of my usual cookies or logins come along. `--ignore-roots` makes the working directory the workspace root, and Playwright MCP restricts its file access to that root by default. With an empty directory, there's nothing there to read.

The client side only allowed four tools: `browser_navigate`, `browser_evaluate`, `browser_take_screenshot`, and `browser_close`. The server still offered all 25. The four were enough. The page was exactly 390 pixels wide with no horizontal overflow, the cover loaded, the checklist table fit, and every diagram label sat inside its card.

What I gave up: the session couldn't click around or fill in forms, so I wrote the measurements into a single `browser_evaluate` call instead of letting it explore. That runs JavaScript inside the page, which is a different thing from running code in the server process.

This isn't a sandbox. The server process still runs as my user, and a short tool list doesn't change what that process could read at the OS level. It limits what the agent can ask the process to do. For pages I don't control, I'd go a step further and run the server in a container with nothing mounted.

## The config I use now

The repo config is pinned, and it uses an in-memory profile:

```json
{
  "servers": {
    "playwright": {
      "command": "npx",
      "args": ["-y", "@playwright/mcp@0.0.88", "--isolated"]
    }
  }
}
```

In the Copilot CLI config, the same pin goes in, and `"*"` becomes the tools a preview uses:

```json
"tools": ["browser_navigate", "browser_evaluate", "browser_take_screenshot", "browser_close"]
```

Both files need the change. Fixing only the repo file would have left the CLI launching whatever npm calls `latest`. When a new release comes out, I'll read the changelog and the tool list before moving the pin.

## What I check before keeping a server

| Check | What I want to know |
|-------|---------------------|
| Publisher and install | Can I trace the package to its publisher? Does it or its dependencies run install scripts? |
| Version and updates | Which version did I review, and can it change without me seeing a diff? |
| Tools | What does each tool's description say it does? Which ones does this task need? |
| Process access | What files, credentials, and network destinations can the server reach even if I disable tools? |
| Session access | If the agent reads a page I didn't write, can it also read private data and send it somewhere? |

For Playwright, the answers were mostly fine. The tool list was the one I'd skipped, and it was the one that mattered.
