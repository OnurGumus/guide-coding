# Guide Coding

**Stop Vibe Coding, enter Guide Coding.**

You write the code. AI guides you, one step at a time.

![Guide Coding in VS Code: type a goal, get a plan of small steps, write each step yourself, and the AI reviews your attempt](https://raw.githubusercontent.com/OnurGumus/guide-coding/main/images/guide-coding-demo.gif)

Guide Coding is a VS Code extension that plans a coding task with the model of your choice and then walks you through it. It does not write the code for you. Each step shows up in the editor, right where the code belongs: what to do, why, and where.

- **The human writes, the AI guides.** The model plans, explains, hints and reviews. You type.
- **Understanding is the goal.** You finish a task knowing why the code is the way it is, not only holding code that works.
- **Generating code is a choice, not the default.** Show code, Preview and Apply are there when you want them, one level at a time.

**F# developers:** the guide checks each step with the F# compiler, and [the lab](#the-lab) gives you F# Interactive beside your code, loaded with your project: run a snippet and the result shows inline.

Your API key stays in your operating system's keychain and goes only to the provider you pick; nothing is sent to us. Want to try it without a key? Use a local model through Ollama, and nothing leaves your machine.

> **Preview.** Guide Coding is an early release. It works, but expect rough edges. Please [tell us what breaks](#feedback).

## Install

Search for **Guide Coding** in the Extensions view (publisher `novian`), or install it from the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=novian.guide-coding) (Open VSX: coming soon). Then open a folder you trust, and open **Guide Coding** in the activity bar.

## Choose a provider

Guide Coding runs on your own model account. On first run, choose **Choose provider** (or run **Guide: Choose model provider**), pick one, and paste its API key. The key is checked for free (it only asks for the provider's model list), then stored in your operating system's keychain.

| `guide.provider` | Your code is sent to | You need |
|---|---|---|
| `deepseek` | api.deepseek.com | a DeepSeek API key |
| `anthropic` | api.anthropic.com (Claude models) | an Anthropic Console API key |
| `openai` | api.openai.com | an OpenAI API key; you pick the model at setup |
| `openrouter` | openrouter.ai, and the vendor of the model you pick | an OpenRouter key; you pick the model at setup |
| `opencodeGo` | opencode.ai, and the vendor of the model you pick | the API key of your OpenCode Go plan; you pick the model at setup |
| `opencodeZen` | opencode.ai, and the vendor of the model you pick | an OpenCode API key with Zen credits; you pick the model at setup |
| `ollama` | nowhere: the model runs on your machine (localhost:11434) | no key; you pick one of your installed models |
| `custom` | the endpoint in `guide.baseUrl` | optional: a local server such as LM Studio takes no key |
| `claudeCodeCli` | Anthropic, through your own Claude Code | Claude Code installed and signed in: your Claude plan or a key ([below](#claude-code-your-installation)) |

- **Anthropic with Claude Max or Team.** Have Claude Max or Team? Your plan includes monthly API credits (Max 5x $100, Max 20x $200, Team up to $500 pooled). Claim them in claude.ai under Settings → Billing by linking a Claude Console organization, create an API key in that organization, and choose Anthropic. (Pro, Free and Enterprise plans don't include these credits.) [Details](https://support.claude.com/en/articles/17154008-api-credits-for-max-and-team-plans).
- **OpenCode Go and Zen.** Get the key in the [OpenCode console](https://opencode.ai/console). Setup lists the models OpenCode serves on the Chat Completions API, such as GLM, Kimi, DeepSeek, MiniMax and MiMo. Claude, GPT, Grok and Gemini models aren't listed, and neither are OpenCode's free models, which work only in OpenCode itself. For Claude or GPT, choose Anthropic or OpenAI.
- **Ollama and context length.** Ollama's default context is 4k tokens on machines with less than 24 GiB of VRAM, and it silently cuts long prompts from the front. Guide Coding needs at least 32k. Raise it with the Ollama app's context slider, or set `OLLAMA_CONTEXT_LENGTH` (64k, `65536`, is a good choice for coding tools). Pick a model that can call tools, for example `ollama pull qwen3-coder`.
- **Cost.** For a model whose price is known (Anthropic's, DeepSeek's) the cost is shown in dollars, and the task pauses at `guide.maxTaskCostUsd` (default 5). For any other model, each turn's tokens are written to the log instead.

### Claude Code (your installation)

Have Claude Code installed? Pick **Claude Code (your installation)**, and Guide Coding runs your own `claude`, unmodified, with whatever it is signed in to: your Claude plan or an API key.

- **What it needs.** Claude Code 2.1.265 or later, installed with the [native installer](https://code.claude.com/docs/en/setup). On Windows that is the native `claude.exe`, not npm's `claude.cmd`. Sign in in a terminal: run `claude`, then `/login`. If it lives somewhere unusual, set `guide.claudeCode.path`.
- **Guide Coding stores no credentials.** It has no login of its own and never reads Claude Code's sign-in; Claude Code signs in as it always does. Anthropic bills the usage to the account Claude Code uses.
- **A plan shows tokens.** On a Claude plan the panel shows tokens, and a step's tooltip shows the API-equivalent cost, which is an estimate, not a charge. The budget doesn't pause the task.
- **An API key in your environment.** If `ANTHROPIC_API_KEY` is set, Guide Coding leaves it out by default so that your plan is used (`guide.claudeCode.anthropicApiKey` is `ignore`). Set it to `use` to bill the key instead: costs then show in dollars, and the budget applies.
- **Start from a Claude Code conversation.** In the New task panel, **Start from** lists this folder's Claude Code conversations, its other git worktrees' included (marked), newest first. The task continues from a copy of the one you pick, so the guide knows what you already worked out; the conversation itself is never changed. Turn it off with `guide.claudeCode.extras`.
- **Ask the advisor.** With `guide.claudeCode.extras` and `guide.advisor.enabled` on, the model can ask the advisor whenever it needs something your project doesn't have: a separate Claude Code session with your own MCP servers and claude.ai connectors, to look up an issue in your tracker, say. It has no file tools and runs in an empty temporary folder outside your project, so it can't see your code. It can read the web (WebFetch, WebSearch), to look up a package's API, say. You approve each tool call it makes (**Allow once**, **Always allow**, or Cancel to decline); **Always allow** adds the tool to `guide.advisor.allowedTools`, so allow only tools that read. A tool your own Claude Code settings allow goes through without asking.
- **Your Claude Code settings apply.** Your permissions, deny rules and hooks work as they do in Claude Code, and Guide Coding's read-only guard comes on top. Your plugins run too; if they pull the guidance off course, set `guide.claudeCode.plugins` to `false`.

### A custom endpoint

Any server that speaks the OpenAI Chat Completions API or Anthropic's Messages API works. Add three settings to your user settings (**Preferences: Open User Settings (JSON)**), then run **Guide: Choose model provider** and pick **Custom endpoint**:

- `guide.baseUrl`: the API's base address. For the `openai` shape it ends just before `/chat/completions`, usually with `/v1`; for the `anthropic` shape it ends just before `/v1/messages`. It must be HTTPS, or plain HTTP only to `localhost` or `127.0.0.1`: nothing is ever sent over plain HTTP to another machine.
- `guide.apiShape`: `openai` or `anthropic`.
- `guide.model`: the model's id exactly as the endpoint names it. Pick a model that can call tools: the guide works through tool calls.

A local model in LM Studio, with no key, so nothing leaves your machine (start LM Studio's server, and copy the model's API identifier from its Developer tab):

```json
"guide.baseUrl": "http://localhost:1234/v1",
"guide.apiShape": "openai",
"guide.model": "qwen/qwen3-coder-30b"
```

Leave the key box empty when it asks.

A hosted OpenAI-compatible service, Groq for example:

```json
"guide.baseUrl": "https://api.groq.com/openai/v1",
"guide.apiShape": "openai",
"guide.model": "<a model id from Groq's model list>"
```

Paste the service's key when asked; it is stored in your keychain and sent only to that host. The cost of a custom endpoint is not shown in dollars: each turn's tokens are written to the log instead.

### Your key, safely

- **Where it lives.** Keys are stored in your operating system's keychain (VS Code's secret storage), one per provider, and each is sent only to its own provider. Guide Coding has no server of its own and no telemetry.
- **Give it a key of its own, with a cap.** Create a key just for Guide Coding and limit what it can spend: DeepSeek is prepaid, so your balance is the cap; OpenRouter keys take a credit limit; Anthropic Console workspaces and OpenAI projects take spend limits. Revoke the key at your provider whenever you like.
- **Change or remove it.** **Guide: Set API key** replaces a key, and **Guide: Clear API key** deletes it from the keychain.

## Your first task

1. Open a folder, then choose **Start a task** in the Guide Coding view and say what you want to build.
2. The model reads your code (read-only) and proposes a plan. For a bigger goal, the plan is split into **milestones**, each a slice that runs and shows something. The next milestone is planned only once you reach it, from the code as it is by then. With several milestones, a **task overview** comes first: what using the finished result looks like, a grid of which milestone builds or changes each part, and what works when each milestone ends. Ask about it or change it, then **✓ Start milestone 1**. Every brief, from the epic's down to each milestone's, states its **behaviour** as Gherkin Features and Rules (no Scenarios): the epic names the major capabilities, the task overview gives their key rules, and each milestone the rules it makes true. A wide diagram seldom fits the panel: **⤢ Open full size**, under it, opens it in your browser. To hear part of a brief, select it, right-click, and choose **Read Selection Aloud**.
3. The current step appears in the editor. Write the change and choose **Check my work** for a review. On routine edits, **Apply & check** can do both for this step.
4. Stuck? Go one level further at a time:
   - **Hint**: the shape of the code
   - **Ask**: ask the model about the step, in the step's own balloon
   - **Show code**, **Preview** (a diff of the file with the step applied) and **Apply** (one undoable edit)
5. At the end of a milestone, a checkpoint asks you to try what you built before moving on.

You own the plan: edit, skip, reorder, add and delete steps, and the model adapts. Two more tools for when a step does not fit:

- **Split step** replaces the current step with smaller ones.
- **Finish later** keeps your stub for now; a later step finishes it.

### Epics, for bigger goals

When a goal holds several separate features, or would take more than one session, tick **Epic: split it into tasks** when you start. After the discussion, the model writes an **epic brief**, with a C4 container diagram of how the parts fit together (who uses the app, its containers, stores and external systems) and the tasks that build them. Once you approve it, the tasks run one at a time, each an ordinary task in a fresh session. At the end of each task, the model writes a **handoff** for the tasks after it, and **Start task N** opens the next one. You own the task list just as you own the steps: edit, move, skip or add tasks in the Plan view.

To look back, click a finished task in the Plan view: its discussion, briefs, steps and handoff open as a read-only page, and **Show the epic brief and discussion** does the same for the epic.

### Learn or Control

- **Learn** (the default) follows a concrete example from the first use of a feature through to its result. The code stays hidden until you ask for it.
- **Control** is terse and shows the code at once, for when you know the ground and want the model out of your way.

Switch any time from the Guide Coding view's title bar, or with the `guide.mode` setting.

### How Learn plans a change

Suppose someone signs up with a blank email and a short password. Should they see both errors at once? If so, the guide can start with a test that expects both messages. That decision shapes what the form handler does with the result. Each validation rule then has a clear purpose. At the checkpoint you can try the same signup and see what happens.

The guide plans the minimum declarations needed to compile that first use, then builds out the working path and its failure cases. Small tasks can take just one or two edits.

For work that follows an earlier decision, such as registering a file, the model can suggest **Routine edit**. Choose **Preview** to inspect the diff, **Apply & check** to apply just this step and send it for review, or write it yourself. A passing check advances to the next step. The suggestion alone never edits a file.

### F# projects

Install [FsiMcp](https://github.com/OnurGumus/FsiMcp) once (it needs the [.NET 10 SDK](https://dotnet.microsoft.com/download)):

```sh
dotnet tool install -g FsiMcp
```

F# mode needs FsiMcp 0.4.2, for the compile checks as well as the lab. If you have an older one, run `dotnet tool update -g FsiMcp`.

In a folder with an `.fsproj`, the guide then checks your F# with the compiler:

- **Check my work asks the compiler too.** The model sees the errors your change added since the step started, at `file:line`, and judges with them. Errors that were already there are only counted.
- **A step's code is type-checked before you see it.** If it would add errors, the model fixes it first. The balloon then says **✓ type-checks**, or **⚠ won't build until a later step** when a later step adds what is missing.

- **A step it couldn't check says why.** Its balloon shows **○ not compiler-checked:** and the reason: a project it depends on doesn't build yet, the check took longer than 10 s, the F# lab was busy, or fsi-mcp gave an error. Compile checks work while an F# project you depend on doesn't build yet: referenced F# projects are checked from source.

The compiler runs on your machine, and its build output goes to VS Code's storage, never into your project. To turn it all off, set `guide.fsharp.lab` to `off`.

#### The lab

The lab is a scratch F# file where you try code against your project while you work on a step.

![The F# lab: ▶ Run a snippet and its result shows inline, ▶ Measure times it per call, and ▶ Run to here runs the experiments from the top and stops at the first failure](https://raw.githubusercontent.com/OnurGumus/guide-coding/main/images/fsharp-lab.gif)

- **It loads itself when it's first needed**: at a task's first F# step (in the background), when the guide type-checks, or when you press ▶ Run. It also loads when the project appears mid-task in an empty folder. You don't have to run something first.
- **Open it** with **Open lab**, in the Plan view's title menu or in the Task panel, while a task is on. It opens `lab.fsx` beside your code. There is one lab per task, and an epic's tasks share one. It lives in VS Code's storage, not in your repo. A new lab explains itself with three comment lines and a `[1..10] |> List.sum` example. If FsiMcp is missing or too old, Open lab shows the install or update command instead of an empty lab.
- **Setup and Experiments.** The **Setup** section is replayed after every reload. **Experiments** run only when you ask. An `open` line in Experiments applies to the snippets below it: running a snippet sends the `open` lines above it first, also after a reload.
- **▶ Run** above a snippet runs it. So does **Ctrl+Alt+Enter**, on the snippet at the cursor, or on the selection. The result shows inline after the snippet, and hovering shows the full output. A slow or allocation-heavy run adds `[time · bytes · GCs · Debug · Workstation GC]`.
- **▶ Run to here** on an experiment runs every experiment from the first one down to it, in order, each with its own result, and stops at the first one that fails.
- **▶ Measure** on an experiment gives time and allocations per call, like `[1.2 µs/call · 480 B/call · …]`. Use it to compare two versions of small code. It takes a few seconds.
- **↻ Reload** rebuilds your project and replays Setup. The lab tells you when your code changed since it was loaded, when Setup broke, when Setup is slow, and when the session restarted.
- **The guide sees your runs** and can suggest a snippet. **➕ Add to lab** in the step's balloon adds it to Experiments, and you run it.
- **The guide can run code in your lab session** with `fsi_eval`, but it asks you first: **Run** for this one, or **Allow for this task** so it doesn't ask again. If you decline, it doesn't ask again that turn. Type-checking needs no question.

## Review a branch

PRs have got too big to review well. **Review** reads what a branch adds over a base, proposes an order to read it in, and walks you through it. It helps you understand the change; you do the judging. It's read-only: it never writes to your files or your repository.

1. Check out the branch (for a GitHub PR, `gh pr checkout 123`), then choose **Start a review** in the **Review** view, under Plan. Or skip the checkout: pick **A pull request…** and type its number (`#973`). The review then covers exactly that PR, merged or open, whatever you have checked out. This needs the [GitHub CLI](https://cli.github.com) (`gh`), and the PR's commits in your repository (`git fetch` first if they aren't).
2. Pick the base: the default branch is offered first, or enter any branch, tag or commit. The review covers what the branch adds over it, like a PR. Uncommitted changes aren't included.
3. **Start from the intent.** Optionally add the PR description or ticket, from the clipboard or typed. The review opens with what the change sets out to do, and where the code does more, or less, than the description says.
4. The model groups the changes into **milestones** of **steps** in reading order: types and contracts first, then the code, the callers and the tests, with mechanical changes such as renames on their own. Every change is in exactly one step, so nothing is skipped by accident.
5. **Each step opens where its code is:** as a file when it only adds code (the new lines marked in green), as a diff when it changes or removes lines. **Open as diff / Open as file** switches.
6. **The balloon** says what the part does and why, and up to six specific things worth a closer look, each at `file:line`, grouped as **Likely to break**, **Worth asking** or **Minor**. A check the base already had is marked *already there*, and one in code no environment runs yet (a flag that's off everywhere) *dormant*. Where a choice may be deliberate, a check is a question for the author, not a verdict, and **✎ Draft as a question** turns it into a `question:` comment for you to edit. Ask the model about the step, or save a note as a comment on it.
7. **Mark reviewed** moves on to the next step, and the view counts what you've covered (`12/31 steps · 640/2,300 lines reviewed`).
8. **Comment on any line** with the comment "+" in the gutter, on either side of a diff. Start a comment with `question:`, `issue:` or `nit:` to label it. **Export review** opens your comments as Markdown, ready to paste into the PR. Nothing is posted anywhere.
9. **Collect what's worth checking** reads every step not read yet and gathers the model's checks and your comments on one **Worth checking** page, milestone by milestone, filling in as it goes. **Copy what's worth checking** copies it as Markdown.
10. **Summarize the review** reads every step not read yet too, then puts a summary at the top of the Worth checking page and of **Export review**: 1–3 things worth raising with the author, every finding once (one finding for one cause, even across steps), and one note for the dormant ones. Both read up to 3 steps at once, each extra one in a session of its own; `guide.review.parallelReads` sets how many (1 reads one at a time). Both also give every serious finding **a second look**: a separate session, which never saw the finding being made, tries to disprove it (what would make this harmless? then it looks for exactly that). A finding it rules out drops to minor with the reason, one that survives says it held up, and the summary leaves out what was ruled out. A finding marked likely to break always names two places: where the bad input comes in and where the harm happens.
11. **🎓 Quiz me** (in a step's balloon or the Review view's title bar) checks that you followed the change. The model picks 3 to 5 lines worth asking about, across the whole review: what a line does, why it's written that way, or what trade-off it makes. Each question opens its step with the line selected. Type your answer in the balloon and choose **Answer**. The model says what holds before what's missing (✓ holds, ◐ partly, ○ not yet), and you can answer again, push back or ask for the answer. It's a conversation, not a test, and there's no score. **Next question** moves on whenever you like, and **End quiz** stops. At the end, the balloon lists the questions with their marks, each a link back to it. Nothing is asked unless you ask for it.

Reviews are kept per branch, so you can stop and come back. When the branch gets new commits, **Review the new commits** reviews just those. Generated files (lockfiles, `dist/`, minified files), binary files and protected files such as `.env` are listed for you, but never sent to the model. Git is only ever run to read: Guide Coding never fetches, checks out or commits.

## Take a tour

New to a codebase, or to one part of it? Ask how something works, and **a tour** shows you where the answer is, in the order to read it. Like a review, it's read-only: you never type, apply or check anything, the model never changes your files, and git is only read. The one exception: a tour of uncommitted changes saves a snapshot of them as git objects, and your files, the index and your branches are left as they are.

1. Choose **Start a tour** in the **Tours** view, under Review, and type your question, for example "How does a step get applied?" or "Where is the budget checked?". If you have code selected, you can start from it. It's a hint: the tour may start elsewhere. **Tour from here** starts from what you're reading, with "How does this part work?" filled in as the question: right-click a selection in the editor, or click it in a task step's balloon, or in a review step's balloon or right-click menu while the reviewed commit is checked out.
2. **The answer comes first.** The model searches the code, answers your question in a few sentences, and gives a reading order: **milestones** made of **steps**, each a few ranges of lines. **The answer**, at the top of the tour, opens **About this tour**.
3. **Each step opens where its code is,** with its lines marked by a blue bar. The balloon says what the lines do and why they're written that way: the reason a comment gives, in the author's words, and the choices the lines show, such as a library or a pattern. Where the code doesn't say why, the balloon says so. **‹ ›** moves between the step's ranges. Ask the model about the step, or save your text as a note on it. **The big picture** in the balloon opens the milestone's diagram: the calls its steps show, in colour, with the path that fails, the repeats, the writes to storage, and a note on each arrow that needs one. **Diagram full size** opens it in your browser. **Read step** reads the step to you while you look at the code; once you have asked about it, the link is **Read answer** and reads the newest answer. Click it again, or **Stop reading** in the status bar, to stop. It uses your computer's own voice, or, after **Guide: Download the Natural Voice** (about 445 MB, once), a natural-sounding voice that runs on your computer. Either way, the text is never sent anywhere. `guide.readAloud.engine`, `guide.readAloud.naturalVoice`, `guide.readAloud.voice` and `guide.readAloud.speed` choose the voice and how fast it speaks.
4. **Mark read** opens the next unread step. The view counts what you've read (`8/14 read`), and you can open any step in any order.

   **A question when you finish a part.** When Mark read finishes a milestone of two steps or more (or a tour's only one), the step stays open and the model asks you one question that needs the whole milestone to answer. Marking a whole milestone read from the Tours view asks nothing. Type your answer in your own words in the balloon's reply box, then **Answer**. The reply says whether it holds, partly holds or doesn't yet, and what holds and what's missing and, when a step shows what's missing, a **See step** link to it. You can answer up to five times. **Skip** opens the next unread step, and the question stays in the balloon, folded, with **Answer it**. Nothing waits for it: every step still opens in any order. It's never a score: nothing is counted, and **Export tour** leaves the questions and answers out. The Tours view marks a milestone whose question is waiting. Turn it off with `guide.tour.questions`.
5. **Write notes on any line** of the tour's files with the comment "+" in the gutter. Start one with `question:`, `issue:` or `nit:` to label it.
6. **Export tour** opens the whole tour as Markdown in a new untitled document: the question, the answer, each step with its ranges and explanation, and your notes. Steps not explained yet are explained first. Nothing is saved until you save it, so it's ready to hand to the next person.

**A tour is pinned to the commit it was made at,** so its line numbers never move. Uncommitted changes are included: the tour is made from a snapshot of them, and the view says "Includes your uncommitted changes". Your files, the index and your branches are left as they are. When a file changes after the tour was made, its steps open the file as it was, and the balloon offers **Open the current file**. The view says how many of the tour's files have changed since, and **Tour again** (right-click the tour) asks the same question of the code as it is now. The old tour stays and keeps working. If its commit is gone (a snapshot git has since cleaned up), the tour says so, and you can still export it, tour again or delete it.

Tours are kept, newest first: click one to open it again. Each has its own session and cost (`guide.maxTaskCostUsd` applies to each), and **Delete the tour** removes one. Generated, binary and protected files such as `.env` are never part of a tour, and the model can't read protected ones at all.

## Privacy

Guide Coding collects nothing and sends nothing to its author; it has no telemetry. Your goal, the files the model reads, the diff of your changes when you Check, and your messages go only to the model provider you chose, under that provider's terms (with Ollama they stay on your machine; with Claude Code (your installation), to Anthropic through your own Claude Code, under your account's terms). The model can read your workspace but cannot change it: only your Apply and Create file write, and a path guard keeps it out of anything outside the folder and secrets such as `.env*`, `*.pem` and `.ssh`. Your keys live in your keychain, and the task and its conversation in VS Code's workspace storage on your machine. Read the full [PRIVACY.md](PRIVACY.md); the terms of use are in the [EULA.md](EULA.md).

## Requirements

- VS Code 1.101.2 or later (desktop).
- A folder you trust, opened in VS Code. Untrusted and virtual workspaces are not supported, because the model reads your files.
- Optional, for F# projects: the .NET 10 SDK and FsiMcp 0.4.2 or later.
- An API key for one of the providers above, a local model through Ollama, or Claude Code signed in on this machine.

## Feedback

Found a bug, or have an idea? Open an issue at [github.com/OnurGumus/guide-coding/issues](https://github.com/OnurGumus/guide-coding/issues). For a bug, please say your VS Code version, provider and model, and what you did. The **Guide: Show log** output helps, but remove any code and keys from it first.
