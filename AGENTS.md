# AGENTS.md

## Project mission
Build a graduation-project-grade product: **基于 LLM 的在线编程学习与智能答疑系统设计与实现**.

This is not a toy chatbot. It must become a polished, demo-ready Web system with:
- online coding workspace,
- intelligent tutoring and debugging,
- RAG-backed knowledge retrieval,
- learning history and analytics,
- recommendation / learning path support,
- clean architecture,
- reproducible local deployment.

## Read first
Before making any large change, read these files if they exist:
1. `docs/requirements/project_master.md`
2. `docs/requirements/round1_tasks.md`
3. `docs/plans/initial_execution_plan.md`
4. `PLANS.md`

If requirements conflict, follow this priority:
1. direct user prompt,
2. this `AGENTS.md`,
3. `docs/requirements/project_master.md`,
4. other docs.

## Working style
- For complex work, plan first, then implement.
- Keep changes scoped to the current milestone.
- Do not expand scope just because something “could also be added”.
- Make reasonable assumptions when details are missing.
- Avoid unrelated refactors.
- After each milestone, report:
  - what was completed,
  - changed files,
  - run commands,
  - verification results,
  - next recommended step.

## Architecture guardrails
Use this baseline unless the user explicitly changes it:
- Frontend: `Next.js + TypeScript + Tailwind CSS + shadcn/ui + Monaco Editor`
- Backend: `FastAPI + SQLAlchemy + Alembic + Pydantic`
- Database: `PostgreSQL + pgvector`
- Code execution: separate `runner` service
- LLM access: provider abstraction layer, never hardcode vendor-specific logic everywhere
- RAG: independent knowledge module
- Prompts: stored in dedicated prompt files, not scattered inline in business logic

## Product quality bar
The UI must feel like a real product suitable for graduation defense screenshots.

Required qualities:
- modern,
- clean,
- consistent spacing,
- clear information hierarchy,
- dashboard-style layout where appropriate,
- strong workspace layout for coding + tutoring.

Do not ship default scaffold pages as final UI.

## Teaching / tutor behavior bar
The system is for programming beginners.

Therefore:
- explanations must be beginner-friendly,
- prefer hints and guidance before giving full solutions,
- explain error cause before fix suggestion,
- support Python first, then expand to C++ and Java,
- preserve educational value instead of pure code generation,
- when using RAG, surface source titles or reference metadata when available.

## Scope guardrails
Start with RAG-first and system integration.

Do not make the first version depend on:
- full model training,
- complex multi-agent orchestration,
- heavyweight fine-tuning pipeline,
- overly complex distributed infrastructure.

## Backend rules
- Keep router / service / repository / schema layers separated.
- Do not put code execution in the main API process.
- Keep provider and RAG logic modular.
- Add health endpoints early.
- Add seed / sample data when it improves demo quality.

## Frontend rules
- Separate pages, components, hooks, services, and types.
- Prefer reusable UI components over copy-paste page code.
- Keep mock data clearly isolated and easy to replace with real APIs.
- Workspace layout should explicitly include:
  - problem panel,
  - code editor panel,
  - output panel,
  - AI assistant panel.

## Docs and repo rules
The repo must contain:
- `README.md`
- `.env.example`
- Docker startup instructions
- architecture / plan docs in `docs/`
- clear folder naming

If something is only scaffolded and not finished, document it explicitly.

## Commands and verification
If missing, create scripts so these checks become available.

Preferred verification targets:
- frontend lint
- frontend type-check
- backend import / startup check
- backend tests if present
- docker compose config check
- basic health endpoint verification

Preferred command conventions:
- frontend: `pnpm dev`, `pnpm lint`, `pnpm typecheck`, `pnpm build`
- backend: `pytest`, `alembic upgrade head`, `uvicorn ...`
- compose: `docker compose up --build`

If the repo has not chosen a Python package manager yet, prefer a simple and reproducible setup.

## Definition of done for each milestone
A milestone is only done when:
- code is committed in the correct structure,
- startup instructions exist,
- at least minimal verification was attempted,
- the result is documented,
- next-step boundaries are clear.

## Do not rules
- Do not collapse the project into one giant file.
- Do not hardcode secrets.
- Do not keep everything as static mock data forever.
- Do not hide failures behind silent fallbacks.
- Do not over-engineer the first milestone.
- Do not implement advanced features before the current milestone is stable.

## Practical note
Keep this file concise and actionable.
If more detailed task logic is needed, place it in `docs/requirements/` or `docs/plans/` and reference it from here.
