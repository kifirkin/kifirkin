<div align="center">
  <img src="assets/banner.svg" alt="Kifir Kifirkin, agent harness engineer" width="100%">
  <br><br>
  <img src="https://readme-typing-svg.herokuapp.com?font=JetBrains+Mono&weight=600&size=20&duration=2600&pause=900&color=E0541C&center=true&vCenter=true&width=900&lines=I+build+coding+agents+and+the+harness+around+them.;Braid+for+pi+%C2%B7+a0lite-braid+on+a0lite.;Memory+that+survives+%C2%B7+claims+that+get+checked." alt="Typing intro">
  <br>
  <a href="https://kifirkin.github.io"><img src="https://img.shields.io/badge/website-kifirkin.github.io-C2410C?style=for-the-badge&logo=githubpages&logoColor=white" alt="Website"></a>
  <a href="https://github.com/kifirkin/pi-braid"><img src="https://img.shields.io/badge/Braid-pi--braid-191713?style=for-the-badge&logo=github&logoColor=white" alt="Braid"></a>
  <a href="https://github.com/kifirkin/a0lite-braid"><img src="https://img.shields.io/badge/a0lite--braid-a0lite-191713?style=for-the-badge&logo=python&logoColor=white" alt="a0lite-braid"></a>
</div>

---

## The short version

I work on the layer between a model and a long-running task. A prompt gets the model started; the harness decides what survives the next hundred turns.

For me that means memory that outlives compaction, context that gets accounted for, tools with contracts, parallel workers that cannot quietly edit the same file, and checks that keep the word "done" honest.

The work ships as two open-source projects: **[Braid](https://github.com/kifirkin/pi-braid)** for the [pi](https://github.com/earendil-works/pi) coding agent, and **[a0lite-braid](https://github.com/kifirkin/a0lite-braid)** on the [a0lite](https://github.com/agent0ai/a0lite) extension system.

<p align="center">
  <img src="assets/turn-loop.svg" alt="A harness is a loop: memory, tools, workers, checks, and evidence left behind each turn" width="100%">
</p>

<p align="center"><em>Each turn reads what survived. Each claim leaves evidence.</em></p>

---

## How the pieces sit together

<table>
<tr>
<td width="33%" valign="top">

### State with a spine

Three stores for different kinds of memory: episodes, semantic notes and heuristics. Working state lives in a scratchpad and a resume file so a fresh session continues where the last one ended.

</td>
<td width="33%" valign="top">

### Parallel work with edges

Workers get their own branch and git worktree, a declared file set, a lock table and a close gate. A result is checked before it is allowed to land.

</td>
<td width="33%" valign="top">

### Context as a budget

Usage bands drive pruning, archiving and compaction. Oversized tool output goes to disk as a stub, and tools are exposed to the model in layers instead of one flat pile.

</td>
</tr>
</table>

<p align="center">
  <img src="https://skillicons.dev/icons?i=ts,python,nodejs,bash,git,github,linux,neovim,go,rust&theme=dark&perline=10" alt="TypeScript, Python, Node.js, Bash, Git, GitHub, Linux, Neovim, Go, Rust">
</p>

---

## 01 · Braid

**A metacognitive extension suite for pi.** Braid adds the machinery a long coding session needs around pi's core loop: memory, plan tracking, structured reasoning and completion checks.

<a href="https://github.com/kifirkin/pi-braid"><img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"></a>
<a href="https://github.com/kifirkin/pi-braid"><img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white" alt="Node.js"></a>
<a href="https://github.com/kifirkin/pi-braid"><img src="https://img.shields.io/badge/pi-1.9%2B-191713?style=flat-square" alt="pi"></a>

- **Memory worth reopening.** Episodes, semantic entries and heuristics sit in three stores, with cross-session recall and a scratchpad that survives compaction.
- **Reasoning you can inspect.** Thinking, hypotheses, verification and claim checks are explicit steps; a task does not finalize while a check is open.
- **Context that stays priced.** Usage bands fire pruning, archiving and compaction; big tool results are offloaded to disk; prompt sections and tool profiles are assembled rather than dumped.
- **Workers that stay in their lane.** A per-project registry with admission, file locks, conflict checks, isolated worktrees and merge verification.
- **More than one tool.** A skill pack, browser, git and system extensions, provider key rotation and a Telegram channel for talking to a running session.

<p>
<a href="https://github.com/kifirkin/pi-braid"><img src="https://img.shields.io/badge/repository-pi--braid-191713?style=for-the-badge&logo=github&logoColor=white" alt="Braid repository"></a>
<a href="https://kifirkin.github.io/pi-braid/"><img src="https://img.shields.io/badge/presentation-open-C2410C?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Braid presentation"></a>
</p>

---

## 02 · a0lite-braid

**The same agent, rebuilt small.** a0lite-braid is the Braid agent on a0lite: an a0lite plugin for memory, journal, scratchpad, workers, timers, the seat and skills, plus a terminal-first `braid` command-line client.

<a href="https://github.com/kifirkin/a0lite-braid"><img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"></a>
<a href="https://github.com/kifirkin/a0lite-braid"><img src="https://img.shields.io/badge/a0lite-plugin-191713?style=flat-square" alt="a0lite plugin"></a>
<a href="https://github.com/kifirkin/a0lite-braid"><img src="https://img.shields.io/badge/stdlib--only-4E4A42?style=flat-square" alt="standard library only"></a>

- **A small pile of JSON and JSONL.** Memory, journal, scratchpad, workers, worktrees, timers and the seat are plain files under one advisory lock.
- **Always online.** A resident seat keeps one a0lite session alive under a pty and wakes it with due timers or queued messages.
- **No dependency tree.** Python 3.12 or newer, standard library only.
- **One install, every project.** `scripts/install.py` links the plugin into a0lite's global config root; `braid --version` and the rest of the CLI run from any directory.

<p>
<a href="https://github.com/kifirkin/a0lite-braid"><img src="https://img.shields.io/badge/repository-a0lite--braid-191713?style=for-the-badge&logo=github&logoColor=white" alt="a0lite-braid repository"></a>
<a href="https://kifirkin.github.io/a0lite-braid/"><img src="https://img.shields.io/badge/presentation-open-C2410C?style=for-the-badge&logo=googlechrome&logoColor=white" alt="a0lite-braid presentation"></a>
</p>

---

## Three rules I keep relearning

1. **Put it on disk.** A fact that only lives in the context window has a half-life of one compaction.
2. **Separate belief from evidence.** A worker's report is a claim. A file, an exit code or a diff is evidence.
3. **Give parallel work an edge.** One branch, one worktree, a stated file set, a merge check. Everything else is a race.

---

## Receipts

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=kifirkin&show_icons=true&hide_border=true&bg_color=15120F&title_color=E0541C&icon_color=E0541C&text_color=CFC7BA&rank_icon=github&include_all_commits=true" height="165" alt="Kifir's GitHub stats">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=kifirkin&layout=compact&hide_border=true&bg_color=15120F&title_color=E0541C&text_color=CFC7BA&langs_count=6" height="165" alt="Top languages">
  <br>
  <img src="https://streak-stats.demolab.com?user=kifirkin&hide_border=true&background=15120F&border=2A2420&stroke=2A2420&ring=C2410C&fire=E0541C&currStreakNum=F4EFE7&currStreakLabel=CFC7BA&sideLabels=CFC7BA&sideNums=F4EFE7&dates=8C8173" alt="GitHub streak">
</div>

---

<div align="center">
  <br>
  <sub><b>Build the harness. Keep the evidence.</b></sub><br><br>
  <sub><a href="https://kifirkin.github.io">kifirkin.github.io</a> · <a href="https://github.com/kifirkin/pi-braid">Braid</a> · <a href="https://github.com/kifirkin/a0lite-braid">a0lite-braid</a></sub>
</div>
