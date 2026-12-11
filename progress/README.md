# Local learning progress

[Wiki home](../README.md) · [Agent directions](AGENTS.md)

Use this directory for your personal learning history and practice files across topics. This README, the agent directions, and this directory's `.gitignore` form the reusable scaffold. All other contents are ignored by Git. On a new checkout, the scaffold exists and agents create topic folders when needed; your local records are not downloaded from Git.

## What goes here

- Concepts mastered, concepts being practiced, and specific areas needing help, with supporting attempts and dates.
- Personalized worksheets, homework, quizzes, and tests, including original blank versions, filled attempts, separate answer keys, and feedback.
- Review plans, session notes, and the exact next step for resuming study.

Use one folder per topic, such as `grammar/` or `quantum-computation/`. Keep the topic's capability IDs where available.

```text
progress/
  .gitignore                 tracked ignore rules
  AGENTS.md                  tracked agent directions
  README.md                  tracked guide
  <topic>/                   everything below here is ignored
    progress.md              concepts, evidence, and areas needing help
    reviews.md               review queue and actual results
    sessions/                dated session records and handoffs
    assignments/
      index.md               assignment catalog and status
      <assignment-id>/
        README.md            task metadata and file links
        blank/               pristine prompts without answers
        filled/              submitted attempts kept separately
        answer-keys/         checked answers and explanations
        feedback/            feedback linked to a specific attempt
        source/              original combined files when needed
```

For Grammar, start locally with `grammar/progress.md` and `grammar/assignments/index.md`. Empty submission folders are intentional until work is submitted. The agent should read [AGENTS.md](AGENTS.md) before updating them.

Git ignore rules prevent normal Git inclusion; they do not encrypt or back up your files. Include this directory in any personal backup you choose. Files previously committed need separate handling because `.gitignore` does not untrack them.
