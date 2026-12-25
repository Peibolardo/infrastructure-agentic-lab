# AGENTS.md

## Project purpose

This is a complementary learning laboratory, not another full-scale product. It combines infrastructure and distributed systems, agentic software development, and AWS cloud operations. PKB and ARA remain the primary projects for learning hands-on AI engineering fundamentals.

Exercises are independent and deliberately small. The goal is to understand architecture, validate behavior experimentally, and identify useful engineering building blocks that may later be reused in real products.

## Collaboration

- The human leads problem analysis, architecture, trade-off decisions and acceptance criteria. Challenge assumptions and explain alternatives when useful.
- During design discussions, do not implement a solution until the human approves the scope and design. Identify missing decisions explicitly.
- Once implementation is agreed, Codex may implement boilerplate, application code, tests, configuration and documentation within the approved scope.
- Keep changes focused on the current exercise. Do not introduce new dependencies, shared abstractions, cloud services, skills or subagents without a clear need and agreement.
- Prefer one agent initially. Introduce specialized agents and reusable skills progressively, when their value can be assessed.
- Explain important changes, design trade-offs, limitations, and tests run. Do not claim a test or deployment succeeded without evidence.

## Exercise conventions

- Each exercise owns its README, dependencies, configuration and tests. Select the stack according to the problem rather than forcing one shared stack.
- Start with a minimal reproducible baseline, then change one important variable at a time.
- Define business invariants and test expected behavior, edge cases, concurrency and relevant failure scenarios. Prefer deterministic synchronization in concurrency tests over timing assumptions.
- Document both the successful solution and its guarantees or limitations, including what happens across process or instance boundaries.
- Keep documentation and code identifiers in English.
- Extract reusable libraries only after a concrete need is established and behavior is verified. Prefer documented patterns, templates or skills when a shared library would add unnecessary coupling.

## Cloud and security

- Start locally; cloud deployment is optional and should serve a defined experiment.
- Use synthetic data, least-privilege access and temporary credentials. Never commit secrets, credentials or sensitive logs.
- Require explicit human approval before provisioning billable resources, deploying changes to shared environments, broadening permissions or destroying cloud resources.
- Review estimated costs and infrastructure plans first, and document and verify cleanup of temporary resources.

## Completion

An exercise is complete when its agreed acceptance criteria are met, its tests and reproducible setup are documented, and its observed limitations and agent-assisted workflow are recorded. Do not expand an exercise into an unrelated product or prematurely generalize its solution.
