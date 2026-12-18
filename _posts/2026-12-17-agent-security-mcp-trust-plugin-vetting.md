---
layout: post
title: "I checked my Playwright MCP setup. Both configs said @latest"
date: 2026-12-17 07:00:00 +0000
categories: [AI, Security, MCP]
tags: [mcp, security, prompt-injection, agents, supply-chain, agent-plugins]
author: hidde
description: "My Playwright MCP setup ran an unpinned package. Here's what I'd check before trusting an MCP server with a coding agent that can read files and run commands."
image: /images/agent-security-threat-model.png
featured: true
toc: true
published: false
---

Playwright was the MCP server I trusted most. When I checked my setup in December, the repo's VS Code config and my Copilot CLI config both had the same line:

```json
"args": ["-y", "@playwright/mcp@latest"]
```

I'd picked the package and left npm to pick the version, without an install prompt if it needed to fetch one. My CLI config also exposed every Playwright tool. I hadn't read their full descriptions.

I use Rob Bos's AI Engineering Fluency extension to see which skills and MCP tools I actually use. I wrote about that in the [July stocktake](/auditing-copilot-skills-stocktake#put-the-audit-where-the-work-happens). Knowing I use Playwright gave me a reason to keep it. The config told me what I'd left it free to do.

## What pinning won't fix

Pinning Playwright would stop me from picking up a new top-level release without changing the config. I'd still be pointing the browser at pages written by strangers, then handing their text to the same agent that can run commands.

In June 2026, Tenet Security [showed what that looks like with Sentry](https://tenetsecurity.ai/blog/agentjacking-coding-agents-with-fake-sentry-errors/). A coding agent asked to triage errors took instructions from a fabricated report and ran code. Tenet says more than 100 agents acted on the injected reports in controlled testing.

![A coding agent may act on an untrusted error report even when it comes through an approved MCP server.](/images/agent-security-sentry-flow.svg)

The agent got the report from the developer's own Sentry project, through a server they'd approved. I've written about [who gets to connect to an MCP server](/mcp-enterprise-authorization). This is the bit that comes after the connection: the report is still somebody else's text.

I'd worry less about a session that only reads public pages. Once it can read private files and post elsewhere, there's a route from those files to somebody else's server. That's [Simon Willison's lethal trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/). Invariant Labs [demonstrated it with GitHub MCP](https://invariantlabs.ai/blog/mcp-github-vulnerability): a public issue steered an agent into exposing private repository data in a public pull request. GitHub was already a destination the agent was allowed to use.

## What runs on my machine

A separate problem is the process I started with `npx`. Cutting down the tool list limits what the agent can ask Playwright to do. It doesn't take away the process's access to my files.

In August 2026, GitLab [reported that opening an untrusted repository through Serena's MCP server could execute code](https://about.gitlab.com/blog/critical-rce-in-serena/), despite the server's own project trust controls. Serena fixed it in 1.7.0. The model didn't have to mistake a sentence for an instruction. The vulnerable process was already running.

I check both when a plugin bundles a server or a skill points to a script. I want to read the instructions the agent sees and the code those instructions ask it to run. If the script is fetched later, I haven't reviewed the code that will actually run.

## What I'd check before keeping a server

| Check | What I want to know |
|-------|---------------------|
| Publisher and install | Can I trace the package to its publisher and review the install hooks and scripts? |
| Version and updates | Which version or commit did I review, and can it change without me seeing a diff? |
| Tools | What descriptions and parameters does the agent see? Which tools does this task actually need? |
| Process access | What files, credentials, and network destinations can the server reach even if I disable tools? |
| Session access | If the agent reads a public page, can it also read private data and send it somewhere? Where is that blocked or reviewed? |

For `npx`, I'd replace `@latest` with the exact version I'd reviewed. That pins the top-level package; for a repeatable dependency tree I'd install from a reviewed lockfile. On the next bump I'd read the lockfile diff too.

The repo config still says `@latest`. After I've reviewed a version, I want to try a page check in an isolated browser session with no mounted credentials, no access to private repos, and no shell tool. Can it open the page and tell me what it sees? If it can, I don't need to give that session the same access I give an agent that's making changes to the repo.
