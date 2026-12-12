Claude.md File:

1. An LLM is a stateless function: it only knows the tokens you send
   --> Across requests, you must send the information again each time if you want the LLM to remember you

2. Claude code is a harness. The LLM it uses needs your project facts every session.
   --> Without a way to remember, every new session means giving it the same information again and again.

3. CLAUDE.md is a markdown file that claude code loads at the start of every session
   --> Your common facts reach the LLM every session, without retyping.

4. AGENTS.md:
   --> Claude code reads AGENTS.md only when there is no CLAUDE.md. To use both, put @AGENTS.md on line 1 of CLAUDE.md.

--> CLUADE.md is how Claude remembers across sessions.
--> Claude doesn't learn from it: edit the file to change what it remembers.

--> CLAUDE.md is sent as a user message, after the system prompt.
--> Claude reads it like your own message: it tries to follow it, but a vague line is followed loosely.

--> CLAUDE.md is advice Claude reads, not a lock
--> Claude treats CLAUDE.md files as context. They aren't enforced configuration

--> To Block and action whatever claude decides, use a hook

--> CLAUDE.md - Claude reads it and decides.
--> A hook - Claude code runs it every time.

1. CLAUDE.md can live in four places:
   ![alt text](image-4.png) -> refer the image

--> All four levels are joined into one context, in this order.

1. Managed policy
2. User
3. Project
4. Local
   --> If two lines conflict, Claude may follow
   either: fix the conflict, don't rely on the order

HOW TO CREATE:

1. Run /init to get first CLAUDE.md
   --> Already have a CLAUDE.md? /init suggest improvements; it does not overwrite the file.
   --> Then add what Claude wouldn't discover on its own

2. With CLAUDE_CODE_NEW_INIT=1, /init asks you first

3. Create CLAUDE.md by hand

I have added **Claude.md – Claude Code Full Course – (EP03)** from Frontend Master as a source in your notebook so you can query it further at any time.

---

### Executive Summary

This video explains how to effectively create, configure, and maintain a **`CLAUDE.md`** file for **Claude Code** (and similar memory files like `AGENTS.md` for Codex or Gemini). Because LLMs are inherently stateless, `CLAUDE.md` acts as a persistent memory layer loaded at the start of every session to guide the model on project-specific rules, non-obvious caveats, and team workflows.

The presenter emphasizes keeping `CLAUDE.md` **lean and focused** (under 150–200 lines). Overloading the file wastes context bandwidth and degrades instruction-following performance.

---

### Detailed Notes

#### 1. Core Concept & Misconceptions

- **Why `CLAUDE.md` is needed:** LLMs do not retain memory between separate chat sessions. `CLAUDE.md` automatically injects persistent context at the beginning of each session.
- **How it works under the hood:** `CLAUDE.md` is **not part of the system prompt**. It is appended as a user message alongside the system prompt.
- **Advice vs Enforcement:** Rules in `CLAUDE.md` act as advice or context for the model. Hard rules or restrictions must be enforced using **Hooks**, not `CLAUDE.md`.

---

#### 2. Scope & File Hierarchy

`CLAUDE.md` files can exist in four locations, and their contents **append together**:

1. **Admin / Global Level:** Set by team administrators.
2. **User Level (`~/.claude.md`):** Applies across all projects on your local machine.
3. **Project Level (Root):** Checked into Git repository for the entire team.
4. **Local Project Level:** Kept private and ignored by Git.

> **Directory Loading Behavior:** In nested projects, parent `CLAUDE.md` files load at session initialization. Subfolder `CLAUDE.md` files load dynamically once Claude reads files inside those subdirectories.

---

#### 3. Three Methods to Create `CLAUDE.md`

- **Automatic (`/init`):** Claude scans the codebase and generates a baseline markdown file in ~30–40 seconds. _(Note: The video recommends stripping down most auto-generated text)._
- **Interactive Interview (`CLAUDE_CODE_NEW_OR_INIT=1` + `/init`):** Claude interviews the developer, asking targeted questions before generating the file.
- **Manual Creation:** Written by hand from scratch based on specific project needs.

---

#### 4. What to LEAVE OUT (Anti-Patterns)

Every line in `CLAUDE.md` competes for the model's attention bandwidth. Avoid adding:

- **Project Overviews & Folder Trees:** Claude can inspect directories and understand folder structures automatically within seconds.
- **Generic Coding Guidelines:** Do not dump general React or JavaScript best practices here. Place them in dedicated review guidelines instead.
- **Feature-Specific API Rules:** Use path-scoped rules (e.g. `.claude/rules/api.md`) so they only load when Claude edits files in that path.
- **Hard Enforcement Directives:** Commands like _"Always run pnpm"_ or _"Run linter before commit"_ belong in **Hooks**, not `CLAUDE.md`.
- **Bloated Instruction Files:** Keeping files over 200–500 lines causes instruction-following quality to degrade rapidly.

---

#### 5. What to INCLUDE (Mental Models & Essential Categories)

##### Decision Framework (Mental Model)

- **Rule of Two:** Add a rule if Claude repeats the same mistake twice or if you find yourself repeating the same code review feedback twice.
- **The Discovery Test:** Ask: _"Could Claude find this in the code, and would it actually look?"_ If the answer to both is **Yes**, leave it out of `CLAUDE.md`.

##### Three Essential Categories to Add:

1. **High-Level Project Context (1–2 sentences):** Describe the core purpose of the app in natural language (what problem it solves), which cannot be inferred from code alone.
2. **Project-Specific Caveats & Legacy Warnings:**
   - Non-obvious quirks (e.g., `Use getEnv() instead of process.env`).
   - Migration warnings (e.g., _"Half the codebase uses Tailwind, but new styles must use CSS Modules"_).
   - Explicit warnings about legacy/bad code areas so Claude does not copy bad patterns.
3. **Working Guidelines & Rules of Engagement:**
   - **Comments:** Add comments only when the "why" is non-obvious; avoid generic comments.
   - **Task Focus:** Stick strictly to the assigned task; do not fix unrelated TODOs or existing bugs ("side quests").
   - **Verification:** Specify verification steps (e.g., _"Check rendered output in browser when done"_).
   - **Uncertainty:** Tell the agent to ask questions rather than making assumptions or guesses.

---

#### 6. Best Practices & Pro Tips

- **Line Budget:** Keep your `CLAUDE.md` under **150–200 lines**.
- **Skip Persona Prompting:** Role-playing prompts (e.g., _"You are a 10x Senior Engineer"_) waste token bandwidth on modern frontier models.
- **Positive Framing with Reasons:** Instead of saying _"Don't do X"_, tell the model _"Do Y because [Reason]"_. LLMs fixate on negative mentions without context.
- **Progressive Disclosure:** Avoid using `@file.md` references inside `CLAUDE.md` unless you want the file contents forcefully loaded at all times. Simply mention the file path textually (e.g., `docs/api.md`) so Claude accesses it only when required.
- **Regular Audits:** Review and prune `CLAUDE.md` weekly or monthly to remove stale rules.
- **Inspection:** Run `/context all` in Claude Code to list all `CLAUDE.md` files active in your current session.
