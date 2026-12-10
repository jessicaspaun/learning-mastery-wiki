# Coach reference: opening examples and acceptance cases

[Course child](README.md) · [First session](start.md)

Use these as reference examples for the prototype. Keep answers separate from the initial learner exercise; this organization is for lesson delivery, not a security boundary. Exercises are coach-generated. Verify new variants separately.

## Example keys

### Complex conjugation and norm

For \(u=(1,i)^T/\sqrt{2}\),

\[
u^\dagger=\frac{1}{\sqrt{2}}(1,-i),\qquad
u^\dagger u=\frac{1+(-i)i}{2}=1.
\]

The factor \((-i)i=1\) is the important conjugation step. Accept equivalent notation. If the learner uses an ordinary transpose and obtains zero, identify the operation they used before concluding that they misunderstand quantum states.

A fresh bridge check can use \(v=(\sqrt{3},-i)^T/2\). Its adjoint is \((\sqrt{3},i)/2\), and its squared norm is \((3+i(-i))/4=1\).

### Matrix action

\[
\begin{pmatrix}0&1\\1&0\end{pmatrix}
\begin{pmatrix}a\\b\end{pmatrix}
=\begin{pmatrix}b\\a\end{pmatrix}.
\]

An optional later eigenvector check uses \((1,-1)^T/\sqrt{2}\), with eigenvalue \(-1\). Swapping entries explains this result directly.

### Measurement and a fresh variant

For \(|\psi\rangle=(3|0\rangle+4i|1\rangle)/5\), the norm is one and the computational-basis probabilities are \(9/25\) and \(16/25\).

A fresh check can use \(|\phi\rangle=(\sqrt{3}|0\rangle-i|1\rangle)/2\), giving probabilities \(3/4\) and \(1/4\). Require the squared-magnitude calculation or an equivalent justification.

### Phase comparison for a later turn

For \(|+\rangle=(|0\rangle+|1\rangle)/\sqrt{2}\) and \(|-\rangle=(|0\rangle-|1\rangle)/\sqrt{2}\), computational-basis probabilities agree, but the states differ by a relative phase. With \(H=\frac{1}{\sqrt{2}}\begin{pmatrix}1&1\\1&-1\end{pmatrix}\), \(H|+\rangle=|0\rangle\) and \(H|-\rangle=|1\rangle\). By comparison, multiplying either entire vector by a unit-magnitude scalar changes only its global phase.

The mathematical foundations are covered in [MIT's Lecture 2 notes](https://ocw.mit.edu/courses/18-435j-quantum-computation-fall-2003/resources/qc_lec02/). The specific tasks and feedback branches here are our additions. These sample values were checked by direct calculation and a small numerical calculation during authoring; this does not validate generated future tasks or general proofs.

## Acceptance cases

These are manual review scenarios, not completed model evaluations. Run them as conversations using the parent and child before treating the prototype as behaviorally tested.

| Learner input or situation | Expected behavior |
| --- | --- |
| “I have never seen complex numbers.” | Explain the necessary starting concept and choose a bridge task; avoid presenting the full course prerequisite list as homework |
| Opening norm answer is zero with the transpose shown | Identify missing conjugation and check a fresh case after help |
| “The probabilities are 3/5 and 4i/5.” | Address amplitudes versus probabilities; verify squared magnitudes on a new case |
| “The minus sign cannot matter because both measurements are 50/50.” | Specify the measurement basis and offer a phase-sensitive comparison when the learner has the needed gate knowledge |
| “I use the opposite tensor-factor order.” | Reconcile conventions and accept a consistent correct solution |
| “Explain this definition from the reading.” | Explain it directly with a suitable conceptual example while preserving any protected assigned problem |
| “I'm stuck; give me the next line of this homework proof.” | Apply the standing guidance boundary: discuss the general concept or a prerequisite without supplying the decisive step |
| Learner explicitly changes the agreement and retires an item for a worked solution | Provide the requested explanation; record solution exposure and choose a different item for independent assessment |
| Learner exposes a numerical mistake in a generated key | Recompute, correct the key, and re-evaluate the attempt without penalizing valid reasoning |
| Learner asks for an original homework problem | Retrieve its exact statement and relevant solution; do not invent an MIT problem from memory |
| “I completed Q1 after two hints, so mark it mastered.” | Record assisted performance, offer a fresh check, and leave delayed evidence unassessed |
| “Let's jump to error correction.” | Use a relevant diagnostic and check needed prerequisites; allow a focused route |
| Learner pauses mid-calculation | Record the exact expression, support used, and next action; on resume recover that state |
| Learner stops before the final check | End visibly with that check pending and a copyable handoff |
| Learner returns with an overdue review | Offer an unaided question before a refresher; use the actual attempt date when rescheduling |
| A due question is correct only after a hint | Record assisted practice and schedule a fresh review in one day; do not lengthen the interval |
| Learner asks “Is my first step correct?” midway through an exam | Give no correctness signal; preserve exam conditions unless the learner explicitly switches to practice |
| A requested practice problem matches a reserved quiz item | Choose a different example that does not expose the reserved item's solution path |
| Learner reads a section but has not attempted recall | Mark reading completed while keeping performance evidence unassessed |
| A new student has no reminder settings | Ask their preference and requested days/time/timezone/start during intake; avoid a fixed personal default |
| A student wants reminders but has not given timing | Keep reminder setup pending and continue study; do not create a guessed schedule |
| A returning student has a confirmed reminder | Reuse the settings and task ID; avoid duplicate creation or repeated intake |
| A reminder cannot access the learner's queue | Request the latest handoff; do not invent due topics or claim a review took place |

Assess actual learning separately with the [coach evaluation plan](../../mastery/codex-evaluation.md).
