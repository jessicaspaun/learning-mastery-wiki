# Maintaining local learner progress

[Directory guide](README.md) · [Session protocol](../session-protocol.md)

The learner has authorized this directory for personal progress, individualized assignments, and session handoffs. Maintain it as part of relevant learning work without repeatedly asking where to save. Follow the learner's current request and preserve existing records. Do not publish or stage its personal contents.

## Open or initialize a topic

1. Read `<topic>/progress.md`, `<topic>/reviews.md`, the latest relevant session handoff, and `<topic>/assignments/index.md` when present. Load the reusable topic profile separately. Read only the material needed for the current task; answer keys should not be placed in learner prompts during independent checks.
2. If the topic has no local directory, create the structure described in the README. Use the wiki topic slug. Initialize concepts as unassessed; record only goals, materials, and preferences actually known.
3. Confirm that personal paths are ignored with `git check-ignore` from the repository root. The exceptions are only `progress/README.md`, `progress/AGENTS.md`, and `progress/.gitignore`. Do not add exceptions for new personal files. Check `git ls-files -- progress/` before staging: any personal file listed there needs attention, since ignore rules do not affect already tracked files. Never remove a file from Git history or change the index without the required authorization.

## Maintain the concept record

Use `progress.md` as the current summary. Track each concept at a useful granularity: distinguish noun countability, quantity words, countable units, and agreement rather than treating all of Grammar as one skill. Use stable topic or concept IDs and these states:

| State | Meaning |
| --- | --- |
| unassessed | No usable attempt or clearly identified report establishes current ability |
| practicing | Learning or practice is underway; record any assistance |
| needs help | An actual attempt or learner report identifies a specific gap; record what happened and the next repair |
| mastered | The stated criterion has been met with supporting evidence; record the scope and date, plus retention and transfer evidence separately |

For each concept record the current state, evidence or learner report and date, help used, unresolved issue, and next action. Link to the filled attempt or session containing the evidence. Keep independent success today, delayed retention, and transfer separate. Treat learner-reported mastery as a report until checked; do not silently convert it into observed mastery.

Set an appropriate criterion before evaluating mastery, using the learner's goal and topic guidance. A common starting criterion is accurate fresh application and explanation without substantive help, followed by a later independent check; adapt it instead of inventing a universal score. Do not mark mastery from reading, receiving a worksheet, seeing a key, or completing assisted practice. If a later attempt exposes a gap, update the state and preserve earlier evidence in session history. Keep unknown skills unassessed rather than placing them in needs help.

## Prepare and catalog assignments

Create a stable ID such as `grammar-2026-12-11-001-countable-nouns`. Include topic, learner-local preparation date, sequence, and a short subject. Avoid overwriting an existing ID. Worksheets, homework, quizzes, tests, and other task types all use the same structure.

- Put the pristine learner prompt in `blank/`. Do not include answers in the blank version. Preserve any original combined prompt and key under `source/` when needed.
- Put checked solutions and explanations in `answer-keys/`, with acceptable alternatives and the verification status. Keep them separate from the blank prompt. A learner request for the key should be honored.
- Put each submitted or filled version in `filled/` with a distinct attempt number and actual date when known. Keep the submitted work unchanged; place corrections, scores, explanations, and assistance notes in a matching `feedback/` file. Never create a fictional filled attempt or overwrite a prior submission.
- Use the assignment README for task type, objective IDs, source or book section actually known, creation date, instructions and permitted support, file links, key verification, and exposure information. Unknown exposure remains unknown; key availability is not proof it was read.
- Add or update the assignment index with ID, type, concepts, stage, preparation date, attempt or feedback references, and next action. Use stages such as prepared, in progress, submitted, reviewed, or archived; advance them only after the corresponding event. Completion and mastery are separate.

When creating or modifying printable documents, use the document workflow and visually check the rendered output. If no reliable key can be verified, label it pending and do not use it for definitive scoring. Preserve generic reusable examples in topic documentation, but keep files and feedback prepared specifically for this learner here.

## Record results and resume work

After a meaningful assessment or practice result, update the relevant concept entries and assignment stage from the actual evidence. At a session close or pause, save a dated record in `sessions/`, using the session protocol's fields: target, task, attempts, support, result, remaining gap, and exact next step. Use a sequence when more than one session shares a date. A document preparation request alone does not create a completed study session.

Keep review objectives, last actual result, allowed support, exposure, and next agreed or suggested check in `reviews.md`. Label suggestions and confirmed dates separately. Do not invent attempt dates, missed reviews, mastery, or reminder preferences. A review queue is not an automated reminder.

Verify saved files and links before reporting success. If records conflict, preserve the underlying attempts, explain the uncertainty, and ask only when necessary to resolve it. Before staging any wiki change, inspect `git status` and tracked paths to ensure personal contents are excluded. Never force-add ignored learner files, embed their contents in tracked examples, or commit or publish personal data without a new explicit request.
