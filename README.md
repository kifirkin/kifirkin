<div align="center">
  <img src="assets/banner.svg" alt="Kifir Kifirkin, agent harness engineer" width="100%">
  <br><br>
  <img src="https://readme-typing-svg.herokuapp.com?font=JetBrains+Mono&weight=600&size=20&duration=2600&pause=900&color=E0541C&center=true&vCenter=true&width=900&lines=I+build+coding+agents+and+the+harness+around+them.;Braid+for+pi+%C2%B7+a0lite-braid+on+a0lite.;Memory+%C2%B7+context+%C2%B7+workers+%C2%B7+checks." alt="Typing intro">
  <br>
  <a href="https://kifirkin.github.io"><img src="https://img.shields.io/badge/website-kifirkin.github.io-C2410C?style=for-the-badge&logo=githubpages&logoColor=white" alt="Website"></a>
  <a href="https://github.com/kifirkin/pi-braid"><img src="https://img.shields.io/badge/Braid-pi--braid-191713?style=for-the-badge&logo=github&logoColor=white" alt="Braid"></a>
  <a href="https://github.com/kifirkin/a0lite-braid"><img src="https://img.shields.io/badge/a0lite--braid-a0lite-191713?style=for-the-badge&logo=python&logoColor=white" alt="a0lite-braid"></a>
</div>

---

## 👾 WHO AM I

### `// AGENT HARNESS ENGINEER`

I build **coding agents and the systems around them**: memory that survives compaction, context
management, tool systems, parallel workers, and completion checks that stop unfinished work from
being called done.

Most of that work lives in two open-source projects:

- **[Braid](https://github.com/kifirkin/pi-braid)** · a metacognitive extension suite for the
  [pi](https://github.com/earendil-works/pi) coding agent.
- **[a0lite-braid](https://github.com/kifirkin/a0lite-braid)** · the same agent rebuilt on
  [a0lite](https://github.com/agent0ai/a0lite), a minimal terminal agent with zero dependencies.

<div align="center">

### `CONTEXT → MEMORY → TOOLS → WORKERS → CHECKS`

</div>

Long sessions fail in predictable ways: context runs out, earlier decisions disappear, parallel
edits collide, and an unfinished task gets reported as done. I like building the layer that
addresses those failures directly: state on disk, retrieval by meaning, contracts for workers, and
checks that run before anything is called complete.

---

## ⚔️ LOADOUT

### `// WHAT I BUILD WITH`

<div align="center">

<img src="https://skillicons.dev/icons?i=ts,python,nodejs,bash,git,github,linux,neovim,go,rust&theme=dark&perline=10" alt="TypeScript, Python, Node.js, Bash, Git, GitHub, Linux, Neovim, Go, Rust">

</div>

<table>
<tr>
<td width="33%" valign="top" align="center">

### ⚙️ AGENT SYSTEMS

Memory stores · retrieval<br>
Context policy · compaction<br>
Tool design · offloading<br>
System prompt assembly

</td>
<td width="33%" valign="top" align="center">

### 🧵 PARALLEL WORK

Workers in own worktrees<br>
File locks · conflict checks<br>
Merge verification<br>
Result contracts

</td>
<td width="33%" valign="top" align="center">

### 🛠 SYSTEMS

TypeScript · Node.js<br>
Python · standard library<br>
Bash · Linux · Git<br>
CLI · file-backed state

</td>
</tr>
</table>

---

## 🚀 SELECTED PROJECTS

### 🥨 [Braid](https://github.com/kifirkin/pi-braid) · metacognitive extension suite for pi

<a href="https://github.com/kifirkin/pi-braid"><img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"></a>
<a href="https://github.com/kifirkin/pi-braid"><img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white" alt="Node.js"></a>
<a href="https://github.com/kifirkin/pi-braid"><img src="https://img.shields.io/badge/pi-1.9%2B-191713?style=flat-square" alt="pi"></a>

Memory, plan tracking, structured cognitive signals and completion checks on top of the pi core
loop, so long sessions keep their context and stop claiming unfinished work.

- **Three-store memory**: episodes, semantic entries and heuristics, plus a scratchpad that
  survives compaction and a resume file that hands the open plan to a fresh session.
- **Work discipline**: explicit reasoning, root-cause hypotheses, verification and task closure
  that requires evidence.
- **Context lifecycle**: usage bands fire pruning, archiving and compaction; oversized tool
  results are offloaded to disk and stubbed.
- **Worker orchestration**: a per-project registry with admission, file locks, conflict
  detection, isolated git worktrees and merge verification.
- **One harness, several surfaces**: extension packages for core, skills, tools, provider
  rotation and a Telegram channel.

<p>
<a href="https://github.com/kifirkin/pi-braid"><img src="https://img.shields.io/badge/repository-pi--braid-191713?style=for-the-badge&logo=github&logoColor=white" alt="Braid repository"></a>
<a href="https://kifirkin.github.io/pi-braid/"><img src="https://img.shields.io/badge/presentation-open-C2410C?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Braid presentation"></a>
</p>

---

### 🌿 [a0lite-braid](https://github.com/kifirkin/a0lite-braid) · the braid agent on a0lite

<a href="https://github.com/kifirkin/a0lite-braid"><img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"></a>
<a href="https://github.com/kifirkin/a0lite-braid"><img src="https://img.shields.io/badge/a0lite-plugin-191713?style=flat-square" alt="a0lite plugin"></a>
<a href="https://github.com/kifirkin/a0lite-braid"><img src="https://img.shields.io/badge/stdlib-only-4E4A42?style=flat-square" alt="stdlib only"></a>

The braid agent rebuilt on a0lite's extension system: an a0lite plugin for memory, journal,
scratchpad, workers, timers, the seat and skills, plus a terminal-first `braid` CLI.

- **Memory, journal and scratchpad** as human-readable JSON and JSONL under one advisory lock.
- **Durable timers and a resident seat**: one a0lite session stays alive under a pty and wakes
  when a timer comes due.
- **Workers and worktrees** started from the CLI, with state that survives the session.
- **Zero third-party dependencies**: Python 3.12+ standard library only.

<p>
<a href="https://github.com/kifirkin/a0lite-braid"><img src="https://img.shields.io/badge/repository-a0lite--braid-191713?style=for-the-badge&logo=github&logoColor=white" alt="a0lite-braid repository"></a>
<a href="https://kifirkin.github.io/a0lite-braid/"><img src="https://img.shields.io/badge/presentation-open-C2410C?style=for-the-badge&logo=googlechrome&logoColor=white" alt="a0lite-braid presentation"></a>
</p>

---

### 🌐 [kifirkin.github.io](https://github.com/kifirkin/kifirkin.github.io) · homepage and presentations

<a href="https://kifirkin.github.io"><img src="https://img.shields.io/badge/HTML-static%20site-C2410C?style=flat-square&logo=html5&logoColor=white" alt="Static HTML site"></a>
<a href="https://kifirkin.github.io"><img src="https://img.shields.io/badge/GitHub%20Pages-live-191713?style=flat-square&logo=githubpages&logoColor=white" alt="GitHub Pages"></a>

A small, typographic personal site with long-form presentations for both projects above. No
framework, no build step, one page per idea.

<p>
<a href="https://kifirkin.github.io"><img src="https://img.shields.io/badge/site-kifirkin.github.io-C2410C?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Personal site"></a>
<a href="https://github.com/kifirkin/kifirkin.github.io"><img src="https://img.shields.io/badge/repository-kifirkin.github.io-191713?style=for-the-badge&logo=github&logoColor=white" alt="Site repository"></a>
</p>

---

## 📊 GITHUB

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=kifirkin&show_icons=true&hide_border=true&bg_color=15120F&title_color=E0541C&icon_color=E0541C&text_color=CFC7BA&rank_icon=github&include_all_commits=true" height="165" alt="Kifir's GitHub stats">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=kifirkin&layout=compact&hide_border=true&bg_color=15120F&title_color=E0541C&text_color=CFC7BA&langs_count=6" height="165" alt="Top languages">
</div>

<div align="center">
  <img src="https://streak-stats.demolab.com?user=kifirkin&hide_border=true&background=15120F&border=2A2420&stroke=2A2420&ring=C2410C&fire=E0541C&currStreakNum=F4EFE7&currStreakLabel=CFC7BA&sideLabels=CFC7BA&sideNums=F4EFE7&dates=8C8173" alt="GitHub streak">
</div>

---

## 🎴 HOW I BUILD

<table>
<tr>
<td width="50%" valign="top">

### `01 // MEMORY IS INFRASTRUCTURE`

A long session outlives its context window. What matters has to live on disk, be retrieved when it
matters, and hand the open plan to whoever comes next.

</td>
<td width="50%" valign="top">

### `02 // THE LOOP BEATS THE PROMPT`

An agent is the loop around the model: context policy, tools, verification, and feedback from
failure. That loop is where the real work is.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### `03 // PARALLEL WORK NEEDS CONTRACTS`

Give a worker its own branch, worktree, file locks and result contract. Then merging is a
decision backed by evidence, not a gamble.

</td>
<td width="50%" valign="top">

### `04 // DONE MEANS VERIFIED`

A task does not close because it was claimed. It closes when the evidence is in hand and every
open check has an answer.

</td>
</tr>
</table>

---

<div align="center">
<br>
<code>BUILD THE LOOP &nbsp;·&nbsp; KEEP THE CONTEXT &nbsp;·&nbsp; VERIFY THE RESULT</code>
<br><br>
<sub><a href="https://kifirkin.github.io">kifirkin.github.io</a> · <a href="https://github.com/kifirkin/pi-braid">pi-braid</a> · <a href="https://github.com/kifirkin/a0lite-braid">a0lite-braid</a></sub>
</div>
