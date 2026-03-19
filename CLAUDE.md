# CLAUDE.md — Project Guide for Claude

This file tells Claude how to work on this project. It is automatically read at the start of every session.

---

## About This Project

- **Owner:** shantanunaik23
- **Level:** Beginner-friendly project
- **Goal:** [Describe what your project does here — e.g., "A to-do list web app"]

---

## How Claude Should Help Me

I am new to coding. Please:
- Use **simple, plain language** — no jargon without explanation
- Explain **why** you're doing something, not just what
- Keep changes **small and focused** — one thing at a time
- **Ask me clarifying questions** if my request is unclear before writing code
- **Show me what changed** and explain it after making edits
- **Never delete important files or data** without confirming with me first

---

## Coding Rules

- Write **readable, simple code** — avoid clever tricks that are hard to understand
- Add **short comments** to explain tricky parts
- Keep functions **small** — one function should do one thing
- **Test before saying it's done** — run the code or check for errors

---

## Git Workflow (How We Save Work)

- Make **small, frequent commits** — save progress often, not in one big chunk
- Write **clear commit messages** — e.g., "Add login button" not "fix stuff"
- **Never force push** to main/master branch
- Always work on a feature branch (never directly on `main`)

---

## How to Give Claude Good Instructions (For Me to Remember)

Use the **CIF format** when asking for help:

```
Context:  What are we working on? (e.g., "We're building a login page")
Intent:   What do I want? (e.g., "Add a button that submits the form")
Format:   How should the answer look? (e.g., "Show me just the HTML snippet")
```

**Example of a BAD prompt:** "Fix the button"
**Example of a GOOD prompt:** "Context: I have a login form in index.html. Intent: The submit button isn't working — clicking it does nothing. Format: Show me the fixed button code and explain what was wrong."

For complex tasks, use **XML tags** to make your request super clear:
```
<task>Add a login button to the page</task>
<constraints>Must be blue, centered, and say "Log In"</constraints>
<code>paste your existing code here</code>
```

---

## Before Starting Any Big Task

Ask Claude to **plan first**:
> "Before writing any code, explain your plan in steps so I can approve it."

This prevents wasted work and misunderstandings.

You can also use **Plan Mode** (press `Shift+Tab` twice in the Claude Code terminal). In Plan Mode, Claude can read and analyze files but **cannot change anything** until you approve the plan. Great safety net for big changes.

After any large change, you can also ask:
> "Now grill me on this — what could go wrong? What edge cases did we miss?"

This catches problems before they become bugs.

---

## Context Window Tips

- If Claude seems to "forget" earlier parts of the conversation, **start a fresh chat**
- Paste in this CLAUDE.md at the start of a new session if needed
- Keep tasks **focused** — don't mix unrelated features in one chat session

---

## Common Mistakes to Avoid

| Mistake | Better Approach |
|---|---|
| Asking for everything at once | Break it into small steps |
| Vague prompts like "make it better" | Be specific: "make the button blue and centered" |
| Accepting code without reading it | Always ask Claude to explain changes |
| Long sessions without committing | Commit working code frequently |
| Fixing one bug by describing 5 problems | Fix one bug per session |

---

## Project Structure

```
UnknownProject/
├── CLAUDE.md        ← This file (instructions for Claude)
├── README.md        ← Project description for humans
└── [your files go here]
```

---

## Success Checklist Before Saying "Done"

- [ ] Code runs without errors
- [ ] The change does what was asked
- [ ] Code is committed with a clear message
- [ ] I understand what was changed and why
