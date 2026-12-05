# Agent team

I will use GitHub Copilot CLI in a Codespace to orchestrate Mona's Project Pulse dashboard team:

- **Orchestrator** — coordinates the specialist agents, breaks the work into phases, delegates tasks, and verifies the integrated result. Target model: **Claude Opus 5.5 (copilot)**. Definition: [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md).
- **Planner** — researches the repository and produces an implementation plan with file assignments, dependencies, edge cases, and validation expectations. It does not write code. Target model: **Claude Opus 5.5 (copilot)**. Definition: [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md).
- **Designer** — owns UI/UX, accessibility, information hierarchy, interaction flow, responsive behavior, and the dashboard's polished visual treatment. Target model: **Gemini 3.7 Flash (copilot)**. Definition: [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md).
- **Coder** — implements the assigned application code and support configuration, keeps behavior deterministic and testable, and validates the result. Target model: **GPT-5.5 (copilot)**. Definition: [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md).
