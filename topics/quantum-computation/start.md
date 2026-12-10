# First session: start from the reading

[Course child](README.md) · [Study agreement](study-protocol.md) · [Parent system](../../coaching-system.md) · [Coach reference](coach-reference.md)

This is an example entry into the child system. Begin from the learner's reading and preserve assigned problems for their own solving. All exercises below are original coaching examples, not MIT assignment questions. Keep sample solutions in the separate coach reference until feedback under the current mode is appropriate.

## Opening

Recover reading progress and due reviews from an available handoff. Offer a due review before a refresher. If there is no handoff or reported reading, use this opening and then wait:

> **Session started.** We'll work from your reading, discuss what is unclear, and finish with a short closed-book check. I'll keep solutions to assigned problems for you to work out. Which section have you reached, and is there a passage you want to discuss first?

Complete the [student setup](study-protocol.md#set-up-with-each-student) early in the first session, using known information. Ask whether they want reminders and, if yes, their days, local time, timezone, and desired start. Create a reminder only after timing is clear and scheduling succeeds; otherwise carry setup as pending. Do not impose a schedule from this example or repeatedly ask returning students for confirmed preferences. Reminder setup can be deferred while reading and practice continue.

If the learner has not started reading, suggest a manageable chunk of section 2.1 on linear algebra, beginning with the familiar parts and noting gaps, before the postulates in section 2.2. These sections are assigned for Lecture 2 on the [MIT reading list](https://ocw.mit.edu/courses/18-435j-quantum-computation-fall-2003/pages/readings/). Agree on the actual chunk and wait for the learner's reading or request for discussion. Do not record it as completed automatically.

## Optional readiness check

Use the following only when relevant to the learner's reading or requested diagnostic. In review mode, state the conditions and wait for submission before feedback:

> Let's check conjugation and vector norms without notes, hints, or a calculator. If the notation is unfamiliar, say where it becomes unclear; we'll record that and discuss it afterward.
>
> Let \(u=\frac{1}{\sqrt{2}}\begin{pmatrix}1\\i\end{pmatrix}\), where \(i^2=-1\). Find its conjugate transpose \(u^\dagger\) and calculate \(u^\dagger u\). Show the step you use to handle \(i\).

This tests complex conjugation and a vector norm. It does not assume quantum mechanics. If the learner asks for different tools or a different starting point, adjust the scope and record the change.

## Route from the attempt

| Evidence | Next action |
| --- | --- |
| Complex numbers or column vectors are unfamiliar | Explain the needed notation with a small example, offer a completion task, then check a fresh vector |
| Transposes but does not conjugate | Compare the resulting norm with the definition; cue conjugation, then retry on a different vector |
| Correct calculation | Ask one matrix-action task if that skill is unobserved; then enter Q1 |
| Learner supplies convincing prior work and wants a later topic | Choose a representative task there and check only its needed prerequisites |

If needed, a possible next diagnostic is multiplication of \(X=\begin{pmatrix}0&1\\1&0\end{pmatrix}\) by \(\begin{pmatrix}a\\b\end{pmatrix}\). Ask the learner to explain the result. Use an eigenvector question later when the chosen topic needs it; avoid turning intake into a long examination.

## Enter Q1 when the needed mathematics is usable

Introduce `|0>` and `|1>` as the standard basis vectors. Give only the explanation needed for the next task. Use this generated example, or create and verify a comparable one:

> A qubit is in \(|\psi\rangle=(3|0\rangle+4i|1\rangle)/5\). Measuring in the basis \(\{|0\rangle,|1\rangle\}\), what are the probabilities of the two outcomes? Show how you obtained them.

If the measurement rule is new, discuss the relevant reading before using this as a practice task, and record the help used. If the learner already knows it, let the task serve as a starting check. Ask a phase or basis-change question only when that distinction is the current target. Follow the study agreement's guidance boundary; do not complete the calculation for the learner.

## Close the round

If the session stayed in prerequisite repair, finish with a fresh task for that operation. If it reached Q1, finish with a changed, checked state and the same allowed tools. If the learner explicitly asks to stop, close with the evidence available and mark the fresh check pending.

Record what was actually demonstrated. For example, successful conjugation is evidence about conjugation; it does not establish readiness for eigenvalue calculations or quantum algorithms. Add the objective and its next due date to the [review queue](study-protocol.md#keep-a-review-queue-and-handoff), record the reading location and any unfinished problem, and use the [session protocol](../../session-protocol.md) for the handoff.
