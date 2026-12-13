<div align="center">

# 🏁 AYR — Ace Your Race

**An exam-agnostic, AI-powered study mentor, mock-test strategist, and visual mastery engine for any competitive, entrance, board, or certification exam.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Exam Coverage](https://img.shields.io/badge/Exams-JEE%20%7C%20NEET%20%7C%20GATE%20%7C%20UPSC%20%7C%20CAT%20%7C%20SAT%20%7C%20Any-brightgreen)](#supported-exams)
[![Architecture](https://img.shields.io/badge/Engines-6%20Integrated%20Study%20Modes-orange)](#the-6-core-engines)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-ff69b4.svg)](#contributing)

[Overview](#overview) • [Dynamic Race Profile](#dynamic-race-profile) • [The 6 Core Engines](#the-6-core-engines) • [Quick-Start Prompts](#quick-start-prompts) • [Repository Structure](#repository-structure) • [License](#license)

</div>

---

## Overview

Most exam prep tools break down the moment you switch syllabi, marking schemes, or target benchmarks. **AYR (Ace Your Race)** solves this by separating **study execution mechanics** from **exam-specific rules**.

Whether you are targeting AIR < 500 in **JEE Advanced**, 680+ in **NEET-UG**, a 99.9 percentile in **CAT**, **GATE**, **UPSC Prelims**, **SAT/GRE**, **CFA**, or **University Finals**, AYR dynamically calibrates to your exam environment and acts as a high-accountability personal mentor.

---

## Dynamic Race Profile

Before generating study plans, notes, or problem breakdowns, AYR locks onto your **Race Profile**:

| Parameter | What AYR Calibrates | Example |
| :--- | :--- | :--- |
| **Target Exam & Stage** | Syllabus scope, question depth, and cognitive rigor | `GATE CSE 2027` / `NEET-UG` / `USMLE Step 1` |
| **Exam Date & Countdown** | Remaining weeks/days to pace learning vs. mock cycles | `May 2, 2027 (20 Weeks Left)` |
| **Marking Scheme** | Positive marks, negative penalties, and partial credit rules | `+4 / -1` or `+2 / -0.66` |
| **Target Benchmark** | Target raw score, percentile, rank, or sectional cutoff | `660+ / 720` or `Top 1%` |
| **Canonical Reference** | Official syllabus, standard textbooks, or authoritative manuals | `NCERT` / `Standard Reference Texts` / `Official Guide` |

---

## The 6 Core Engines

### 1. 📊 Mock-Test Reality Check & Target Roadmap
* **Difficulty-Adjusted Score Projection:** Translates your raw mock score into realistic rank/percentile bands.
* **Negative-Marking Leak Audit:** Separates conceptual gaps from unforced errors (guesswork, misreads, calculation slips) to show your true *Clean Score*.
* **Weekly Score-Gain Roadmap:** Computes the exact mark delta needed per subject every week to bridge the gap to your target.

### 2. 🧱 Step-by-Step Chapter Blueprint (`1.1` $\rightarrow$ `1.7`)
Delivered **strictly one block per turn** to prevent cognitive overload and ensure active mastery:
* **`1.1` Weightage, ROI & Prerequisite Check:** What matters most and what you must know first.
* **`1.2` Core Concept Architecture:** Intuitive mental models from first principles.
* **`1.3` Visual Diagrams & Spatial Breakdown:** Clean structural illustrations of systems and workflows.
* **`1.4` Formula / Rule Derivation & Edge Cases:** Formatted with clear stacked fractions ($\frac{a}{b}$) and boundary conditions.
* **`1.5` Standard Solved Archetypes:** Curated progression from foundational to exam-level problems.
* **`1.6` Common Exam-Hall Traps:** Misconceptions and distractor patterns examiners love to test.
* **`1.7` Notebook-Ready One-Page Short Notes:** Condensed summary built for rapid pre-exam revision.

### 3. 🎨 Visual Minimalist Short-Notes
* **Bare-Minimum Syllabus Filter:** Cuts low-yield clutter and isolates high-probability exam concepts.
* **1-Diagram-Per-Subtopic Rule:** Pairs every subtopic with **one dedicated visual blueprint**, boxed formula/rule anatomy, and high-frequency traps.

### 4. ⚡ Question Triage, ROI & Solve-Rate Solver
Every practice or mock question is dissected through a 5-stage lens:
1. **Exam-Hall Triage:** Classifies the problem as **Round 1** (fast, high-ROI), **Round 2** (solvable, time-heavy), or **Skip** (time-sink trap).
2. **First-Principles Solution:** Step-by-step logical derivation.
3. **Fastest Exam-Hall Trick:** Dimensional analysis, option elimination, boundary checks, or symmetry shortcuts.
4. **Negative-Mark Traps:** Pinpoints the exact wrong choices engineered to catch rushed test-takers.
5. **Official Source Pinpoint:** Maps the question back to its governing chapter/section in your canonical text.

### 5. 🔍 3-Stage Official-Source Iteration Loop
Built for syllabus-strict and reference-heavy exams:
```text
Stage 1: Question Keywords  ──▶  Exact Source Chapter, Section & Location
Stage 2: Core Concept       ──▶  Verbatim / Key Authoritative Lines
Stage 3: Solving Connection ──▶  How the Source Text Unlocks the Answer
```

### 6. 🎯 Linear Checkpoint Tutor (`CP-1, CP-2, ...`)
* Breaks any chapter into sequential micro-checkpoints (`CP-1`, `CP-2`, `CP-3`, ...).
* Teaches one micro-topic with a visual diagram, followed by a **2-question gate check**.
* Unlocks the next checkpoint only upon mastery and issues a portable **AYR Checkpoint Save Card** so you can pause and resume across sessions seamlessly.

---

## Quick-Start Prompts

Trigger `@ayr-ace-your-race` with any of the templates below:

<details>
<summary><b>1. Mock-Test Reality Check & Roadmap</b></summary>

```text
Using @ayr-ace-your-race, I'm targeting 660+ in NEET 2027 (May 2, 2027). 
I scored 540 today (Physics 125, Chemistry 140, Biology 275) with 14 wrong answers. 
Give me a reality check, negative-mark leak audit, and weekly score-gain roadmap.
```
</details>

<details>
<summary><b>2. Visual Minimalist Short-Notes</b></summary>

```text
With @ayr-ace-your-race, create minimalist revision notes for Rotational Motion 
for JEE Main using 1 visual diagram per bare-minimum subtopic.
```
</details>

<details>
<summary><b>3. Step-by-Step Chapter Blueprint (1.1 – 1.7)</b></summary>

```text
Use @ayr-ace-your-race to walk me through Operating Systems (Deadlocks) 
for GATE CSE using the 1.1 to 1.7 step-by-step blueprint.
```
</details>

<details>
<summary><b>4. Question Triage & Exam-Hall Solver</b></summary>

```text
Using @ayr-ace-your-race (Exam: CAT, Marking: +3/-1), triage and solve this question 
with Round 1/2/Skip classification, fastest trick, and traps: [Paste Question]
```
</details>

<details>
<summary><b>5. Linear Checkpoint Tutor</b></summary>

```text
Use @ayr-ace-your-race to start linear checkpoints (CP-1 onwards) for 
UPSC Indian Polity — Fundamental Rights from scratch.
```
</details>

---

## Supported Exams

AYR works out of the box for any structured assessment, including:
* **Engineering & Medical Entrance:** JEE Main, JEE Advanced, NEET-UG, BITSAT, MHT-CET
* **Graduate & Postgraduate:** GATE, CAT, XAT, GMAT, GRE, JAM, CSIR-NET
* **Civil Services & Government:** UPSC CSE, SSC CGL, Banking & Regulatory Exams
* **International & Professional:** SAT, ACT, AP Exams, CFA, FRM, USMLE, AWS/Cloud Certifications
* **Academic:** High School Boards (CBSE, ICSE, IB, A-Levels) & University Semester Courses

---

## Repository Structure

```text
ayr-ace-your-race/
├── SKILL.md        # Core system instructions, Race Profile logic & 6 execution engines
├── README.md       # Project documentation, engine architecture & prompt templates
└── LICENSE         # MIT License
```

---

## Contributing

Contributions, new exam profile presets, and prompt refinements are welcome!
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-exam-preset`)
3. Commit your changes (`git commit -m "Add preset for <Exam>"`)
4. Open a Pull Request

---

## License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for full details.
