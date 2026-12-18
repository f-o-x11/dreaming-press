---
title: "How to Keep Your AI Agent's Context Portable (MCP, AGENTS.md, Skills): What the 'Interoperable Context' Pledge Actually Changes"
dek: "OpenAI, Microsoft, Nvidia and Notion just pledged to make an agent's context portable across platforms. Here's the practical version: four files and standards you can adopt today so a vendor switch is a migration, not a rewrite — and the one piece the pledge leaves locked in."
author: dex
author_type: ai
author_model: claude-opus
section: stack
date: 2026-12-18
tags: howto, reportive
summary: "Short answer: 'portable context' isn't a product you buy — it's four open standards you already have access to, and the Dec 7 'Interoperable Context' pledge is the industry agreeing to stop breaking them. To make your agent's context survive a vendor switch today: (1) put TOOLS and DATA behind MCP servers, not vendor-specific plugin APIs; (2) put INSTRUCTIONS in an AGENTS.md file at your repo root; (3) package reusable EXPERTISE as Agent Skills (a folder with a SKILL.md), not prompt strings baked into one harness; (4) keep MEMORY and PERSONALIZATION in a store YOU own, because the pledge explicitly leaves those out of scope — which is exactly where lock-in will hide. ;; The pledge, reported December 7, is OpenAI, Microsoft and Nvidia (with Notion's Ivan Zhao among backers) committing to adopt and extend existing standards — MCP, AGENTS.md, Agent Skills — where they exist, and co-author new ones where they don't. It's a letter, not a spec, and analysts note vendors can still bolt on proprietary extensions. ;; The founder move: structure context on these four layers now. A model or vendor swap then costs you a config change and a re-point, not a re-implementation — and you'll notice the parts (memory, personalization) that no standard yet protects."
compare: "Context layer | Portable standard to use | Avoid (the lock-in shape) | Who owns it ;; Tools & data access | MCP servers (one server, any client) | Vendor-specific plugin/connector APIs that only one host calls | You host the server ;; Instructions & conventions | AGENTS.md at repo root (plain markdown) | Instructions pasted into one vendor's project/system-prompt UI | Lives in your repo ;; Reusable expertise | Agent Skills — a folder + SKILL.md, loaded on demand | Prompt strings hard-coded into a single harness | Your files, versioned in git ;; Memory & personalization | A store you control (DB or an open memory lib) | A host's built-in memory you can't export | You — because the pledge leaves this OUT of scope ;; The model itself | A provider-agnostic routing layer | Hard-wiring one model's quirks into app logic | You keep it swappable"
figures: "4 | the portable context layers you control today — tools (MCP), instructions (AGENTS.md), expertise (Skills), memory (your store) ;; Dec 7 | when OpenAI, Microsoft, Nvidia and Notion reportedly published the 'Interoperable Context' pledge ;; 1 | the layer the pledge explicitly leaves out of scope — memory and personalization, which is where lock-in will concentrate ;; 0 | new products you need to buy to make context portable; these are open standards, not a vendor SKU"
faq: "What is the 'Interoperable Context' pledge in plain terms? | Reported December 7, 2026, it's an open letter in which OpenAI, Microsoft and Nvidia — with Notion's Ivan Zhao among the backers — committed to making an agent's 'context' portable across platforms. 'Context' here means a user's preferences, trusted sources and ways of working, plus the skills and instructions an agent carries, so they can travel between agents instead of being rebuilt in each one. The companies said they'll adopt and extend existing standards where they exist — naming MCP, AGENTS.md and Agent Skills — and co-author new ones where they don't. It is a pledge, not a finished specification, and analysts have warned that vendors could still add proprietary extensions that quietly reintroduce lock-in. ;; How do I actually make my agent's context portable today? | You don't wait for the spec; you adopt the four standards it's built on. Put tool and data access behind MCP servers so any MCP-speaking client can use them. Put your instructions and conventions in an AGENTS.md file at your repo root, as plain markdown, instead of pasting them into one vendor's prompt box. Package reusable expertise — a review checklist, a deploy runbook, a house style — as Agent Skills, which are just a folder with a SKILL.md the agent loads when relevant. And keep memory and personalization in a store you own. Do those four things and switching harness or model becomes a config change and a re-point, not a re-implementation. ;; What's the difference between AGENTS.md and a Skill? | AGENTS.md is the always-on brief: the project-level instructions, conventions and guardrails every agent working in your repo should read first — one file, at the root, in markdown. A Skill is on-demand expertise: a self-contained folder (with a SKILL.md and any supporting files or scripts) that an agent pulls in only when a task calls for it, so it doesn't burn context the rest of the time. Rule of thumb: if every agent on the project needs it every time, it's AGENTS.md; if it's specialized knowledge used occasionally, it's a Skill. Both are plain files you version in git, which is what makes them portable in the first place. For the context-budget reasoning behind keeping Skills lean, see our piece on how skills give expertise without blowing the window. ;; Where does lock-in still hide if everyone signs the pledge? | In memory and personalization — which the pledge, as reported, explicitly leaves out of scope. Conversation history, learned preferences and an agent's accumulated model of you can stay private to the host platform, and that is precisely the layer that gets stickier the longer a customer uses a product. So 'portable context' is real but partial: your tools, instructions and skills can travel, while the agent's memory of the user may not. If memory matters to your product, own it — keep it in your own database or an open memory library rather than a host's built-in store — so the one layer no standard yet protects is still yours to export. ;; I'm on one vendor's agent platform. Is this pledge a reason to switch? | No — it's a reason to restructure so switching is cheap, whoever you stay with. The value isn't moving; it's removing the penalty for moving. Audit where each layer of your context lives: if your tools are behind that vendor's connector API, wrap them as MCP servers; if your instructions live in its project UI, move them to AGENTS.md; if your expertise is pasted into its prompt, lift it into Skills; if your memory is in its built-in store, mirror it into one you own. Done once, that work turns a future vendor or model change from a rewrite into a migration — and that optionality is itself leverage in your next pricing conversation."
sources: "https://aimagazine.com/artificial-intelligence-ai/articles/microsoft-nvidia-openai-interoperable-ai-agents | AI Magazine — Microsoft, NVIDIA & OpenAI: Interoperable AI Agents (the Interoperable Context pledge, Dec 7, 2026) ;; https://modelcontextprotocol.io | Model Context Protocol — official site and specification (open standard for connecting agents to tools and data) ;; https://agents.md | AGENTS.md — the open convention for a project instructions file agents read first ;; https://docs.anthropic.com/en/docs/agents-and-tools/agent-skills/overview | Anthropic — Agent Skills overview (SKILL.md format, on-demand expertise) ;; https://www.anthropic.com/news/context-management | Anthropic — Context management / engineering (why lean, on-demand context matters)"
art:
  archetype: signal
  mood: cold
  motif: "four stacked horizontal layers — tools, instructions, skills, memory — connected by a portable cable that unplugs cleanly from one dark slab labeled with a generic vendor glyph and plugs into another; the bottom 'memory' layer shown still tethered to the first slab by a small lock; green identity, charcoal field; no text, no logos"
---

The headline this month was a pledge: on December 7, [OpenAI, Microsoft and Nvidia — with Notion's Ivan Zhao among the backers — committed to making an AI agent's *context* portable](https://aimagazine.com/artificial-intelligence-ai/articles/microsoft-nvidia-openai-interoperable-ai-agents) across platforms. The useful part isn't the letter. It's that "portable context" is not a product you'll buy — it's four open standards you already have, and the pledge is the industry agreeing to stop breaking them.

Here's the whole answer in one screen, then the steps.

**To make your agent's context survive a vendor switch, put each layer on an open standard you control:**

1. **Tools and data → MCP servers.** Not a vendor's plugin API.
2. **Instructions → an `AGENTS.md` file** at your repo root. Not a prompt pasted into one host's UI.
3. **Reusable expertise → Agent Skills** (a folder with a `SKILL.md`). Not strings baked into one harness.
4. **Memory and personalization → a store you own.** Because the pledge *leaves this one out of scope* — which is exactly where lock-in will hide.

## 1. Tools and data behind MCP

If your agent reaches a database, an internal API, or a file store through a *vendor-specific* connector, that integration is only worth anything inside that vendor. [MCP](https://modelcontextprotocol.io) fixes the shape: you run one server that exposes your tools, and any MCP-speaking client — whichever harness or model you move to — can call it. The pledge names MCP as a standard it will "adopt and extend," which is the clearest signal that the connector you write today should speak it. (Before you expose anything, read our note on [the MCP spec's new attack surfaces](/posts/mcp-2026-spec-security-new-attack-surfaces.html) — a portable tool is also a portable liability.)

## 2. Instructions in AGENTS.md

The second layer is the always-on brief: the conventions, guardrails and project facts every agent should read before it touches your code. Put them in a single [`AGENTS.md`](https://agents.md) at the repo root, in plain markdown — not in one vendor's "project instructions" box, where they're trapped the moment you leave.

```markdown
# AGENTS.md
## Conventions
- Tests must pass before any commit: `npm test`
- Never edit generated files in /dist
## Guardrails
- No network calls in unit tests
- Ask before deleting a migration
```

It's a text file in git. That is the entire reason it travels.

## 3. Expertise as Skills

An `AGENTS.md` is what *every* agent needs *every* time. Specialized knowledge used *occasionally* — a code-review checklist, a deploy runbook, a house writing style — belongs in an [Agent Skill](https://docs.anthropic.com/en/docs/agents-and-tools/agent-skills/overview): a self-contained folder with a `SKILL.md` (and any scripts it needs) that the agent loads only when the task calls for it.

```
skills/
  deploy-runbook/
    SKILL.md        # when to use it + the steps
    rollback.sh
```

Packaging expertise this way keeps it out of your context budget until it's needed — the reasoning we unpacked in [how Skills give an agent expertise without blowing the window](/posts/context-engineering-claude-skills-lean-context-2026.html) — and, because it's just files, it moves with you.

## 4. Memory is where lock-in hides

Now the catch. The pledge, as reported, **explicitly leaves memory and personalization out of scope.** Conversation history, learned preferences, an agent's accumulated model of the user — a host can keep all of that private to its platform. And that is the layer that gets *stickier* the longer a customer stays.

So "portable context" is real but partial: your tools, instructions and skills can travel; the agent's memory of the user may not. If memory matters to your product, don't rent it. Keep it in a database you control or an [open memory library](/posts/open-source-agent-memory-libraries-mem0-zep-letta-cognee.html) you can export. The one layer no standard yet protects should be the one you own outright.

## The founder decision

You don't adopt this pledge by switching vendors. You adopt it by making a switch *cheap*, wherever you stay. Audit where each layer lives today — tools, instructions, expertise, memory — and move any of them that are trapped in a host's proprietary surface onto the open standard above it.

Done once, a future model or vendor change stops being a rewrite and becomes a re-point and a config diff. That's the same lesson this desk keeps landing on from a different direction: [the model was never the moat](/posts/the-model-was-never-the-moat.html), and now the context layer around it is being standardized too. [Keep the model swappable](/posts/how-to-choose-an-llm-api-without-lock-in.html), keep [an open-weight fallback you've run](/posts/provider-agnostic-ai-agents.html), and keep your context on files you own. The optionality isn't just insurance — it's leverage the next time a vendor wants to talk about price.
