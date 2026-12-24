# Engineering Learning Lab

This repository is a practice workspace for Agentic Engineering and for small, self-contained exercises that support both learning tracks. Software Engineering and Agentic Engineering progress independently. The current focus is strong software foundations and practical agentic specialization, culminating in an independently verified workflow for a real engineering problem. The [Learning Roadmap](https://chatgpt.com/space/page_9b59e7de7ab0819191d2b2ba987717b9) defines the curriculum. Keep project-specific software practice in the repository where the feature, test, or measurement belongs.

## What to keep here

- `experiments/` holds reproducible exercises and their verification, such as a TypeScript example used to check an AI-generated code explanation.
- `skills/` and `templates/` hold reusable assets proven useful in practice.
- `docs/findings/` and `docs/decisions/` hold implementation findings and decisions that help someone understand or reproduce work in this repository.

For a shared example, keep the evidence together and use a separate checkpoint for each track. A regression test can show that the software behaves correctly. A comparison against the source and an edge case can show where a model explanation is accurate or incomplete.

## How to work

1. Choose the active task for the relevant track in the [Learning Record](https://chatgpt.com/space/page_b067ec75dcc88191ad2250f8bbb12627). For practice tied to a real feature, use that feature's repository.
2. State the expected behavior and how you will check it. Run a test, inspect the code, or capture a reproducible observation.
3. Link the commit or test evidence from the [Learning Record](https://chatgpt.com/space/page_b067ec75dcc88191ad2250f8bbb12627). Use the [Engineering Learning Hub](https://chatgpt.com/space/page_6b0e5cc1cad88191ae0eb4abf0cdc10e) for curriculum, learning-task status and assessed competencies, chat for deep dives, and [Engineering Learning Notes](https://zayedsagor.atlassian.net/wiki/spaces/~712020a64643a14b1a4aa9939a4d2b255f3904/pages/4063234/Engineering+Learning+Notes) for durable notes.

Start with focused TypeScript or Python exercises. Plane and old Google Docs records are historical; do not duplicate learning-task tracking. Use the relevant project repository for project issues, tests and implementation decisions. Add agents, harnesses, frameworks, and runtime dependencies when the exercise needs them. Use public-safe examples in this repository. Keep private work material and credentials out of commits.

See [AGENTS.md](AGENTS.md) for contribution guidance and the [learning task template](templates/learning-task.md) for standalone practice.
