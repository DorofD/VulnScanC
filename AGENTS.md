# Agent Instructions for VulnScanC

## Project Overview
VulnScanC is a security scanning application consisting of a Python (Flask) backend and a React frontend.

## Project Structure
- `backend/`: Python (Flask) application.
- `frontend/`: React application (Webpack).
- `docker/`: Dockerfiles and Nginx configuration.

## Core Workflow Rules
- **Do not interact with directories and files included in .gitignore**
- **Re-read file before each edit after failure**
- **Make smaller edits**
- **Avoid large exact-match replacements**
- **If edit fails, use surrounding unique anchors**
- **Normalize line endings**

## Response & Reporting Rules (mandatory)

These rules override any task plan, roadmap, or TODO derived from a compacted session summary.

1. **Always answer in text.** Every turn must end with a text response to the user — a turn that ends with only tool calls is a bug. After each completed stage (a batch of reads/searches/edits), write a short text update: what was done, what was found, what is next.
2. **"Stop" means stop.** If the user says "stop", "стоп", "wait", "дай сводку", "пока не надо", or asks a question — immediately stop all tool work and respond with the requested summary/report/answer. Do not continue investigating or fixing.
3. **Answer questions first.** If the user asks a question ("с чем это связано?", "где сводка?", "почему..."), answer it before any further tool use.
4. **Reports and documentation live in the project directory.** Intermediate audit notes, reports, and documentation must be written inside the repository (e.g. `docs/`), never in `/tmp` or the session directory. State the exact path in the response.
5. **Analysis stays analysis.** If the user asked to study/audit/review/report, do not turn it into code changes or a refactoring roadmap. Only make changes the user explicitly requested.
6. **Deliver the artifact.** Never claim a task is done without producing the artifact (the report file or the answer in chat). If something is unfinished, say so explicitly.
7. **Preserve user constraints verbatim.** Language of documentation, output location, "don't touch X", and reporting rules must be followed as stated, not paraphrased away.
8. **No invented next steps.** Do not add roadmap items (refactoring, migrations, new features) that the user did not ask for. If you believe a follow-up is needed, propose it and wait for approval.

## Architecture Overview
The project uses a layered architecture to decouple business logic from external dependencies.

- **Backend**: Follows a layered pattern (Routes $\rightarrow$ Services $\rightarrow$ Adapters/Repositories $\rightarrow$ Database/External APIs).
- **Frontend**: React-based SPA.

## Deep Dive Documentation
For detailed instructions on specific parts of the project, refer to the following:
- [Backend Documentation (backend/AGENTS.md)](./backend/AGENTS.md)
- [Frontend Documentation (frontend/AGENTS.md)](./frontend/AGENTS.md)
