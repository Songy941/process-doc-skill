---
name: process-doc
description: >
  Write or update a running process narrative doc that captures how a design/build project evolved across sessions. Use this skill whenever the user asks to "keep a process doc", "capture what we worked on", "document the session", "update my case study notes", "log our decisions", or wants a record of design/product/tech decisions for portfolio or presentation purposes. This is NOT a changelog or task tracker — it's a narrative that tells the story of how something was made. Trigger at the start of a session (to set up the doc) or at the end (to write up what happened). Also trigger mid-session if the user says something like "note that" or "add this to the doc."
---

# Process Doc Skill

A living narrative of a project — what decisions were made, why, and how the work evolved. Used by the designer for portfolio write-ups, case studies, and as context for future AI sessions.

**Is:** Narrative record of design, product, and tech thinking.
**Is not:** Changelog, task list, or transcript.

---

## Document structure

Each project gets one doc. Each session appends a new entry.

```
# [Project Name] — Process Notes

## [Date] — [Session character: one-phrase description of what kind of session this was]

[Session narrative — see below]

---
```

---

## How to write a session entry

### Extracting from the conversation
Review the session and pull out:
- **What kind of session was this?** (concept exploration / design decisions / architecture / bugfix sprint / etc.) — one phrase, used as the session subtitle
- **What were we trying to figure out?** The question or goal going in
- **What shifted?** The key decisions, pivots, or realizations — especially what was rejected and why
- **What working agreements, constraints, or principles were established — and why?** Not just the rule, but the reasoning or failure mode behind it. The why is usually more useful than the what for future work. Captures things like principle docs, intentional deferrals, structural rules reached through back-and-forth.
- **What exists now that didn't before?** Concrete outputs or resolved questions
- **Did anything from a past decision get validated or disproven?** Not every session, but when a previous call pays off or falls apart, name it. "The no-CMS decision held — markdown edits stayed simple" or "the unified bucket broke down when we needed type-specific rendering." This is what turns process into portfolio evidence.
- **What's still open?** Loose threads for next time
### Writing the entry
- Write **named narrative sections** — not generic headers. The section title should state the insight, not just the topic. Use the designer's own language where possible.
  - Good: "The Pivot from Live AI to Daily Baking", "Dropping the Topic Picker"
  - Avoid: "Key Decisions", "What We Built"
- Use the extracted structure as **backstage scaffolding** — it shapes what you write, but doesn't appear as visible labels in the output
- Lead each section with the **before** ("We initially assumed X") then the **shift** ("We realized Y"), then the **why it mattered**
- **Always name what was almost built, rejected, or deliberately left out — and why the designer wanted it that way.** Go back to the conversation to find the actual reasoning; don't infer or invent it. What was intentionally deferred or avoided, and what was the designer trying to protect or preserve by avoiding it?
- End the entry with a short **loose threads** paragraph (not a list): what's unresolved, what to think about next session

### Writing style
- Simple, direct language. Write for a reader who wasn't in the session — human or AI
- No jargon without context. No filler phrases ("it was decided that", "we proceeded to")
- Concise: each section 2–5 sentences. Full entry readable in under 3 minutes
- First-person plural ("we decided", "we dropped") unless the designer is narrating solo reflection
- No closing sentence that restates what the paragraph already said. If the last sentence is just summarizing the one before it, cut it.

---

## Output format

Deliver as a `.md` file. First session: full file with project header + entry. Subsequent sessions: new entry block only, for the designer to append. Never modify or rewrite past entries.

---

## Example entry

```markdown
## 2026-03-12 — Concept: Core Flow and Onboarding Model

### Dropping the Multi-Step Wizard
We started with a four-screen onboarding flow — account setup, preferences, a tutorial, and a dashboard intro. It felt thorough but created too much friction before the user saw any value. We cut it to a single screen: one input, one action, straight to the core experience. The reasoning was that onboarding should earn each step; right now there aren't enough features to justify asking four questions upfront.

### The Feed Became the Product
We'd been treating the main feed as a secondary screen — something you'd reach after configuring your settings. Once we stripped onboarding back, the feed became the first thing users see. That forced us to make it useful on day one with zero configuration, which changed how we thought about defaults. Good defaults are now a product decision, not a UX polish task.

### One Content Type First
We considered supporting three content formats at launch — text, links, and media cards. We dropped links and media for now. Not because they're unimportant, but because supporting three formats before validating the core loop would split the design and engineering effort before we know what users actually want. We'll add formats once text is working well.

Still open: default sort order hasn't been decided — chronological feels safe but may not surface the most relevant content for new users.
```
