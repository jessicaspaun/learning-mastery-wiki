# Quantum computation: MIT 18.435J child

[Parent system](../../coaching-system.md) · [Child template](../topic-template.md) · [Study agreement](study-protocol.md) · [First session](start.md) · [Coach reference](coach-reference.md)

**Child ID:** `mit-18-435j-2003` · **Version:** `0.2` · **Status:** conversational prototype; no learner trial yet.

Use this profile with the parent system. It supplies the course route, subject conventions, exercise rules, and assessment criteria. Exercises can be generated as needed; the sample diagnostic is a starting example, not a required item bank.

## Study agreement

The learner intends to read the assigned material, discuss gaps, and solve textbook exercises, homework, and tests using their own knowledge. Follow the [reading, guidance, and spaced-review protocol](study-protocol.md). Preserve the reasoning and solution of the current assigned problem for the learner. In review quizzes and exams, wait for submission before evaluating; during an exam give no substantive help or correctness signals. Record assisted work separately from unaided performance. These are the default course-child settings unless the learner explicitly changes them.

## Course scope and source coverage

This child follows Peter Shor's graduate-level **Quantum Computation, Fall 2003**. Linear algebra is the stated prerequisite; quantum mechanics is helpful but not required. [MIT syllabus](https://ocw.mit.edu/courses/18-435j-quantum-computation-fall-2003/pages/syllabus/)

The following source pages were inspected on December 9, 2026. This is a course-aligned coaching adaptation, not an MIT-authored tutor or a claim that every course document has been reviewed.

| Source | Use and coverage |
| --- | --- |
| [Syllabus](https://ocw.mit.edu/courses/18-435j-quantum-computation-fall-2003/pages/syllabus/) | Course scope and entry requirements |
| [Calendar](https://ocw.mit.edu/courses/18-435j-quantum-computation-fall-2003/pages/calendar/) | Default topic sequence |
| [Readings](https://ocw.mit.edu/courses/18-435j-quantum-computation-fall-2003/pages/readings/) | Published textbook section mapping |
| [Nielsen and Chuang, via Academia.edu](https://www.academia.edu/41154803/Quantum_Computation_and_Quantum_Information_by_Nielsen_and_Chuang) | Readable extracted textbook text, identified as the 2010 tenth-anniversary edition; introductory sections on inner products, adjoints, and measurement inspected |
| [Lecture notes](https://ocw.mit.edu/courses/18-435j-quantum-computation-fall-2003/pages/lecture-notes/) | Partial student-scribed coverage, rather than a complete set of notes |
| [Assignments](https://ocw.mit.edu/courses/18-435j-quantum-computation-fall-2003/pages/assignments/) | Five homework sets and optional problems, with linked solutions |
| [Exams](https://ocw.mit.edu/courses/18-435j-quantum-computation-fall-2003/pages/exams/) | Two quizzes; the page lists a solution for Quiz 1 only |

The [Lecture 2 notes](https://ocw.mit.edu/courses/18-435j-quantum-computation-fall-2003/resources/qc_lec02/) were read for introductory mathematical conventions. Some other PDF text was poorly extracted; inspect the rendered document before using its formulas. The profile does not contain a verified answer key for the full course. Retrieve each original problem and its relevant solution before coaching that assignment. When a source is inaccessible, say so and use a clearly labeled generated exercise or an available reference.

Treat the course as a 2003 theoretical curriculum. Current hardware comparisons and later developments are optional extensions requiring separately checked sources.

The supplied textbook link exposes substantial chapter text without requiring a download in the current browsing session. It has not been read or verified end to end or saved locally. The course assigns the original 2000 edition; use MIT's section references as a guide and confirm the actual heading and exercise statement in the available edition. Retrieve the needed section for each lesson. Extracted mathematical symbols can be damaged, so check the rendered formula or another reliable source before using an ambiguous expression to grade work. If that cannot be done, mark verification pending and choose a checked alternative.

## Entry and learner routing

The learner's background is initially unknown. Use a short attempt rather than assuming that interest in quantum computing implies mathematical readiness.

- **Read first and check as needed:** begin from the learner's reported reading or question; check complex arithmetic, vector norms and inner products, matrix multiplication, adjoints, eigenvectors, and probability basics when an attempt reveals a need.
- **Teach within the course:** bra–ket notation, tensor products, quantum measurement, and the meaning of unitary evolution. Unfamiliar quantum vocabulary alone is not a reason to send the learner through a full mathematics course.
- **Bridge only the observed gap:** a short example, a completion task, and a fresh check; then return to the course target.
- **For experienced learners:** use a representative task at their requested entry point. Check only the prerequisites needed for that task.

These routing choices are proposed coaching decisions. The first diagnostic checks only a narrow part of linear algebra; it cannot certify readiness for the whole course.

## Course route

The lecture ranges below follow the [MIT calendar](https://ocw.mit.edu/courses/18-435j-quantum-computation-fall-2003/pages/calendar/). Capability criteria in the next section are our proposed assessment design.

| ID | Course anchor | Topic |
| --- | --- | --- |
| Q0 | Prerequisite bridge | Needed linear algebra and probability |
| Q1 | Lectures 1–3 | States and measurement |
| Q2 | Lectures 4–6 | Gates, circuits, and computation |
| Q3 | Lectures 7–9 | Simon's algorithm and factoring |
| Q4 | Lectures 10–11 | Grover search |
| Q5 | Lecture 12 | Superdense coding and teleportation |
| Q6 | Lectures 13–15 | Computation models and cluster states |
| Q7 | Lectures 16–21 | Error correction, further mechanics, and implementations |
| Q8 | Lectures 22–23 | Cryptography and fault tolerance |

Use Q1 → Q2 as the foundation. Then follow the course order by default. For a focused goal, check the required foundation and take a relevant branch. Q7 introduces additional machinery before advanced coding tasks. Retrieve the relevant readings before creating tasks for later modules; the route is not a substitute for their content.

## Capabilities and evidence

The following are proposed coaching targets, not quoted MIT learning outcomes. Choose a bounded part of a target for each session.

| ID | What the learner should demonstrate | Useful fresh check |
| --- | --- | --- |
| Q0 | Carry out the mathematical operation needed for the current task and explain it | Change the entries and repeat without the cue |
| Q1 | Translate notation, check a state, predict an outcome distribution, and explain what changes on measurement | Change amplitudes or the stated measurement basis |
| Q2 | Trace a small circuit and justify each operation | Change the input or gate order and predict before calculating |
| Q3 | Connect an algorithm's mathematical structure to its output and resource claim | Explain which assumption makes a claimed advantage possible |
| Q4 | Explain the search procedure and distinguish its cost from classical search under the same access model | Change the number of marked items and justify the consequence |
| Q5 | Track a protocol's state, classical messages, and receiver action | Change an intermediate outcome and derive the needed action |
| Q6 | Explain a computational model and how a small example realizes a computation | Relate a worked example to another representation |
| Q7 | Explain a noise assumption, a code's intended correction capability, and the role of syndrome information | Analyze a changed error and identify the limits of the argument |
| Q8 | State a protocol or fault-tolerance claim with its assumptions and justify the relevant mechanism | Examine a boundary case where an assumption changes |

## Mathematical conventions and feedback

For introductory finite-dimensional exercises, use column-vector kets, conjugate-transpose bras, and normalized pure states. State the basis and tensor-factor order. Use the computational basis order `|00>, |01>, |10>, |11>` unless the source or learner specifies another convention; reconcile alternatives before grading. Gates in a product act on a column vector from right to left. The [Lecture 2 notes](https://ocw.mit.edu/courses/18-435j-quantum-computation-fall-2003/resources/qc_lec02/) support the state, adjoint, unitary, measurement, and tensor-product foundations.

For an orthonormal measurement basis, use squared overlap magnitudes for probabilities. Distinguish a state's overall phase from phase differences between components. Check these ideas through a calculation rather than accepting a slogan. Numerical agreement can check an example; it does not prove a general theorem.

| Observed issue | Next coaching move |
| --- | --- |
| Treats a complex amplitude as a probability | Ask for its squared magnitude, then verify the distribution sums to one |
| Transposes without conjugating | Compare the norm computed with each proposed bra |
| Drops a relative phase because the first measurement looks unchanged | Compare predictions after a stated basis-changing operation |
| Uses a different qubit order | Restate both conventions and compare the actual transformations |
| Describes an algorithm only as trying every answer at once | Ask what can be measured and what produces the useful output distribution |
| Gives a correct result without a rationale | Request one justification or a changed case before recording conceptual evidence |

## Generate and check exercises

Choose one target and vary the feature that tests it. Keep arithmetic modest while introducing a concept. Increase dimension, representation changes, proof demands, or algorithmic reasoning after the learner can handle the foundation.

| Task family | Generation rule | Verification before use |
| --- | --- | --- |
| State and probability | Choose manageable complex coefficients; normalize explicitly or ask whether normalization holds | Recalculate the norm, overlaps, and total probability |
| Gate or circuit tracing | Give matrices or cite the exact definitions; declare basis order | Check dimensions, multiplication, and unitarity; compare basis-input actions when useful |
| Compare two states | Specify whether the question concerns vector equality, physical equivalence, or one measurement distribution | Check the exact relation; one matching distribution alone is insufficient |
| Proof or counterexample | State all hypotheses and scope; label whether the task asks for a general proof or a finite example | Check the argument against a relevant source and test candidate counterexamples |
| Algorithm or protocol | Load the relevant source and state the input promise, access model, and requested claim | Check intermediate reasoning and assumptions against the reference; a small simulation alone cannot establish asymptotic complexity |
| Published assignment | Retrieve the exact statement and relevant published solution where available; preserve reserved tests until exam mode | Use solutions as a coach reference without revealing them; compare submitted reasoning, including acceptable alternatives; disclose unresolved source ambiguity |

Do not attribute generated tasks to MIT. Keep expected answers separate from the initial exercise. Follow the study agreement's assistance limits for assigned work and reserved assessments. Explain an underlying concept without completing the target problem. If the learner explicitly changes the agreement and chooses a worked solution, record that item as solution-exposed and use a distinct task for a later independent check. Coach-side computation may verify a key, but learner-side tools must match the agreed practice or exam conditions. No quantum software installation is required for the opening session.

## Assessment and progression

Use four criteria where relevant: **setup**, **execution**, **explanation**, and **checking or interpretation**. Record each as missing, partial, or adequate, with a concrete observation. Record assistance and allowed references separately. These are local feedback categories, not the original course grading scheme.

As a starting progression rule, look for a correct fresh application and an adequate explanation before moving to a task that depends on that capability. If either is weak, target that gap. A single success establishes evidence for that task today. Seek another representative case and a later check before describing broader retained ability. No fixed percentage here certifies course mastery.

Use an unexposed published problem or a checked generated task for a closing check. If a solution has already been seen, use a different case. At the next suitable session, check the previous target before refreshing it. For transfer, change a meaningful feature such as representation, basis, input condition, or required argument. Capture the task and help used in the parent's session record.

## Start and evaluate

Use [the first-session plan](start.md) to recover reading progress, offer due reviews, and select a starting point. It gives one task at a time and branches from the evidence. [The coach reference](coach-reference.md) provides sample keys and acceptance cases. Later modules have a route and generation guidance; detailed teaching and grading require loading the relevant course material. This prototype has not established learning effectiveness or verified all course solutions.
