# MeetFlow AI — Codex Evidence Pack

**Build with Codex Challenge · Evidence recorded 13 December 2026**

MeetFlow AI turns meeting transcripts into structured decisions and action items. The Streamlit app uses Gemini with a deterministic demo fallback, stores meeting records and decision history in SQLite, checks new decisions against prior meetings, and routes action items through human approval before execution tracking.

The repository artifacts below show what the project contains. The Codex session that produced this pack verifies **Understand**, **Review** (source walkthrough), and **Document**. Historical use of Codex for the other stages remains unverified.

## Eight-stage lifecycle

| Stage | Project artifact or outcome | Codex evidence |
| --- | --- | --- |
| Understand | Traced `ingest_and_process_meeting` from historical decision lookup through transcript extraction, persistence, pending tasks, and conflict detection. [Meeting service](meetflow/services/meeting_service.py) · [App entry point](app.py) | In this session, Codex mapped the source and summarized the workflow. |
| Plan | The architecture describes transcript ingestion, structured extraction, memory, conflict detection, human approval, and execution tracking. [Architecture diagram](README.md#-system-architecture) | Original Codex planning session or design decision record pending. |
| Build | The MVP commit records the implementation. The extraction module and task service show the Gemini/demo path and approval/status operations. [MVP commit](https://github.com/TamizhselvanV5346/MeetFlow-AI/commit/0cf95188ce1991c500ac42e048c465668ee7307f) · [Extraction](meetflow/ai/extraction.py) · [Task service](meetflow/services/task_service.py) | Codex implementation prompt and associated diff pending. |
| Test | The repository contains tests for structured extraction, SQLite persistence, and a conflict between two meetings. The README reports passing runs. [Extraction tests](tests/test_extraction.py) · [Persistence test](tests/test_memory.py) · [Conflict test](tests/test_conflicts.py) | Codex inspected the test source for this pack. Test execution and earlier Codex-assisted testing remain unverified. |
| Review | The ingestion service records new decisions before invoking conflict analysis and passes in a snapshot of earlier decisions. This ordering is worth checking against the intended conflict resolution behavior. [Ingestion flow](meetflow/services/meeting_service.py) · [Resolution service](meetflow/services/conflict_service.py) | Codex observed this in the source walkthrough. A formal PR review or follow-up finding is unverified. |
| Document | The README documents setup and the demo. This evidence pack links project artifacts to the available Codex evidence. [Project README](README.md) | In this session, Codex drafted this pack from source and commit history. Earlier README authorship is unverified. |
| Ship | The MVP is available in the public repository. [Main branch](https://github.com/TamizhselvanV5346/MeetFlow-AI/tree/main) · [Commit history](https://github.com/TamizhselvanV5346/MeetFlow-AI/commits/main/) | Codex-assisted release or deployment evidence pending. |
| Automate | The Dev Container config installs dependencies, starts Streamlit on attach, and forwards port 8501. The inspected revision contains no checked-in GitHub Actions workflows. [Dev Container config](.devcontainer/devcontainer.json) · [Dev Container commit](https://github.com/TamizhselvanV5346/MeetFlow-AI/commit/a8bb12461a3befba7ae517306f2abbc83a0ea5ef) | Codex involvement in setup automation is unverified. A workflow run or setup log with its Codex session would establish it. |

## Codex capabilities and models

- **Confirmed interface** · Codex desktop app. This session used repository inspection, Git history, and Markdown authoring to produce the evidence pack.
- **Codex model** · Exact model ID unverified. Add it from a session capture or configuration record.
- **Other Codex capabilities** · CLI, IDE extension, cloud tasks, `@codex review`, project instructions, skills, and GitHub Actions usage remain unverified for MeetFlow AI.
- **Application model** · Gemini powers live meeting extraction. The app uses a deterministic fallback when live extraction is unavailable. [Configuration](meetflow/config.py) · [Extraction code](meetflow/ai/extraction.py)

## Session artifacts to attach

- A shareable Codex chat link or a redacted screenshot of the request to inspect the public MeetFlow AI repository and create this evidence pack. Include the model label if displayed.
- Any earlier planning or implementation prompts with the resulting commit or diff, a test log, and a review comment with its outcome.
- Any release, deployment, or automation run linked to the Codex prompt that helped produce it.

Repository snapshot reviewed: [`a8bb124`](https://github.com/TamizhselvanV5346/MeetFlow-AI/tree/a8bb12461a3befba7ae517306f2abbc83a0ea5ef).
