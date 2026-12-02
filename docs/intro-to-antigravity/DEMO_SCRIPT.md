# Introduction to Antigravity — Live Demo Script

**Setup (Split Screen):**
- **Left half:** Slides (`docs/intro-to-antigravity/index.html` via `python3 -m http.server 8000 --directory docs`)
- **Right half:** Terminal in `../quotes-web`
- **Pre-flight before presenting:**
  - Ensure `../quotes-web` has a clean git working tree (`git status`).
  - Start the dev server in a separate tab/pane (`npm start`) so `http://localhost:4200` is ready for the Browser demo.
  - Ensure Chrome debug port `9222` is up (`dev-chrome`) for `/browser`.

---

## Slide 1: Title — Introduction to Antigravity
- **Action:** Show the terminal in `../quotes-web`. Run:
  ```bash
  agy
  ```
- **Talking point:** This is `agy`, the Antigravity CLI. Today we'll walk through the harness itself—just the core commands and controls—using `quotes-web`, a tiny Angular app.

---

## Slide 2: What is a "Harness"? (`agent = model + harness`)
- **(1) Action:** Ask a simple read-only question in `agy`:
  > `What does this app do? Keep it to 3 bullet points.`
- **Talking point:** `agent = model + harness`. You can drive this same harness from the **CLI (`agy`)**, the **Antigravity App**, or **IDE Extensions**—today we're using the CLI. Notice it doesn't guess: the harness gives the model tools to read `src/app/app.component.ts` and `quote-service.ts`, then returns a grounded answer.

---

## Slide 3 & Slide 4: Conversations — Session & In-Flight Control
- **(2) Exit:** Press `Ctrl+D` (twice) to exit `agy`.
- **(3) Continue (`agy -c`):** Re-launch right back into the same session:
  ```bash
  agy -c
  ```
- **(4) Inspect Trajectory (`Ctrl+O`):** Press `Ctrl+O` to expand and see the exact files it read to come up with the 3 bullets (press `Ctrl+O` again to collapse).
- **(5) Branch (`/fork`):** Run `/fork` to start a new "branch" and ask something off-topic:
  > `What version of python should we use?`
  *(Inappropriate since this is an Angular/TypeScript app—so let's abandon this branch!)*
- **(6) Return (`/resume`):** Run `/resume <original-id>` (or `/resume` and pick the original thread) to jump back to the clean thread without the Python detour.
- **(7) Side Question (`/btw`):** Ask which port the app runs on without cluttering the context window:
  ```
  /btw What port does ng serve use in this project?
  ```
  Press `Enter` or `Esc` to dismiss.
- **(8) Reset (`/clear`):** Run `/clear` to start a fresh conversation before moving on.

---

## Slide 5: `GEMINI.md` / `AGENTS.md`
- **Action:** Ask `agy`:
  > `What are the lint and test rules for this repo?`
- **Talking point:** Point out `../quotes-web/GEMINI.md` (already loaded automatically, even after `/clear`). It tells Antigravity to always run `npm run lint` and use `--watch=false --browsers=ChromeHeadless` for tests so it doesn't hang.

---

## Slide 6: `/plan` Mode
- **Action:** Draft an implementation plan artifact without editing code yet:
  ```
  /plan Add a simple text filter input above the quotes list so users can filter quotes by text or author.
  ```
- **Talking point:** `/plan` explores the codebase read-only, clarifies requirements if needed, and drafts a structured `implementation_plan.md` artifact before a single line of code is edited.

---

## Slide 7: Artifacts (`/artifact`, `Ctrl+R`, `Ctrl+G`, Commenting)
- **Action 1 (`/artifact` or `Ctrl+R`):** Open the Artifact Review panel:
  ```
  /artifact
  ```
- **Action 2 (Comment & iterate):** Add an inline comment on the plan (e.g., *"Hide the filter input when showing a single random quote"*) and send the feedback back to the model so it revises the plan.
- **Optional (`Ctrl+G`):** Press `Ctrl+G` in the prompt box to show opening a longer prompt in `$EDITOR`.
- **Talking point:** Plans live as reviewable **Artifacts** on disk, separate from chat scrollback—you can comment and iterate on the design before approving implementation.

---

## Slide 8: Models — Big, Small & 3P
- **Action:** Run:
  ```
  /model
  ```
- **Talking point:** Now that we have an approved plan, show the model picker:
  - **Small/Fast:** `Gemini Flash`, `Gemini 4 Hydrogen` for quick edits or simple questions.
  - **Big/Frontier:** `Gemini 4 Argon`, `Carbon`, `Neon` for planning & complex reasoning.
  - **3P:** `Claude Sonnet` / `Claude Opus` (and `OpenAI` coming soon) running inside the exact same Antigravity harness.
- Press `Esc` to close.

---

## Slide 9: Thinking Levels
- **Action:** Run:
  ```
  /effort high
  ```
  *(or `/effort low` vs `/effort medium`)*
- **Talking point:** Show how thinking level trades latency for reasoning depth—dial up for tricky bugs or design, dial down for routine edits.

---

## Slide 10: Orchestrator (`Implement`, Queued Messages & Steering, `/settings`)
- **Action 1 (Switch to Orchestrator):** Open `/model` and select `Orchestrator` (`gemini-pro-orchestrator`).
- **Action 2 (Implement):** Tell `agy` to execute the approved plan:
  > `Implement the plan and run npm run lint.`
- **Action 3 (Steer / Queue mid-build):** While `Orchestrator` is still working on the build/tests, send a follow-up detail to show **Queued Messages** vs. steering live:
  > `Also make sure the filter resets when clicking Get All Quotes.`
- **Action 4 (`/settings` while it's building):** Open `/settings` (alias `/config`) mid-run:
  1. Show **Tool Permissions** (`always-proceed`).
  2. Show **Queued Messages** (queue until the current turn finishes vs. direct/immediate send to steer mid-turn).
  Press `Esc` to close `/settings`.
- **Talking point:** Instead of manually switching between a larger planner and a smaller executor, `Orchestrator` pairs both behind one prompt—routing routine edits and lint/test runs to the smaller model, and handing back to the larger model if it hits friction. Meanwhile, `/settings` and queued messages let you steer or queue follow-ups without waiting for the build to finish.

---

## Slide 11: Diff
- **Action:** Once implementation finishes, run:
  ```
  /diff
  ```
- **Talking point:** `/diff` lets us inspect every line changed in `app.component.ts` and `app.component.html` right in the CLI before moving on.

---

## Slide 12: Browser
- **Action:** Make sure `npm start` is running in `../quotes-web` (`http://localhost:4200`), then run:
  ```
  /browser Open http://localhost:4200, verify the 3 quotes render, and type "Quote 2" into the filter input to confirm it filters down to 1 quote.
  ```
- **Talking point:** `/browser` delegates to the browser subagent to verify the real rendered UI in Chrome—closing the loop beyond unit tests.

---

## Slide 13: Skills (Tools)
- **Action:** Run:
  ```
  /skills
  ```
- **Talking point:** Browse the loaded global and project skills (`.agents/skills/`). Unlike `GEMINI.md` (always in context), Skills are loaded **on-demand** only when a task matches, and can bundle helper scripts and references.

---

## Slide 14: Learn
- **Action 1 (Give a correction/preference as a normal turn):**
  ```
  Always run npm test -- --watch=false --browsers=ChromeHeadless after modifying app.component.ts
  ```
- **Action 2 (Run bare `/learn`):**
  ```
  /learn
  ```
- **Talking point:** Instead of repeating the same instruction across sessions, `/learn` mines your recent correction from the conversation and turns it into a reviewable rule or skill proposal. (You can decline or approve the edit.)

---

## Slide 15: MCP (Model Context Protocol)
- **Action 1 (`/mcp`):** Run:
  ```
  /mcp
  ```
  *(or `agy mcp list` in a shell)*
- **Action 2 (Use an MCP server):** Ask `agy` to query live docs via `google-developer-knowledge`:
  > `Use the google-developer-knowledge MCP to find out how to deploy this app to Cloud Run with IAP enabled.`
- **Talking point:** MCP is the standard plug-in layer for external tools and data sources (GitHub, Cloud docs, Playwright, internal APIs). Toggle servers on/off right here, then use them naturally in your prompt.
- **Wrap-up:** Now that you know the `agy` harness basics, the next deck—**Agentic Engineering**—covers how to get the most out of it.

---

## Post-Demo Reset (`../quotes-web`)
To reset `../quotes-web` back to a clean state before your next run:
```bash
cd ../quotes-web
git checkout -- .
git clean -fd
```
