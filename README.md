<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./banner-light.svg">
  <img alt="Shreekumar B — AI builder" src="./banner-dark.svg">
</picture>

AI & Data Science student in India, building AI systems that other people actually use — agents
that read, decide and act, the backends that serve them, and the checks that stop them shipping
something wrong. Most of my work sits somewhere between education technology, developer tooling
and computer vision. I'd rather understand a problem properly than reach for a model first.

---

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./capabilities-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./capabilities-light.svg">
  <img alt="Capability map across five engineering domains" src="./capabilities-dark.svg">
</picture>

---

### What I build

**AI agents** — this is where most of my work lives. Not one-shot prompting: systems that
classify what's being asked, pick the right tool, call it, and reason over what comes back
before answering. A developer-intelligence agent that reads a codebase and automates the boring
parts of a dev workflow, a compliance system that watches AI behaviour continuously instead of
auditing it once, and a grading engine that has to defend every mark it gives.
For [Bareeki’s practice-call integration](https://github.com/padmanabhansb08/pakka/pull/17), I fixed a startup deadlock by sending audio after the socket opens instead of waiting for the provider’s connection event. A regression test checks that ordering, and the PR documents a real Sarvam call with synthetic caller audio.

**EdTech** — **GradeMIND** is the main one. Handwritten answer sheets in, structured evaluation
out, built for real classrooms rather than a demo dataset. The hard part was never the OCR; it
was making the score explainable enough that a teacher would trust it.
[GradeMIND v2](https://github.com/bsrikumar855-dot/GradeMIND-Reloded/commit/3207d0dab27086c84d48c558e5a42b185252af64) uses one PostgreSQL snapshot for both the backup and its row counts, so ongoing OCR writes don’t skew restore checks.
A [readiness regression test](https://github.com/bsrikumar855-dot/GradeMIND-Reloded/commit/91f003efcc3f8da0d5b039d33a78422ffa02a962) runs the script’s SQL against the migrated PostgreSQL schema, after CI caught an invalid query that the Docker stand-in missed.
A [keyboard-only Playwright regression](https://github.com/bsrikumar855-dot/GradeMIND-Reloded/commit/d2b511c7f775f0ce7994a4029ea86f9f5787fe26) exercises grading from sign-in to finalization and reopening, and fails if a mouse or touch press is detected.

**Computer vision** — OpenCV pipelines for live video and document images: handwriting
extraction, real-time detection on CCTV feeds, and the unglamorous preprocessing that decides
whether any of it works.

**Backends & full stack** — FastAPI and Node services, REST APIs, PostgreSQL and MySQL, React
and TypeScript on the front. Most of what I build ships behind an endpoint someone can call.
For [Minchal](https://github.com/santheesh73/Minchal-deploy/commit/25d5dd44231edb2a45c9d7cbf27a8453861d2f15),
I built a manual-entry fallback for electricity bills that reuses the same validation as photo uploads.
I also added a [preflight regression](https://github.com/santheesh73/Minchal-deploy/commit/f5adcc00c5ed13f4191c81175d4d49eda6aac645) for the empty symptom list the real UI sends, after existing fixtures missed a backend crash.
For [Secure RAG Chatbot’s test fixture](https://github.com/bsrikumar855-dot/Rag-Chatbot/commit/29da06f27e7e8919b48350fb9e05bfebbcac41db), I reset retrieval depth and similarity thresholds before each test, alongside the database and vector store, to keep test settings isolated.
[Ahal API Reliability Workbench](https://github.com/bsrikumar855-dot/coderepo-react-node-ahal) chains API calls, passes values between steps, and records where a run failed.
The [local demo workflow](https://github.com/bsrikumar855-dot/coderepo-react-node-ahal/blob/main/backend/src/scripts/seed.js) creates a user, places an order for that user, then confirms the order using the ID returned by the previous step.

**Automation** — GitHub Actions, scheduled jobs and Python scripts doing the work I'd otherwise
do by hand twice a week.
After auditing two Python hackathon builds with [NO-SHORTCUTS](https://github.com/bsrikumar855-dot/NO-SHORTCUTS#real-world-results), I added regression tests so legitimate status mappings and exit codes wouldn't be flagged as shortcuts.

### Running right now

**PRYSM** — a continuous AI compliance operating system. Most compliance is a one-time audit that
goes stale the day after it passes; PRYSM treats it as a running process, monitoring AI behaviour
continuously and enforcing policy while the system is live, not after. The point is that a system
which passed review in January can drift by March, and nothing announces it unless something is
watching.

In active development · `TypeScript` · continuous monitoring + policy enforcement

I co-authored a paper on PRYSM’s inline policy enforcement and tamper-evident evidence, listed in the [IJRPR November 2026 issue archive](https://ijrpr.com/archive.php?issue=11&volume=7) (vol. 7, issue 11, entry 1134).

---

### Selected work

Four, on purpose — not a repo index. Each one exists to prove something different.

| | |
|---|---|
| **[PRYSM](https://github.com/bsrikumar855-dot/PRYSM)** | A continuous AI compliance operating system. Most compliance is a one-time audit that goes stale the day after it passes; PRYSM treats it as a running process — monitoring AI behaviour continuously and enforcing policy while the system is live, not after. TypeScript. Flagship, in active development. |
| **GradeMIND** | AI answer sheet validation for educators. Handwriting to structured evaluation, with a rubric-grounded validator between the model and the mark. |
| **UNBLUFF** | Placement-preparation tool, built as a Prompt Wars hackathon entry in a 4-hour build. |
| **[DriftCheck](https://www.npmjs.com/package/@shreekumar007/driftcheck)** | A TypeScript CLI that checks a live deployment actually works, beyond the build succeeding. Published to npm. [Source and demo](https://github.com/bsrikumar855-dot/DriftCheck). |

The rest — experiments, tools and one-offs — are on
[GitHub](https://github.com/bsrikumar855-dot?tab=repositories) and the
[portfolio](https://shreekumarb.vercel.app/) if you want the full list.

I also contribute upstream. In [ilastik #3267](https://github.com/ilastik/ilastik/pull/3267),
I fixed how export dimensions appear in the settings dialog and how region coordinates appear in filenames.
The fix is included in [ilastik’s public 1.5.0b3 beta](https://github.com/ilastik/ilastik/releases/tag/1.5.0b3).
Two follow-up pull requests, both open as of December 26, propose fixes for [input links when saving a project in another folder (#3302)](https://github.com/ilastik/ilastik/pull/3302) and [preserving the saved input path when a missing-file repair fails (#3303)](https://github.com/ilastik/ilastik/pull/3303), with regression tests for both.

For [PlinthUI’s Flow Background](https://github.com/PlinthUI/PlinthUI/commit/c70b354f8e2b42045f37ddce94c63c7c7ac35270), I made the animation draw a single still frame when reduced motion is enabled and skip drawing when it’s offscreen.

---

### What building these actually taught me

**A model that can't be checked can't be trusted with a grade.** Early GradeMIND gave
wrong grades with confidence, and that’s the one failure mode a teacher will never forgive. The fix wasn't a better prompt — it was making every mark traceable to a line in the
rubric, and refusing to emit one that isn't.

**A forecast is only as good as its timeline.** In my [September Orchestrate audit](https://github.com/bsrikumar855-dot/Hackerrank-Orchestrate-September/blob/main/evaluation/FINAL_AUDIT.md), I caught a forecast counting salary before it was available. The fix uses the settlement date, with a regression test for the early-credit case.

**Compliance decays quietly.** A system that passed an audit in January can drift by March and
nothing announces it. That's the whole reason PRYSM is continuous — the failures worth catching
are the ones nobody is watching for.

**The second version is where the design happens.** AHAL-AI worked, but every new capability
fought the structure. Rewriting it as AHAL-V2 cost less than another six months of working
around the first architecture.

---

### How my systems run

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./pipeline-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./pipeline-light.svg">
  <img alt="Pipeline: answer sheet, vision and OCR, rubric grounding, LLM reasoning, validator, score and feedback, with a repair loop" src="./pipeline-dark.svg">
</picture>

Input gets parsed, grounded against the rules that apply to it, reasoned over, and then checked.
If the check fails, it loops back and repairs rather than shipping. The validator is the part
that makes the rest of it usable by someone who isn't me.

---

### Working with

`Python` · `TypeScript` · `JavaScript` · `FastAPI` · `Node.js` · `React` · `OpenCV` · `LangChain` · `LLM APIs` · `RAG` · `AI agents` · `PostgreSQL` · `MySQL` · `Docker` · `GitHub Actions` · `HTML/CSS` · `Git`

Currently levelling up on system design and production-grade LLM pipelines.

---

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/bsrikumar855-dot/bsrikumar855-dot/output/snake-dark.svg?v=2">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/bsrikumar855-dot/bsrikumar855-dot/output/snake-light.svg?v=2">
  <img alt="Contribution graph rendered as a snake" src="https://raw.githubusercontent.com/bsrikumar855-dot/bsrikumar855-dot/output/snake-light.svg?v=2">
</picture>

---

[Portfolio](https://shreekumarb.vercel.app/) · [LinkedIn](https://linkedin.com/in/shreekumar-b-103922381/) · bsrikumar855@gmail.com

> *If you want to crack the system, first understand the system.*
