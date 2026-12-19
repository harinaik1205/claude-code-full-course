## Notes: [Claude Code Settings - Claude Code Full Course - (EP06)](http://www.youtube.com/watch?v=BNL5RnjKpGg)

### 1. Settings Hierarchy & Precedence

- Claude Code settings can be controlled across **5 levels**, though most day-to-day work uses the bottom three [[00:43](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=43)], [[01:44](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=104)]:

- **Managed by IT team:** Highest priority (team/enterprise policy) [[00:50](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=50)].
- **CLI launch flags:** Temporary settings passed when launching Claude for that session [[01:02](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=62)].
- **Local project settings** (`settings.local.json` in `.claude/`, typically gitignored): Closest to the project; highest priority among local/repo files [[01:14](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=74)], [[02:13](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=133)], [[02:45](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=165)].
- **Project settings** (`settings.json` in `.claude/`): Committed to Git to share conventions with the team [[01:23](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=83)], [[02:05](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=125)].
- **User settings** (`settings.json` under the root/home `.claude/` folder): Applies across all sessions [[01:32](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=92)], [[01:51](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=111)].

**How files combine:**

- Settings merge into one effective configuration per session [[02:26](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=146)].
- **Deny rules** always take preference regardless of level [[02:53](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=173)].
- Closer files override conflicting values (e.g., model or API base URL), while arrays/allowlists merge or append [[02:41](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=161)], [[03:01](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=181)], [[03:20](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=200)].

---

### 2. Model, Effort & Permissions

- **Model & effort:** Override the global default per project in `settings.json` [[03:51](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=231)]. For newer models, put effort configuration inside the model settings structure rather than relying on a plain user-level effort key alone [[04:18](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=258)].
- **Permissions:** Configure allow, deny, and ask lists to cut down repetitive permission prompts [[04:46](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=286)].
- **Default modes:** Six modes are referenced for controlling permission behavior (default, accept edits, plan, auto, don't ask, and bypass permissions) [[05:13](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=313)], [[05:35](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=335)].
- **Additional directories:** Grant Claude access outside the current project directory (such as a shared UI folder shown on screen) using `permissions.additionalDirectories` so the same permission rules apply there [[05:45](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=345)], [[06:04](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=364)].

---

### 3. Sandboxing & Hooks

- **Sandboxing:** Isolates execution (like shell/curl commands or risky post-install scripts) so writes outside the project directory are blocked when enabled [[06:24](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=384)], [[06:54](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=414)].
- **Hooks:** Lifecycle event triggers (before/after tool use, prompts, etc.) to customize Claude Code behavior [[07:31](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=451)].

---

### 4. Environment, Memory & Context Management

- **Environment variables:** Inject custom env vars for the session, including timeouts (e.g., Bash/curl timeout in ms), max output tokens, and MCP max output token limits (separate from `mcp.json` server configs) [[07:55](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=475)], [[08:49](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=529)].
- **Auto memory:** Enabled by default to record project preferences (e.g., using `pnpm`); can be disabled [[08:57](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=537)].
- **Auto-compact & idle compaction:** Shrinks context before it fills up or after inactivity—helpful for latency/context hygiene, though aggressive compaction can drop important details [[09:20](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=560)], [[10:05](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=605)].
- **Compact window tuning:** Check/adjust via `/auto-compact-window` (the speaker uses a balanced threshold like `500k` rather than waiting until near `900k`) [[10:32](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=632)], [[10:45](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=645)].
- **Bash output & history cleanup:** Adjust command output character limits (default `30,000` chars) and session retention via cleanup period days [[11:16](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=676)], [[11:31](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=691)].
- **Plans directory:** Move plan-mode files from the default user `.claude` location into a repo or custom path [[11:41](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=701)].

---

### 5. UI, Updates, IDE Schema & Sub-Agents

- **TUI & UX:** Full-screen TUI mode helps reduce flicker and cursor issues; customize `spinnerVerbs` (`append` vs `replace`) and toggle `spinnerTipsEnabled` [[12:07](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=727)], [[12:52](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=772)], [[13:01](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=781)].
- **Updates:** Pin auto-update channel to `stable` to avoid regressions [[13:10](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=790)].
- **JSON Schema (`$schema`):** Add the schema URL in `settings.json` for autocomplete and validation in VS Code [[13:29](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=809)].
- **Clear context on plan accept:** Helpful toggle to start implementation with a clean context window instead of carrying plan-phase noise [[14:03](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=843)].
- **Sub-agents & helpers:** Sub-agents inherit parent model/effort unless overridden; you can set sub-agent effort/model env settings and force overrides across sub-agents and helper agents when individual agent definitions specify their own models [[14:46](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=886)], [[16:12](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=972)].
- **Practical workflow tip:** You don't need to memorize every key—ask Claude to update `settings.json`, then verify that constraints like `force` flags were actually included before committing [[17:10](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=1030)], [[18:35](https://www.youtube.com/watch?v=BNL5RnjKpGg&t=1115)].
