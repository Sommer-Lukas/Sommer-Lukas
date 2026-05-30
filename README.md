<h1 align="center">Lukas Sommer</h1>

<p align="center">
  Dual Student @ Nokia &nbsp;·&nbsp; Computer Science @ TH Nuremberg &nbsp;·&nbsp; Formula Student
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/sommer-lukas/">LinkedIn</a>
</p>

---

## About

I'm a dual student studying computer science while working at Nokia. Outside lectures and work I help other students get through the rougher parts of the curriculum as a tutor, race cars with a Formula Student team, and build things that interest me.

Currently focused on machine learning, AI agents, automation, and embedded systems.

---

## What I Do

**Dual Trainee @ Nokia**
Working on machine learning integration in the testing department. Bridging theory and production code since day one.

**Tutor @ TH Nuremberg**
Running practical sessions for fellow students in:
- [Computer Architecture](https://github.com/Sommer-Lukas/CompArch-Tutorium) — processor design, ISA, microarchitecture, pipelining, superscalarity, multithreading, cache coherence, memory organization, and performance evaluation
- [Theoretical Computer Science](https://github.com/Sommer-Lukas/Ti-Tutorium) — automata theory (DFA/NFA, pushdown automata, Turing machines), formal languages, regular expressions, context-free grammars, and the pumping lemma

**Formula Student**
Part of [Strohm & Söhne](https://strohmundsoehne.de/) — working on autonomous system software with a focus on performance optimization and project management.

---

## Projects

### [ColonySearch](https://github.com/Sommer-Lukas/ColonySearch)

**Distributed search engine with ant-colony pheromone routing — no central server, no shared index.**

<img src="https://i.icoziv.workers.dev/icons?i=python,sqlite,googlegemini,jupyter,flask" />

A mesh of independent nodes each hold a local SQLite FTS5 index. Queries propagate through a NetworkX graph the same way an ant colony finds food — following pheromone trails left by successful past queries. Nodes that return good results gain reputation; queries flow toward them naturally, dead ends evaporate. Every routing decision is made locally. There is no coordinator.

*Introduction to Bionic Computation — THN* &nbsp;·&nbsp; [Repository](https://github.com/Sommer-Lukas/ColonySearch)

---

### [Stateflow](https://www.stateflow.top)

**Visual automata workbench — build, simulate, and test DFA, NFA, PDA, and Turing Machines in the browser.**

<img src="https://i.icoziv.workers.dev/icons?i=vuejs,typescript,azure,githubactions" />

Grew out of preparing tutor materials for Theoretical Informatics — the tool I wished existed when I was learning this stuff. Features an interactive canvas editor, step-by-step simulation with PDA stack and TM tape visualization, batch test runner with expected accept/reject checks, a rule-based structural validator, and local persistence in browser storage.

[Live demo](https://www.stateflow.top) &nbsp;·&nbsp; [Repository](https://github.com/Sommer-Lukas/ti-tutor) &nbsp;·&nbsp; Deployed on Azure Static Web Apps

---

### [OncoBoard.ai](https://onco-board-ai.vercel.app)

**Multi-agent clinical decision support — from 8 hours of prep to 8 minutes.**

<img src="https://i.icoziv.workers.dev/icons?i=python,fastapi,vuejs,postgresql,vercel,googlegemini" />

Built for the AI Agent Olympics Hackathon (Lablab.ai — Google DeepMind track). Preparing a breast cancer case for a multidisciplinary tumor board takes eight hours of manual work. OncoBoard.ai runs a coordinated pipeline of agents — radiology interpretation, pathology summary, NCCN/ESMO guideline matching, clinical trial search, past case retrieval — that produces the same structured output in under 8 minutes. Clinicians make every decision; the agents remove the busywork.

During the board, a transcript agent captures decisions as they form. A RAG-backed chat lets clinicians ask plain-language questions grounded strictly in the current patient's data — no hallucination, no treatment recommendations.

[Live demo](https://onco-board-ai.vercel.app) &nbsp;·&nbsp; [Repository](https://github.com/RaneemK-commits/OncoBoard.ai) &nbsp;·&nbsp; Deployed on Vercel

---

## Tech Stack

<table>
  <tr>
    <td><b>Languages</b></td>
    <td><img src="https://i.icoziv.workers.dev/icons?i=c,cpp,python,bash" /></td>
  </tr>
  <tr>
    <td><b>Frontend</b></td>
    <td><img src="https://i.icoziv.workers.dev/icons?i=vuejs,javascript,typescript,html,css" /></td>
  </tr>
  <tr>
    <td><b>Backend</b></td>
    <td><img src="https://i.icoziv.workers.dev/icons?i=fastapi,flask" /></td>
  </tr>
  <tr>
    <td><b>Cloud & Infra</b></td>
    <td><img src="https://i.icoziv.workers.dev/icons?i=docker,azure,vercel,linux,git,github,ubuntu" /></td>
  </tr>
  <tr>
    <td><b>Data & AI</b></td>
    <td><img src="https://i.icoziv.workers.dev/icons?i=sqlite,postgresql,pandas,tensorflow,numpy" /></td>
  </tr>
  <tr>
    <td><b>Agentic Tooling</b></td>
    <td><img src="https://i.icoziv.workers.dev/icons?i=googlegemini,claudeai" /></td>
  </tr>
</table>
