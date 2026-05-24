# process-doc

A skill for AI agents that writes a living process narrative for design and build projects — session by session, as you work.

This is not a changelog or task list. It's a narrative record of what decisions were made, why, and how the project evolved. Useful for portfolio write-ups, case studies, and giving future AI sessions context on a project.

---

## What it does

At the end of a session (or whenever you ask), the AI reviews your conversation and writes a dated entry capturing:

- The key decisions and what drove them
- What was rejected or intentionally left out — and why
- Working agreements or constraints established
- Outcomes that validated or disproved past decisions
- What's still open

Entries use named narrative sections ("The Pivot from Live AI to Daily Baking") rather than generic headers ("Key Decisions"). The writing is concise, plain, and structured for both humans and AI to read.

---

## Who it's for

Designers, developers, and builders who work with AI and want to capture the story behind their projects — not just what shipped, but how thinking evolved. Especially useful if you plan to write case studies, portfolio narratives, or hand off context to a new AI session.

---

## Compatibility

Works with any AI agent that supports skills or custom instructions — including Claude Code, Cursor, and any tool where you can provide a system prompt or skill file.

---

## Installation

**Claude Code**

```bash
cp -r process-doc ~/.claude/skills/
```

**Codex CLI**

```bash
cp -r process-doc ~/.codex/skills/
```

**Gemini CLI**

```bash
cp -r process-doc ~/.gemini/skills/
```

The skill is cross-agent compatible — the same `SKILL.md` works across all three without modification.

**Cursor**

Add `SKILL.md` to your repository and reference it in chat with `@SKILL.md`, or add the contents to your `.cursorrules` file.

**ChatGPT / Claude.ai (web)**

Copy the contents of `SKILL.md` and paste into your custom instructions.

---

## Usage

At the end of a session, say something like:

> "Write a process doc entry for what we worked on today."
> "Keep a progress doc."
> "Document this session."
> "Note that — add this to the doc."

The AI will produce a `.md` file (first session) or a new entry block to append (subsequent sessions). It will never rewrite past entries.

---

## Example output

```markdown
## 2026-03-12 — Concept: Core Flow and Onboarding Model

### Dropping the Multi-Step Wizard
We started with a four-screen onboarding flow — account setup, preferences, a tutorial, and a dashboard intro. It felt thorough but created too much friction before the user saw any value. We cut it to a single screen: one input, one action, straight to the core experience. The reasoning was that onboarding should earn each step; right now there aren't enough features to justify asking four questions upfront.

### The Feed Became the Product
We'd been treating the main feed as a secondary screen — something you'd reach after configuring your settings. Once we stripped onboarding back, the feed became the first thing users see. That forced us to make it useful on day one with zero configuration, which changed how we thought about defaults. Good defaults are now a product decision, not a UX polish task.

### One Content Type First
We considered supporting three content formats at launch — text, links, and media cards. We dropped links and media for now. Not because they're unimportant, but because supporting three formats before validating the core loop would split the design and engineering effort before we know what users actually want. We'll add formats once text is working well.

Still open: default sort order hasn't been decided — chronological feels safe but may not surface the most relevant content for new users.
---

## Files

- `SKILL.md` — the skill instruction file loaded by the AI
- `README.md` — this file
