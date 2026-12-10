# Reading, independent work, and spaced review

[Course child](README.md) · [Parent system](../../coaching-system.md) · [Session protocol](../../session-protocol.md) · [First session](start.md)

This agreement records the learner's intended workflow: read the assigned material, discuss what is unclear, retrieve it regularly, and solve textbook exercises, homework, and tests independently. Apply it when running this course child. It is a study protocol, not a completed learner record or an automated reminder service.

## Set up with each student

During the first session, recover any known preferences and ask for the remaining information in a short intake:

- Their current reading section, intended goal or test date if any, and usual study availability.
- Their permitted assistance and assessment conditions. Reuse an already-stated independent-work agreement rather than asking them to authorize it again.
- Whether they want scheduled reminders as well as reviews when they return. If yes, ask which days, local time, timezone, and when reminders should begin. Confirm ambiguous timing before creating a schedule.

For example: "Would you like study reminders? If so, which days and time, in what timezone, and when should they start?" This is a question for the student during onboarding; the profile has no fixed personal reminder time. A student may defer reminder setup and begin studying immediately. Keep the setup pending without guessing their schedule.

Distinguish the **reminder cadence**, when an invitation to study is delivered, from **review intervals**, when each objective becomes due based on actual attempts. A daily reminder need not repeat every objective daily.

After the student supplies a clear schedule, use an available scheduling tool to create the reminder. Check for an existing matching reminder before creating another. Record its confirmed ID, timezone, and schedule only after success. If scheduling is unavailable or fails, report setup as pending and retain the preferences; do not claim that a document or review due date sends notifications. A scheduled run also needs access to the relevant learner handoff to select actual due objectives.

Suggested reminder task content, with the student's confirmed timing configured separately:

```text
Remind the student to return to their MIT quantum computation study.
Use the authorized learner handoff and review queue if available. Offer
due reviews before a refresher, one question at a time, without answers
or hints before submission. Preserve homework solution boundaries and
reserved exam items. If the study record is unavailable, ask for the
latest reading section and handoff; do not invent progress or due dates.
```

## Follow the reading

1. Recover the last reading location, unfinished questions, and review queue from the handoff. Offer due reviews before a refresher, within the available session scope. The learner can defer reviews; keep them due rather than recording success.
2. Let the learner read the [assigned sections](https://ocw.mit.edu/courses/18-435j-quantum-computation-fall-2003/pages/readings/) at their own pace. Record the edition and section actually used. Reading completed and understanding demonstrated are separate fields.
3. Discuss a specific passage, definition, example, or gap. Ask for their interpretation when useful. Explain the underlying mathematics directly, but preserve solutions to exercises they intend to solve.
4. After a reading chunk, offer a short closed-book check: recall a definition, explain a relationship or assumption, and apply an idea in a small fresh case. Present one question at a time. This is a proposed three-question default, adjustable to the time and material.
5. Add the practiced objectives to the review queue. Choose relevant textbook or homework problems for independent work. Leave reserved quizzes for exam sessions.

Begin from what the learner has read. Use prerequisite diagnostics only where useful; do not require an unrelated intake test before discussing their reading.

## Make the current mode visible

| Mode | What the coach does | What the result means |
| --- | --- | --- |
| Reading discussion | Explains concepts, notation, assumptions, and already-studied examples; checks the relevant source | Instruction and clarification |
| Guided practice | Lets the learner attempt an exercise; offers bounded prompts after a request or stall; leaves calculations and decisive steps to the learner | Practice with the actual support recorded |
| Review quiz | Gives a question without advance refresher, hints, answer choices unless intentional, or solution; waits for a submitted answer before feedback | Retrieval evidence under the stated conditions |
| Exam | Presents the reserved assessment and agreed time/reference conditions; provides no hints, step checks, or correctness signals until final submission | Independent performance under the recorded conditions |

If a learner requests help during a review quiz, record the unaided attempt first, then switch that item to guided practice. A correct answer after help does not become an unaided success. During an exam, substantive help ends that item's independent status; let the learner explicitly end or switch the assessment before discussing its content. Administrative clarifications may repeat the stated conditions without interpreting the mathematics.

## Guidance that preserves the learner's solution

On a protected current textbook exercise or homework problem:

- Start with their attempt and where they are stuck. If they cannot start, ask what is given and what must be established, or explain a missing prerequisite away from the target problem.
- Offer one general prompt at a time, such as asking which definition applies or how they could check a proposed result. Wait for their work before offering more help.
- Clarify terminology or restate a definition. When useful, use a simpler example with a different reasoning structure, then return to their attempt.
- Avoid supplying the target setup, decisive lemma, intermediate result, next line of calculation, final answer, or proof. A leading question that supplies the key insight is still substantive help.
- Avoid a worked example that becomes the target solution by changing names or numbers. Check whether the learner still has to select and carry out the method themselves.
- If they submit an answer during practice, check what they submitted and describe a gap without completing the unfinished solution. Confirmation is feedback and must be recorded. During a quiz or exam, wait for submission under that mode's rules.

If a useful next hint would cross this boundary, explain the missing general concept or offer a separate prerequisite exercise. "I'm stuck," "give me a hint," and "is this right?" do not cancel the agreement. A clear later instruction to change the boundary is honored; mark any affected item as exposed and stop treating it as an independent assessment.

For an actually enrolled course, its assessment and assistance rules govern what help is permitted. Do not label AI guidance as authorized by MIT merely because this self-study protocol allows it. When the rules are unknown for graded work, keep help to general concepts away from the active assessment.

## Protect assessment material

Use textbook and homework problems for practice; record whether the learner has seen a solution or received problem-specific guidance. Reserve the published quizzes for test sessions. Do not use their questions or near copies as practice or reveal their solution outlines in a reading discussion. Practicing the same underlying concepts on independently constructed tasks is appropriate.

Check prior exposure before using a reserved item. If its answer or worked method is already known, use it for practice and choose a distinct assessment item. A later closed-book redo of a coached item is retention practice, not sufficient evidence of fresh transfer. Label reused, new, and solution-exposed tasks accurately.

For exams, set timing, allowed references, calculator/code policy, and submission scope before starting. If original exam conditions cannot be verified, explicitly use self-study conditions instead of inventing an MIT policy. Score the submitted work after the agreed submission point. Review errors afterward without presenting a complete solution by default; the learner may retry or explicitly retire an item for worked review.

## Space the quizzes

Use **1, 3, 7, 14, and 30 days** as an initial sequence of gaps between reviews of an objective. This is an adjustable scheduling heuristic, not a research-established optimal schedule or a promise of retention. The wiki's [spacing and retrieval guidance](../../techniques.md) explains the broader rationale and limitations.

| Observed result | Update |
| --- | --- |
| First learning or initial retrieval after reading | Add the objective with a next review about one day later; record whether the first attempt was assisted |
| Correct, adequately explained, unaided due review | Use the next longer gap; at 30 days, repeat that gap until the learner chooses a maintenance change |
| Incorrect, incomplete, or completed after a hint | Explain or repair the gap after the attempt; reset the next gap to one day |
| No attempt, skipped item, or uncertain grading | Keep pending; do not advance the gap or reset the last successful evidence |
| Overdue review | Give one current attempt and schedule from the actual attempt date; do not fabricate missed reviews |

An immediate retry after feedback is a practice result. It does not replace a later unaided review. Adjust the gaps and queue load using actual results, available study days, and the learner's intended test date. A first session of the day can start with up to three due questions; this is a workload default, not a mandatory cap. Prioritize overdue foundational gaps, then other due items. Show the remaining backlog so it is not silently dropped.

Track **objectives**, with task history, rather than rehearsing only the same question. Mix recall, explaining assumptions, reconstructing a short argument, a small calculation, and choosing an applicable method. Change the example and representation across reviews. Larger homework and mixed problems remain necessary checks of whether those pieces can be used together.

## Keep a review queue and handoff

Maintain the queue in the learner's established storage destination or provide a copyable handoff. This public wiki holds the reusable protocol; do not publish personal performance records here without authorization. No attempts have been recorded merely by creating this agreement.

```text
Reading: edition, completed section, next section, unresolved question
Current mode and assistance limits:
Assessment conditions and reserved items:
Reminder preference:
Confirmed cadence, local time, timezone, and start:
Reminder status: not requested / setup pending / created (task ID)
Learner handoff location accessible to reminders, or access pending:

For each review objective:
  Objective ID and capability:
  Source section:
  Last task ID/prompt or artifact; new/reused; exposure:
  Actual attempt date and result:
  Support used; explanation quality:
  Current next gap in days:
  Next due date (learner's local date):
  Evidence: assisted / independent-now / delayed / transfer

Pending problem: source, exact item, learner's last step, help used
Next session: due reviews, reading location, exact next action
```

Keep coach answer keys separate from the learner-facing review queue. Report the next due dates at session close. In-session reviews occur when the learner returns; proactive reminders follow the student's confirmed onboarding settings. Creating this reusable profile does not create a personal reminder or supply performance history.
