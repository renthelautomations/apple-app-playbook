# Agentic workflow: plans, validation and review

Summarized from Apple Developer's "Agentic coding practice" series: Episode 1 "What has changed?" (https://www.youtube.com/watch?v=bALWYJ15OVM) and Episode 3 "Plans and Validations" (https://www.youtube.com/watch?v=CBJLZCvo0RY), with practical notes from builder videos. Paraphrased.

## How an agent works

An agent is a language model in a loop: it reads the task and context, decides, calls tools (read files, build, test, search), reads the results, and repeats until the task is done. It is a task-completion machine. Your job is to give it the right task, the right context, and fast ways to check its own work.

## Two failure modes to avoid

- **The serpentine path:** vague prompts followed by many small corrections ("move it left… too far… back right"). Fix by stating intent clearly up front, and by giving the agent room to propose ideas where you don't have a strong opinion.
- **Losing touch with the work:** many big changes at once that nobody understands. Fix by keeping each change reviewable, and by reading the resulting code and behavior, not the agent's thinking chatter. Watch tool calls that touch the outside world (network, deletes, publishing).

## Planning

For both a whole feature and a tiny task, answer:

1. **What** are we building, and **what are we not** building?
2. **Why** does it matter? (This tells the agent which trade-offs to make.)
3. **How will we know it's done and correct?** (A test, a preview, a behavior on device.)

Useful techniques:

- Let the agent ask you multiple-choice questions to fill in missing context.
- Use your tool's plan mode for medium-sized work; review the plan line by line before approving.
- Explain with any medium: sketches, screenshots, screen recordings, reference apps.
- Ask open questions about a plan ("why is this the right approach?", "what would break if…?") rather than "you're wrong".
- Split large work: one agent investigates and writes a report, another plans, another implements. Each handoff is a review point.

## Project memory

The agent starts fresh every session. Text in the project is all it knows.

- `AGENTS.md` / `CLAUDE.md`: keep it short (3–5 sentences): what the app is, why it exists, the stack, how to build and test.
- `docs/`: short Markdown files for the plan, design decisions and feature plans. Delete what is no longer true.
- Git history: commit messages that explain *why* also help future agents.

## Validation: catch problems early

Arm the agent with signals that tell it when it has gone off track:

- **Fast feedback from Xcode's tools:** live diagnostics for a file without a full build, running only selected tests, rendering a SwiftUI preview to an image to check UI, and `#Playground` blocks to try an API quickly.
- **Unit tests:** a catalog of expectations. Add them for logic with branches, money, dates and data migrations.
- **Types that prevent wrong states:** for example separate `EncryptedMessage` and `DecryptedMessage` types so unencrypted data can't be sent by mistake. The compiler then catches the error immediately.
- **Swift concurrency:** use structured concurrency and strict concurrency checking so data races are compile errors.
- **Measure performance** with Instruments rather than guessing from code.

## Review

- Aim for changes about the size you'd accept from a colleague in one review.
- Review against the plan: does the code match it, are boundaries respected?
- Ask the agent to explain unfamiliar code in plain language, draw a diagram, or find the relevant Apple documentation. You are accountable for what ships.
- If unrelated fixes piled up, ask the agent to split them into separate commits.

## When it goes wrong

If you're arguing with the agent about the same problem, stop. Ask it to write short notes on what was learned, start a new session with those notes, and re-plan. Use Git to roll back to the last good state.

## Managing cost and context

- Use the most capable model for planning, architecture and hard bugs; a faster, cheaper model for routine edits.
- Long sessions degrade. When the context gets large, summarize the important decisions into `docs/` and start fresh.
