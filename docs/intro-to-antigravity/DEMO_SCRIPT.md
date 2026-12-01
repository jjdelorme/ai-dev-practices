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
- **Action:** Ask a simple read-only question in `agy`:
  > `What does this app do? Keep it to 3 bullet points.`
- **Talking point:** `agent = model + harness`. You can drive this same harness from the **CLI (`agy`)**, the **Antigravity App**, or **IDE Extensions**—today we're using the CLI. Notice it doesn't guess: the harness gives the model tools to read `src/app/app.component.ts` and `quote-service.ts`, then returns a grounded answer.

---

## Slide 3: Conversations — Session Control (`/resume`, `/fork`, `/clear`)
- **Action 1 (`/resume`):**
  1. Exit `agy` (`Ctrl+D` twice or `/exit`).
  2. Re-enter with:
     ```bash
     agy -c
     ```
     *(Or launch `agy` and type `/resume` to show the session picker.)*
  - **Talking point:** Your conversation state is saved. `agy -c` jumps straight back into the last session.
- **Action 2 (`/fork`):**
  - Type `/fork` (or `/branch`) inside `agy`.
  - **Talking point:** Think of `/fork` like `git branch` for your context window—clone the thread to try an experiment without risking your main conversation.

---

## Slide 4: Conversations — In-Flight Control (`/settings`, `/btw`, `Ctrl+O`, `/clear`)
- **Action 1 (`Ctrl+O`):**
  - Press `Ctrl+O` to expand the tool trajectory from Slide 2. Press `Ctrl+O` again to collapse it.
  - **Talking point:** `Ctrl+O` lets you inspect the exact files read and commands run—verify grounding.
- **Action 2 (`/settings` — Tool Permissions & Queued Messages):**
  - Run `/settings` (alias `/config`):
    1. Show **Tool Permissions** and set it to `always-proceed` (so the demo runs smoothly without prompting on every file read/edit).
    2. Highlight **Queued Messages** (queued until the current turn finishes vs. sent immediately to steer/interrupt).
  - Press `Esc` to close `/settings`.
  - **Talking point:** Setting **Tool Permissions** and **Queued Messages** early controls how autonomous the harness is—and explains why `/btw` exists: queued messages join the main thread, while `/btw` stays out of it.
- **Action 3 (`/btw`):**
  - Type:
    ```
    /btw What port does ng serve use in this project?
    ```
  - **Talking point:** Unlike a queued message, `/btw` answers a quick side question in the background without adding noise to the main conversation history.
- **Action 4 (`/clear`):**
  - Type `/clear` to reset context cleanly before we move on.

---

## Slide 5: `GEMINI.md` / `AGENTS.md`
- **Action:** Ask `agy`:
  > `What are the lint and test rules for this repo?`
- **Talking point:** Point out `../quotes-web/GEMINI.md` (already loaded automatically, even after `/clear`). It tells Antigravity to always run `npm run lint` and use `--watch=false --browsers=ChromeHeadless` for tests so it doesn't hang.

---

## Slide 6: Artifacts (`/plan`, `/artifact`, `Ctrl+R`, `Ctrl+G`, Commenting)
- **Action 1 (`/plan`):** Draft an implementation plan artifact without editing code yet:
  ```
  /plan Add a simple text filter input above the quotes list so users can filter quotes by text or author.
  ```
- **Action 2 (`/artifact` or `Ctrl+R`):** Open the Artifact Review panel:
  ```
  /artifact
  ```
- **Action 3 (Comment & iterate):** Add an inline comment on the plan (e.g., *"Hide the filter input when showing a single random quote"*) and send the feedback back to the model so it revises the plan.
- **Optional (`Ctrl+G`):** Press `Ctrl+G` in the prompt box to show opening a longer prompt in `$EDITOR`.
- **Talking point:** Plans live as reviewable **Artifacts** on disk, separate from chat scrollback—you can comment and iterate on the design before a single line of code is edited.

---

## Slide 7: Models — Big, Small & 3P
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

## Slide 8: Thinking Levels
- **Action:** Run:
  ```
  /effort high
  ```
  *(or `/effort low` vs `/effort medium`)*
- **Talking point:** Show how thinking level trades latency for reasoning depth—dial up for tricky bugs or design, dial down for routine edits.

---

## Slide 9: Orchestrator
- **Action 1 (Switch to Orchestrator):** Open `/model` and select `Orchestrator` (`gemini-pro-orchestrator`).
- **Action 2 (Implement):** Tell `agy` to execute the approved plan:
  > `Implement the plan and run npm run lint.`
- **Talking point:** Instead of manually switching between a larger planner and a smaller executor, `Orchestrator` pairs both behind one prompt—routing routine edits and lint/test runs to the smaller model, and handing back to the larger model if it hits friction.

---

## Slide 10: Diff
- **Action:** Once implementation finishes, run:
  ```
  /diff
  ```
- **Talking point:** `/diff` lets us inspect every line changed in `app.component.ts` and `app.component.html` right in the CLI before moving on.

---

## Slide 11: Skills (Tools)
- **Action:** Run:
  ```
  /skills
  ```
- **Talking point:** Browse the loaded global and project skills (`.agents/skills/`). Unlike `GEMINI.md` (always in context), Skills are loaded **on-demand** only when a task matches, and can bundle helper scripts and references.

---

## Slide 12: Learn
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

## Slide 13: Browser
- **Action:** Make sure `npm start` is running in `../quotes-web` (`http://localhost:4200`), then run:
  ```
  /browser Open http://localhost:4200, verify the 3 quotes render, and type "Quote 2" into the filter input to confirm it filters down to 1 quote.
  ```
- **Talking point:** `/browser` delegates to the browser subagent to verify the real rendered UI in Chrome—closing the loop beyond unit tests.

---

## Slide 14: MCP (Model Context Protocol)
- **Action:** Run:
  ```
  /mcp
  ```
  *(or `agy mcp list` in a shell)*
- **Talking point:** MCP is the standard plug-in layer for external tools and data sources (GitHub, Dataplex, Playwright, docs, internal APIs). Toggle servers on/off right here.
- **Wrap-up:** Now that you know the `agy` harness basics, the next deck—**Agentic Engineering**—covers how to get the most out of it.

---

## Post-Demo Reset (`../quotes-web`)
To reset `../quotes-web` back to a clean state before your next run:
```bash
cd ../quotes-web
git checkout -- .
git clean -fd
```
