# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate the work of this
custom agent team for Mona's Project Pulse dashboard:

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| **Orchestrator** | Claude Opus 5.5 (copilot) | Coordinates the specialists, assigns file scopes, manages dependencies and phases, and verifies the integrated result. | `.github/agents/orchestrator.agent.md` |
| **Planner** | Claude Opus 5.5 (copilot) | Researches the repository and produces an implementation plan with steps, file assignments, dependencies, risks, edge cases, and validation expectations. | `.github/agents/planner.agent.md` |
| **Coder** | GPT-5.5 (copilot) | Implements application logic and assigned support files, follows repository patterns, and validates changes. | `.github/agents/coder.agent.md` |
| **Designer** | Gemini 3.7 Flash (copilot) | Shapes the dashboard's user experience, visual hierarchy, accessibility, responsive behavior, and styling. | `.github/agents/designer.agent.md` |

The Orchestrator starts with the Planner's research, then assigns scoped work to
the Designer and Coder in coordinated phases. The team avoids overlapping file
scopes when parallelizing. Agents do not stage, commit, or push changes; I
control Git operations through Copilot CLI prompts.
