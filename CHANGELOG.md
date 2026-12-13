# Changelog

## 1.0.42

- **Learn starts with how you’ll use the code.** The guide brings a caller or a failing test into the plan early, then builds out the helpers and failure cases. Follow one example from the design brief to the checkpoint to see how each decision affects the result. Small tasks can take just one or two edits.
- **A shortcut for routine edits.** When an edit follows a decision you’ve already made, such as registering a new file, the guide can offer **Preview** and **Apply & check** up front. Apply & check handles just that step. You can still write it yourself.

## 1.0.41

- **A new file's hint starts where the file does.** For a step that creates a file, the hint now shows the top of the new file above its shape: the module or namespace it declares (a C# `namespace`, a `package`) and the namespaces and modules it opens, in the order they appear in the code.

## 1.0.40

- **The × to close a part of the step's balloon no longer goes missing.** After **Hint**, **Show code** or a new answer, the new part sometimes came without its ×. It now always has one.

## 1.0.39

- **A new F# or C# file goes in the project file first.** When a new file has to be listed in an .fsproj (or a .csproj that lists its files), the plan now adds that entry in the step just before the one where you write the file, so the editor knows the file and IntelliSense works from its first line. A .csproj that picks up its .cs files on its own gets no such step.
- **Hint shows what a new file opens.** For a step that creates a file, the hint now lists the namespaces and modules the file opens above its shape, as it already did for a change to an existing file.

## 1.0.38

- **The task overview shows its main flows.** Under **Design**, after the grid, the overview now draws the finished task's one to three main paths as sequence diagrams, the most used first. Each arrow names the milestone that builds it, so you can see which milestone delivers which part of the path. Each diagram has its own **⤢ Open full size**. Overviews written before this version have none.

## 1.0.37

- **Briefs now read Problem, Solution, Design, Pseudo code.** A task's overview and each milestone's design brief start with the problem it solves, in plain words, then the solution. **Design** groups the interfaces, the diagram and the trade-offs. **Pseudo code** sketches the core logic in your project's language, with `...` where a step decides the details, so you see how it works before you write it. In the overview, the sketch shows the whole flow, with a comment naming the milestone behind each part. The epic brief, and briefs written before this version, look as they did.

## 1.0.36

- **Balloons draw.** When something is easier to see than to read, such as a flow through a few functions, the shape of some data, or a before and after, the model now draws a small picture in plain text under its explanation. It does this in answers to your questions in every balloon, under each tour and review step, and under a guided step that connects parts. The words still explain; the picture shows what they say. Read aloud says "a sketch" instead of reading the drawing out.

## 1.0.35

- **🎓 A quiz on the change you're reviewing.** Choose **Quiz me** in a review step's balloon or the Review view's title bar, and the model asks you 3 to 5 questions across the whole review, each about one line: what it does, why it's written that way, or what trade-off it makes. Each question opens its step with the line selected. Answer in the balloon, and the model says what holds before what's missing (✓ holds, ◐ partly, ○ not yet). Answer again, push back or ask for the answer: it's a conversation, not a test, and there's no score. **Next question** moves on whenever you like, **End quiz** stops, and the finished quiz lists the questions with links back to each. Nothing is asked unless you ask for it.
- **Read aloud reads the newest answer.** Once you've asked about a step, its link becomes **Read answer** and reads the model's newest answer, so a long conversation doesn't mean listening to the step again. Before any question it's **Read step**, as before. Clicking Read aloud on another text now switches to it.
- **Read part of a brief aloud.** Select text in the Task panel, right-click, and choose **Read Selection Aloud**.
- **⤢ Open full size** under a brief's diagram opens it in your browser, where a wide one fits.

## 1.0.34

- **Each step shows where it fits.** Under the why, a **🧩 Where it fits** line shows the chain this step's code belongs to, with ★ on the piece you type and the step that supplies each other link, e.g. `handleSubmit` (step 7) → ★ `validate` → `Errors.render` (step 5). A function you write before its caller now says who will call it and in which step. A type or test step says what uses it.
- **A milestone brief's diagram looks like a tour's.** It's drawn in colour, one per participant, on a card that reads the same in a light or dark theme. It can show the path that fails (alt/else, opt), a repeat (loop), calls that write to storage, and a note on a call that needs one. A brief written before this version keeps its old diagram.

## 1.0.33

- **Confirmations against misclicks.** These now ask before they act, and Cancel changes nothing:
  - **Apply & check remaining steps**
  - **Delete** on a step, a milestone or an epic task in the plan
  - **Delete** on a tour note or a review comment

## 1.0.32

- **Read aloud in every balloon.** A guided step's balloon has **🔊 Read aloud** next to Pros & cons and Tour from here, and a review step's balloon has **Read aloud** once the step is explained. Like a tour's, it reads the step with your chosen voice, including the natural one. Click it again, or **Stop reading** in the status bar, to stop. Moving to another step stops it too.

## 1.0.31

- **A natural voice for Read aloud.** Run **Guide: Download the Natural Voice** once (about 445 MB) and Read aloud reads tour steps in a natural-sounding voice instead of your computer's own.
  - Nothing downloads unless you run the command, and it asks first. You can cancel while it downloads.
  - Every file is checked against a fixed fingerprint before it is used. A file that doesn't match is refused, and nothing is kept.
  - It runs on your computer: the text it reads is never sent anywhere.
  - `guide.readAloud.naturalVoice` picks one of nine English voices, American or British. `guide.readAloud.engine` switches back to your computer's voice. **Guide: Remove the Natural Voice** frees the space.
  - If the natural voice fails, your computer's voice reads instead.
  - It is open-source software under its own licences, listed in `THIRD_PARTY_NOTICES.md`.
  - It has been run on macOS only so far.
- **Fix:** the `guide.readAloud.voice` setting's description said an empty value uses the voice chosen in System Settings. On macOS it doesn't: name the voice, for example `Daniel`.

## 1.0.30

- **Read a tour's step aloud.** A step's balloon has **Read aloud** once the step is explained: it reads the step's title, what it does and why, in your computer's own voice, so you can listen while you look at the code. Click it again, or **Stop reading** in the status bar, to stop. It also stops when you open another step.
  - Code names are said as words, and a code block is skipped.
  - Nothing is sent anywhere for it: it uses `say` on macOS, the built-in Windows voice, and `spd-say` or `espeak` on Linux. It has been run on macOS only so far.
  - `guide.readAloud.voice` chooses the voice and `guide.readAloud.speed` how fast it speaks (0.5 to 2).

## 1.0.29

- **Tours explain, where they used to state.** Each step now defines the terms it needs, such as a library or a pattern, and gives the mechanism behind every "so" and "because". It gives the reason itself where it used to point at a comment or a later step. Explanations may be longer when the code needs it.
- **Tour diagrams show what really happens.** A milestone's diagram now covers every call its steps show, with the path that fails or times out, the repeats, and the writes to storage. An arrow can carry a note saying what happens there, and the step that shows it. Diagrams are in colour and read the same in a light and a dark theme.
- **Open Diagram Full Size** opens a milestone's diagram in your browser: from **Diagram full size** in a step's balloon, from the milestone's menu in the Tours view, or from the Command Palette.
- **Export tour** lists the diagram's notes under it.
- Tours made before this version keep their diagrams as they were.

## 1.0.28

- **Steadier under the hood.** No change to the extension itself: Guide Coding's own test suite and its model evaluation were brought up to date with the design brief flow and the tour, so changes to the guide are measured before they reach you.

## 1.0.27

- **A question when you finish a part of a tour.** When Mark read finishes a milestone of two steps or more (or a tour's only one), the model asks you one question that needs the whole milestone to answer. Type your answer in your own words in the balloon: the reply says whether it holds and what's missing and, when a step shows what's missing, a **See step** link to it. **Skip** moves on to the next unread step, and nothing waits for the question. It's never a score, and **Export tour** leaves it out. Turn it off with `guide.tour.questions`.
- **Tour from here** starts a tour at the lines you're reading, with "How does this part work?" filled in as the question. It's on a selection's right-click menu in the editor, in a task step's balloon, and in a review step's balloon and right-click menu while the reviewed commit is checked out.

## 1.0.26

- **A tour's why is the author's, where the code gives it.** The model reads the comments around a step's lines and quotes the reason they give. It names the choices the lines show, such as a library or a pattern, and what each gives there. Where nothing says why, it says so. The tour's opening answer names the libraries and patterns the flow is built on.
- **Fix:** a tour that included a new file git doesn't track yet stopped with "changed while the tour was being planned". A new file is no longer taken for changed, and its step opens the real file.

## 1.0.25

- **Take a tour of the code:** ask how something works, for example "Where is the budget checked?", in the new **Tours** view, under Review.
  - **The answer comes first:** the model answers your question in a few sentences, then gives an order to read the code in, as steps of a few lines each.
  - **Each step opens where its code is,** and its balloon says what the lines do and why. Ask about a step, mark it read, and write notes on any line.
  - **Export tour** opens the whole tour, with your notes, as Markdown in an untitled document: an onboarding page for the next person.
  - **A tour is pinned to the commit it was made at,** so its line numbers never move. A file changed since opens as it was. **Tour again** asks the same question of the code as it is now, and the old tour stays.
  - **Uncommitted changes are included** through a snapshot, saved as git objects. Your files, the index and your branches are left as they are.
  - **Read-only:** the model never changes your files, and git is only read, apart from that snapshot.
  - **Tours are kept,** newest first, each with its own session and cost.

## 1.0.24

- **Serious findings get a second look.** During **Collect what's worth checking** and **Summarize the review**, a separate session that never saw a finding being made tries to disprove it: what would make this harmless? Then it looks for exactly that. A finding it rules out drops to minor and says why, one that survives says it held up, and the summary leaves out what was ruled out. This costs one extra turn for each step that has a serious finding.
- **A finding marked likely to break names two places.** Where the bad input comes in, and where the harm happens, each as `file:line`. With only one, the model has to ask it as a question instead.
- **A value is followed to where it is used.** Before the model says a bad value gets through, it searches the whole repository for everything that reads it, and says what happens there. When nothing reads it, the finding is unused data, not a bug.
- **Comments and TODOs are quoted.** The model reads the doc comment and any TODO around what it reports, and quotes them.
- **Fix:** the Worth checking page could stay out of date when several updates arrived close together.

## 1.0.23

- **A pull request's review says what it is and where it goes.** Its header reads `#973 Round the results into develop` instead of `#973 → develop`, and in **About this review** it links to the PR on GitHub.
- **The merge commit is counted apart.** A merged PR reviewed up to its merge commit says `4 commits + merge`, not `5 commits`.

## 1.0.22

- **Review a pull request by its number.** In "What to review", choose **A pull request…** and type `#973`. The review covers exactly that PR, whatever you have checked out: no checkout, no worktree.
  - A merged PR is reviewed as what its merge brought in. An open one, as everything it adds over the branch it targets.
  - This needs the [GitHub CLI](https://cli.github.com) (`gh`), which is asked once, read-only. Nothing is fetched: if the PR's commits aren't in your repository yet, the message says what to `git fetch`.
  - "What it's for" offers the PR's own title and description first.
  - A PR merged by rebase has no single merge commit, so only its last commit is reviewed. Use **Since a branch, tag or commit…** for those.

## 1.0.21

- **The epic brief draws a C4 container view.** It shows who uses the app, its containers, its stores and the external systems it calls. Each part shows its kind and what it runs on, a dashed boundary marks the system, and each link is numbered, with its label listed under the drawing so labels never overlap. An epic brief written before this version keeps its old diagram.
- **Sequence diagrams show who is busy.** Calls are numbered, a return that brings back a value that matters is drawn dashed, and a bar on each lifeline runs from a call to its return. This applies to design briefs and to a review's big picture.
- **The Task panel and the task's page show the same diagram**, in the panel with your theme's colours.
- **Briefs state their behaviour as Gherkin.** The epic brief, the task overview and each milestone's brief have a **Behaviour** section with Features and Rules, and no Scenarios. The epic names its 2–6 major capabilities, each with its 1–3 headline rules. The task overview reuses those feature names and gives their key rules. A milestone lists only the rules it makes true, or none for plumbing. A lower brief refines the rules above it and never contradicts them. Discuss or change them like the rest of the brief.

## 1.0.20

- **OpenCode Go and OpenCode Zen are providers.** Choose one, paste your OpenCode API key, and pick a model from OpenCode's list. No settings to edit.

## 1.0.19

- **See the F# lab in action.** This page now shows the lab: running a snippet, measuring it, and ▶ Run to here. The intro also has a line for F# developers. No change to the extension itself.

## 1.0.18

- **An `open` in the lab's Experiments keeps working after a reload.** Only Setup is replayed after a reload, so `open Program` in Experiments used to be gone, and the snippet below it failed with "not defined". Running a snippet now sends the `open` lines above it first.
- **▶ Run to here** on a lab experiment runs every experiment from the first one down to it, each with its own result, and stops at the first one that fails.

## 1.0.17

- **F# mode works without manual steps.** Needs FsiMcp 0.4.2 (`dotnet tool update -g FsiMcp`).
  - **Compile checks work while an F# project you depend on doesn't build yet:** referenced F# projects are checked from source.
  - **The lab loads itself:** at a task's first F# step (in the background), when the guide type-checks, or when you ▶ Run, and when the project appears mid-task in an empty folder.
  - **A step that couldn't be compiler-checked says why** in its balloon: `○ not compiler-checked: …` (a project it depends on doesn't build yet, the check took longer than 10 s, the F# lab was busy, or fsi-mcp gave an error).
  - **A new lab explains itself** with three comment lines and a `[1..10] |> List.sum` example, and Open lab checks FsiMcp first: missing or too old, it shows the install or update command instead of an empty lab.

## 1.0.16

- **An F# lab to try code in:** needs FsiMcp 0.4.0 (`dotnet tool update -g FsiMcp`), and so do the compile checks from 1.0.15 now. In a folder with an `.fsproj`, **Open lab** (Plan view title menu, Task panel) opens `lab.fsx` beside your code, one per task (an epic's tasks share one), in VS Code's storage and not your repo.
  - **Setup and Experiments:** Setup is replayed after every reload. Experiments run on demand.
  - **▶ Run** above a snippet, or **Ctrl+Alt+Enter** on the snippet at the cursor or the selection. The result shows inline, with the full output on hover, and slow or allocation-heavy runs add time, bytes and GCs.
  - **▶ Measure** gives time and allocations per call, for comparing two versions of small code.
  - **↻ Reload** rebuilds your project and replays Setup. The lab says when your code changed, when Setup broke or is slow, and when the session restarted.
  - **The guide works with it:** it sees your runs and can suggest a snippet, which **➕ Add to lab** puts in Experiments. It can run code in your lab session with `fsi_eval` only after you choose **Run** or **Allow for this task** (which stops it asking again). Type-checking needs no question.
  - Set `guide.fsharp.lab` to `off` to turn it off.
- **Fewer Claude Code version notices:** Claude Code updates almost daily, and each update brought back "Claude Code X is newer than the version Guide Coding was tested with". Now it shows once per minor version (2.1.x, then 2.2.x), and Guide Coding is tested with Claude Code 2.1.319.

## 1.0.15

- **F# checked by the compiler:** install FsiMcp once (`dotnet tool install -g FsiMcp`, .NET 10 SDK), and in a folder with an `.fsproj` the guide asks the F# compiler, on your machine:
  - **Check my work** now gives the model the errors your change added since the step started, at `file:line`. Errors that were already there are only counted, and errors a later step will fix are fine.
  - **A step's code is type-checked before you see it.** If it would add errors, the model fixes it first. The balloon says **✓ type-checks**, or **⚠ won't build until a later step**.
  - Build output goes to VS Code's storage, never into your project. Without FsiMcp, outside F#, or with `guide.fsharp.lab` set to `off`, nothing changes.

## 1.0.14

- **A review step at a glance:** you read a dozen of these in a row, so each is now short. What a step does is 1–3 short sentences, and the first alone tells you. Why is one sentence, or none when it's already clear. Fewer technical terms, and nothing the diff already shows.
- **A small sketch when it helps:** a review step may show a picture as code under its explanation: a before and after, a table of cases, a call chain across files, or how a new function is called. Most steps have none, and it never repeats the diff.
- **Steps by number:** a review's explanations say "step 3", as the Review view does, never an internal id such as `s3`.

## 1.0.13

- **Plainer words, code later:** a step's balloon, a review step's balloon, the review's intent and a brief's or overview's why now open with a sentence in everyday words, with no code in it. Names of types and functions come after, and only where you need one to find or type something. Reviews now follow the same writing rules as the guide.
- **No more steps the guide can't give you:** every step is now code you type. The guide no longer plans a step that only runs a formatter, an install or `terraform init`, or makes a commit, which stalled with no code to propose. A command you need is in the step that needs it, or in the checkpoint's **See it work**, and the commit stays in its **Suggested commit**.

## 1.0.12

- **An epic may have up to 20 tasks:** the epic brief now takes 2–20 tasks, up from 2–12, so a bigger app no longer has two of its tasks merged to fit.

## 1.0.11

- **A tool that hangs no longer stalls the guide:** when the model asks the advisor something, a tool the advisor calls could hang, such as a browser's, and the guide waited up to 30 minutes, even after a reload. Now:
  - **The advisor reads the web itself:** it has WebFetch and WebSearch for a package's documentation or source, so it no longer opens a browser for a public page. You approve each call, as you do its other calls.
  - **A silent tool is cut off after a minute:** the advisor then answers another way. A `timeout` you set for a server in your MCP config, or `CLAUDE_CODE_MCP_TOOL_IDLE_TIMEOUT` in your environment, still applies.
  - **Stop ends the advisor:** Stop, ending the task or reloading the window closes it, along with its tools and their browser.

## 1.0.10

- **The task overview shows what you will have:** it now opens with **When it's done**, a few lines on what using the finished result looks like: what to run, what you see, what you do. Each milestone says what works when it ends, not which parts it builds.
- **A grid instead of the arc diagram:** **What it builds** is a table of the task's components against its milestones, ● where a milestone creates a component and ○ where it changes it, so you can see how the parts grow. The task's record page shows the same table.
- **The milestones follow the overview you approved:** each milestone's design brief now sees the overview's interfaces and what every milestone delivers. The overview's types mark the parts a later milestone adds, e.g. `// milestone 5`.
- An overview written before this version keeps its diagram.

## 1.0.9

- **The task's big picture first:** when a task's plan has several milestones, the model writes a **task overview** before milestone 1's design brief: what the whole task builds, the key types its milestones share, a diagram of the finished result, what each milestone adds, and the trade-offs. It opens in the Task panel. Reply to ask about it or change it, then **✓ Start milestone 1**. **Show the task overview** (Plan view title menu) opens it again, and the task's record page shows it above the milestones. A task planned before this version has none and carries on as before.
- **Reviews and tasks side by side, fixed** (model API providers):
  - A review's extra reading sessions no longer stop a search the task is running when they close.
  - The task's conversation is kept after a reload too, not only once the task has taken a turn. 1.0.8's "conversations stay put" did not yet hold right after a reload.
  - The extra sessions' conversations are deleted when they close, and clearing a task deletes only its own conversations.

## 1.0.8

- **Reviews read several steps at once:** **Collect what's worth checking** and **Summarize the review** now read up to 3 steps at the same time, each extra one in a session of its own, so a long review fills in faster. Set how many with `guide.review.parallelReads` (1–5; 1 reads one step at a time). Each extra session costs a little more.
- **Conversations stay put:** with a model API provider, starting a review no longer deletes the conversation of the task you're working on.

## 1.0.7

- **Summarize the review:** **Summarize the review** (a button in the Review view's title bar, or the Command Palette) reads every step not read yet, then closes the review with a summary. It goes at the top of the **Worth checking** page and of **Export review**:
  - **Worth raising:** 1–3 things to comment on, most important first.
  - **Every finding**, once: findings that share a cause, even across steps, become one that names the cause and lists its steps.
  - **Dormant:** one note for the findings in code no environment runs yet.
- **Checks say how much they matter:** a step's balloon groups its checks under **Likely to break**, **Worth asking** and **Minor**. A check the base already had is marked *already there*, and one behind a flag that's off everywhere *dormant*. The Worth checking page shows the same marks.
- **The model reads the code before the change** to tell a new problem from one that was already there.

## 1.0.6

- **Review checks the other end of new calls:** when the change uses something it doesn't define, such as a function, a message or command name, a JSON field or a test helper, the model looks it up, even outside the change, and flags it if it doesn't exist or doesn't do what the code expects. This matters most for tests: a test whose helper doesn't exist can time out with a misleading message, or pass without testing anything.

## 1.0.5

- **Look back at an epic:** click a finished or skipped task in the Plan view, or right-click a task you've worked on and choose **Open the task's record**. A read-only page opens beside the editor, with the task's discussion, its design briefs and their chats, the checkpoints, the steps and how each went, and the handoff.
  - **Show the epic brief and discussion** opens the epic's own page, with its component diagram.
  - **Open this task's record** shows the task you're on, so its discussion stays readable once the steps start.
  - The records last as long as the epic, across reloads, and go when you stop it or start a new task.

## 1.0.4

- **Epics, for goals bigger than one task:** tick **Epic: split it into tasks** when you start. After the discussion, the model writes an **epic brief**: how the parts fit together, drawn as a component diagram, and 2–12 tasks, each one that runs end to end. Reply to it to change it, then **✓ Approve & start task 1**.
  - Each task is an ordinary task, with its own discussion, milestones, briefs and steps, in a **fresh session**. Its discussion starts from the epic brief and what the earlier tasks left.
  - When a task's last milestone works, the model writes a **handoff**: what it built, the interfaces later tasks rely on, and notes. It may adjust the tasks still to come. **▶ Start task N** opens the next one. After the last task, the page shows the epic's cost in all.
  - The Plan view lists the tasks (`Task 1 · Auth`), with the current task's milestones and steps under it. Right-click a task to edit, add, move, skip or delete it, or to put a skipped one back. Skipping the task you're on asks first.
  - **Stop** on an epic in progress asks first, and ends the whole epic.

## 1.0.3

- **What's worth checking, in one place:** **Collect what's worth checking** (a button in the Review view's title bar, or the Command Palette) reads every step not read yet, one after another, and opens the **Worth checking** page: the model's checks and your comments, milestone by milestone and step by step, each with its `file:line`. The page fills in as each read finishes, and a step not yet read says whether it is being read, paused at the budget or failed.
  - Questions you ask meanwhile are answered first. **Stop the review's turn** ends collecting, and a restart doesn't resume it.
  - **Copy what's worth checking** copies the page as Markdown, as far as it has got, ready to paste into the PR. The button is also on the Markdown preview's title bar.
- **Each milestone page ends with what's worth checking** in its steps. When a milestone has no diagram but has checks or comments, a step's balloon links to that list.
- **About, milestone and Worth checking pages stay current:** an open page refreshes as reads finish and comments change.

## 1.0.2

- **Apply & check remaining steps:** right-click the current milestone or step in the Plan view (or use the Command Palette), and Guide Coding works through the milestone for you: it applies each step's code as soon as the model proposes it, checks it, and moves on to the next. The step and its milestone show "applying & checking" while it runs.
  - It stops at the checkpoint, and as soon as something needs you: a check that doesn't pass or finds no changes (the notice names the step), an Apply that fails, an error, a budget pause or a revised design brief.
  - Anything you do yourself also stops it: Apply, Check, asking the model, Done, or editing or skipping a step. **Stop apply & check** ends it at any time. A restart never resumes a run.
- **Text boxes keep their size:** a text box in the Task panel (the goal, a reply, the design brief's reply) that you made taller stays that tall when the panel is hidden and shown again.

## 1.0.1

- **A release, not a pre-release:** 1.0.0 was still packaged as a pre-release, so VS Code and the Marketplace called it one. 1.0.1 is the same Guide Coding as a release. If VS Code keeps you on pre-releases, choose **Switch to Release Version** on the extension's page.

## 1.0.0

**Stop Vibe Coding, enter Guide Coding.** Guide Coding is out of preview.

- **You write the code, the model guides you.** Give it a goal: it discusses it with you, writes a design brief for each milestone, and plans small steps that show up in the editor where the code belongs. You type each step, and **Check my work** reviews it. In Learn mode it never edits your files.
- **Review mode** walks you through a branch, a pull request, the last commit or your uncommitted changes, in an order that makes sense: what the change sets out to do, a sequence diagram per milestone, and each step's diff with what to check, bugs first. Your comments export for the PR.
- **Your model, your bill.** Use your own Claude Code (on your Claude plan), an Anthropic, OpenAI or DeepSeek key, or any OpenAI-compatible endpoint, local ones included. Where the price is known, the panel shows what a task costs, in dollars, or in tokens on a Claude plan.
- **The advisor** (with Claude Code) looks things up in your own tools, such as Jira or your wiki, and you approve each call.
- **Fix:** a review step opened beside About this review or a milestone's page no longer shows its file twice, which made VS Code log "Maximum call stack size exceeded" from the step's comment box.

## 0.7.4

- **The advisor in any turn:** with Claude Code (your installation), the model can now ask the advisor whenever it needs something your project doesn't have, such as a ticket from Jira, while planning a step, writing a brief or checking your work, not only while discussing the goal. You still approve each tool call it makes.

## 0.7.3

- **Review uncommitted changes:** "What to review" now offers **Uncommitted changes only** when you have some. It reviews your staged and unstaged edits and new files on their own, never mixed with commits.
  - The review works from a saved copy of the changes, so it stays put while you keep editing. Your files, staging area, branches and stash are left as they are.
- **The advisor, with Claude Code (your installation):** while you discuss a goal, the model can ask the advisor to look something up with your own MCP servers and claude.ai connectors, such as your issue tracker or wiki. Turn it on with `guide.claudeCode.extras` and `guide.advisor.enabled`.
  - You approve each tool call it wants to make.
  - It has no built-in tools, and it runs in an empty temporary folder outside your project, so it can't see your files.
  - Its cost and tokens count toward the task's totals.

## 0.7.2

- **Show the big picture on every milestone:** the button is now on every milestone in the Review view. A milestone without a diagram still opens its page, which says the model found no new or changed calls in it.
- **Fix:** the milestone page listed its steps from 2 (or another number) when earlier milestones had steps. Each step now says its number in the review, as in "Step 2/24".

## 0.7.1

- **The big picture in a review:** a milestone that adds or changes calls between parts of the code can now have a sequence diagram of those calls, drawn by the model from the change.
  - **Show the big picture** (the button on the milestone in the Review view) opens the milestone's page: its summary, the diagram and its steps. Each of its steps' comment boxes links to it too.
  - **About this review** shows every milestone's diagram.
  - It's the model's reading of the change, so check it against the code.
- **What a review has used:** the Review view's summary shows the review's cost when you pay per token, or its tokens on a Claude plan. Each step's tooltip shows what that step used.
- **Fix:** Sonnet 5.5's cache reads were counted at twice their price ($0.20 per million instead of $0.10).

## 0.7.0

- **A cleaner review:**
  - Code in the step's comment box gets your theme's code colour, and **Why** and **Worth checking** have icons.
  - Concerns are numbered, with short places like `Form.fs:42`, and **Draft a question** links name those numbers.
  - The step's title shows once, in the header.
  - Long text is no longer cut off with "…".
  - The Review view's summary is one line, and **What it sets out to do** is the first item in the list. Click it to open **About this review**, which shows that text in full, with your PR description and the commits.
- **Fix:** a starting point typed as `head~2` (lowercase) now counts from HEAD, like `HEAD~2`.

## 0.6.8

- **Clearer review start:** starting a review now asks "What to review (1 of 2)", then "What it's for (2 of 2, optional)", and each choice says what it means.
  - **Last commit only** is the first choice, showing that commit's message.
  - **Since a branch, tag or commit…** gives examples, such as `HEAD~3` for the last 3 commits.
  - The second question says it's optional and doesn't change which commits are reviewed.

## 0.6.7

- **A review step's diff shows only that step's changes:** when one file's changes are split across several steps, each step's diff shows only its own. The other steps' changes show as ordinary unchanged lines, and the tab title says "step 3 only".
  - The step's comment box says where else the file changes, for example "also changes in step 5", with a link to that step.
  - **⇄ All changes in this file** switches to the full diff, and back.

## 0.6.6

- **A more thorough review:** the model now looks for bugs first in each step. It reads the code around the change and the callers it affects, and tries the empty, failing and boundary cases.
  - Each step can now list up to 6 things worth checking instead of 3, most serious first. Before, anything past the third was lost.
  - A problem between two steps counts too, such as a test that doesn't cover the code it's for.
  - No step holds more than about 400 changed lines unless it's a single hunk, so a big file is read in several steps instead of one.

## 0.6.5

- **Apply & check my work:** right-click the current step in the plan to apply it and have it checked in one click, without opening the balloon. If the step can't be applied, nothing is checked.
- **Plainer writing:** the model now writes the brief and the step balloons the way a colleague would explain them. It says what a change does first, uses short sentences and explains unfamiliar names. The brief's **Why** starts with what you'll have once the milestone is done.
- **How much was cached:** the token count now shows the cached share of the input, e.g. `500k in (470k cached) · 1.3k out`. Cached input costs about a tenth of fresh input.

## 0.6.4

- **One change, several places:** a step that makes the same change in several places of one file (a string renamed at each use) is now one step that covers them all. Before, **Apply** changed only the first place.
  - **Show code** lists every place, **Preview** shows them all, **Apply** makes them all, and **↩ Unapply** takes them all back.
  - If one of the places changed since the step was proposed, Apply says which one, and **Re-locate** finds every place again.

## 0.6.3

- **Saving a key offers to switch:** **Guide: Set API key** now asks "Which provider's API key?". If you save a key for a provider you aren't using, it asks whether to use that provider now. It never switches without your click.
- **Tidier Claude Code (your installation):**
  - A long system prompt's temporary file is cleaned up after a crash.
  - Listing your conversations no longer waits on a slow `git worktree list` (5 s at most).
- **Upgrades keep their usage:** tasks saved before 0.6.0 keep loading, and token counts are kept across restarts.

## 0.6.2

- **Nothing you typed is lost before planning:** on the design brief, if you've typed a reply but not sent it, **✓ Plan the steps** (or **Re-plan**) asks first: **Send it first**, or **Plan without it**. Before, the typed text was silently ignored.
- **Open questions get an answer in the open:** when you choose **Make the plan** with questions left unanswered, the model now picks the simplest answer for each and lists it with the plan's assumptions ("Q: … → assumed: …"), so you can see and correct it before approving the brief. A note under **Make the plan** says how many are open.
- **A sent brief reply no longer stays in the reply box.**

## 0.6.1

- **Start from a Claude Code conversation:** with Claude Code (your installation), the New task panel's **Start from** lists this folder's Claude Code conversations, including those of its other git worktrees (marked), newest first. Each shows its title, or its first prompt. The task continues from a copy of the one you pick, so the guide knows what you already worked out; the conversation itself is never changed. Large conversations are marked. It's on by default; turn it off with `guide.claudeCode.extras`.

## 0.6.0

- **Claude Code (your installation):** a new provider that runs your own Claude Code, unmodified, with whatever it is signed in to: your Claude plan or an API key.
  - **Setup:** pick it with **Guide: Choose model provider**. Guide Coding has no login of its own and stores no credentials; sign in to Claude Code in a terminal with `claude`, then `/login`. It needs Claude Code 2.1.265 or later, from the native installer.
  - **Read-only:** Guide Coding's guard keeps the session read-only on top of your own Claude Code settings, deny rules and hooks, which keep applying. A turn whose tool calls are refused several messages in a row is stopped with a message saying why.
  - **Cost:** on a Claude plan the panel shows tokens, and a step's tooltip shows the API-equivalent cost, an estimate rather than a charge. On an API key or a cloud provider (Amazon Bedrock, Google Cloud Vertex AI, Microsoft Foundry), costs show in dollars and the budget applies. The panel says who is billed.
  - **Settings:** `guide.claudeCode.path` if `claude` lives somewhere unusual; `guide.claudeCode.anthropicApiKey` (`ignore` by default, so a stray `ANTHROPIC_API_KEY` doesn't bill you); `guide.claudeCode.plugins` to turn your Claude Code plugins off for guide sessions.
- **A model switch is safer:** a task that moves to a provider that bills you shows dollars and pauses at its budget again.

## 0.5.3

- **Imports come with the step:** an `open`, `using` or `import` the step's code needs is no longer a step of its own. The step brings it, the balloon lists it above the shape and the code, and Apply adds it with the file's other imports (after a multi-line import, under a `module`, `namespace` or `package` line, below a Python docstring), together with the code, in one edit Undo or ↩ Unapply takes back. Imports the file already has are left out. For F#, C#, TypeScript, JavaScript, Python, Java, Kotlin, Scala and Rust.

## 0.5.2

- **A design brief before the steps:** every task, and every milestone of a big one, starts with a short design brief in the Task panel: why it exists, the interfaces as signature-only snippets, a sequence diagram of the calls it adds, the planned steps with a one-line why each, and the trade-offs (pros, cons, and the alternative it rejected). Ask about it or ask for a change in its reply box; the model answers and revises it. **✓ Plan the steps** plans from the brief you approved.
- **When the code and the brief part ways:** if you ask for another design mid-milestone, or a change of plan, a fix or your own code departs from the brief, the model revises it and holds the steps. **✓ Re-plan the remaining steps** plans every unfinished step again from the code the done steps produced; **Keep the previous brief** carries on. **Compare with previous** shows both.
- **Syntax highlighting in your theme:** the brief's snippets and fenced code in the model's panel text are highlighted with VS Code's grammars, in your colour theme, and re-coloured when you switch themes.
- **One chat per step:** a step's questions and answers are one comment in its balloon, older exchanges folded. **Enter** sends a question (Shift+Enter starts a new line), and the reply box keeps only **Ask**. With VS Code's `comments.maxHeight` off, balloons grow and the editor follows the chat; the first answer offers once to turn it off.
- **↩ Unapply:** after Apply, ↩ Unapply puts the file back as it was (a file Apply created goes) and leaves the step to do. It refuses once you've edited the file since, so your edits are never lost.
- **Done asks first:** ✓ Works, next step and ✓ Done ask "Move on from step N?" before the step is finished.
- **Code in tooltips:** `code` in the Plan view's tooltips shows as code; nothing else in them is Markdown.

## 0.5.1

- **Scaffolding first:** a plan for a new project, or a folder with no project yet, starts with the solution, the project files and the test project, before any code file, so every step has a project to go into and builds.
- **A panel that lost the extension says so:** VS Code restarts the extension when the window switches workspaces, and a Task panel left open from before is no longer connected, so Reply did nothing. Now the panel says so within 10 s and asks you to reopen it from the Plan view. The model no longer suggests opening another folder or a multi-root workspace to reach files outside the workspace (the task is kept per workspace); it asks you to copy them in.

## 0.5.0

- **Review a branch:** the new **Review** view walks you through what a branch adds over a base, in a reading order the model proposes: milestones of steps, every change in exactly one step. Each step opens as a file or a diff, with what it does, why, and what's worth a closer look. It starts from the intent: add the PR description or ticket, and the review opens with what the change sets out to do and where the code differs. Checks on choices that may be deliberate are questions for the author, and one click drafts them as `question:` comments for you to edit. Mark steps reviewed, comment on any line (with `question:`, `issue:` or `nit:` labels), and export your comments as Markdown for the PR. Read-only: git is only run to read, and generated, binary and protected files are never sent to the model.
- **Skeleton first:** a plan now maps the shape of the work before filling it in: the types and signatures, then the failing tests (one test per step), then the implementations, then the wiring, so you see the architecture early. Steps are small, about 15 lines; in Learn mode a step over 30 lines is refused and split.
- **A step can delete lines:** a step can now replace or remove a whole range, and Preview and Apply refuse an edit that would change nothing, instead of showing an empty diff.
- **Nothing left out:** a step whose location hint asks for something its code doesn't add (an import, say) is refused and split, so Apply never skips an edit.
- **Answers first:** a remark in Ask is treated as a question and answered before anything else; a fix is shown as code for you to type.
- **Comments you can skim:** the code the model suggests carries short, plain comments, and a step's shape covers everything its code adds.
- **When nothing is wrong:** after **Something's wrong with this step…**, the model can report that it found nothing to fix, with its reason, and you can describe the problem again or carry on. A turn that fails now says what the model said and offers **Retry**.

## 0.4.4

- **Custom endpoints, by example:** the README shows what each setting means and two worked examples, a local model in LM Studio and a hosted OpenAI-compatible service.

## 0.4.3

- **Your key, safely:** the README says up front where your API key is kept and where it goes, how to give Guide Coding a key of its own with a spending cap, and that you can try it with no key through Ollama.

## 0.4.2

- **A short demo on the listing:** an animation at the top of the page shows a task from goal to plan to a checked step.

## 0.4.1

- **Claude Max and Team credits:** a tip in the README and in the Anthropic key box: these plans include monthly API credits, claimed by linking a Claude Console organization, and a key from that organization works here.
- **Listing link:** the Install section now links to the real Marketplace listing (Open VSX: coming soon).
- **Clearer icon:** the text cursor in the icon is now a plain bar, so it no longer reads as a capital "I" at small sizes.

## 0.4.0

The first Marketplace release, as **Guide Coding** (`novian.guide-coding`). The earlier `guide-preview` package was a local-only preview, so there is nothing to migrate: install this one.

- **Guide Coding:** you write the code, AI guides you step by step. The product has a new name, a new icon and a new listing page.
- **Model providers:** DeepSeek, Anthropic, OpenAI, OpenRouter, a local model through Ollama, or a custom OpenAI- or Anthropic-compatible endpoint (LM Studio, for one, needs no key). **Guide: Choose model provider** sets one up and checks the key for free.
- **Learn and Control modes**, step-by-step guidance with Hint, Ask, Show code, Preview, Apply and Check, milestones with checkpoints, Split step, Finish later, and Change of plan.
- **No telemetry.** Nothing is sent to the author. Your code goes only to the provider you choose; your keys stay in your operating system's keychain.
- **Needs VS Code 1.101.2 or later** and a folder you trust.
