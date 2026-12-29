---
trigger: always_on
---

# Quota Minimization, Dual-Provider & Self-Scaling Orchestration

- **Pre-Task Assessment**: Follow the Pre-Invocation Gate header from `orchestrator_hook.py` (do not duplicate it here).
- **Routing**:
  - 1-2 trivial calls: execute directly in parent context.
  - Single or 2-3 independent tasks: `invoke_subagent` (accepts tier aliases `inherit`/`flash_lite`/`flash`/`pro` and exact display names like `Gemini Helium (Medium)`, `Gemini Neon (High)`, `Orchestrator (Neon)`). Reuse live workers via `send_message`; use `define_subagent` for repeated roles; use `schedule` (with `TimerCondition`) instead of polling.
  - Code-driven fan-out/pipelines: `run_workflow` with `parallel`/`pipeline`, JSON `schema`, and `with_budget`.
  - Native `swarm`: STRICT OPT-IN only when `/swarm` was invoked, a skill instructs it, or a swarm is active (never unprompted).
- **Dual Quota Pool Balancing**: Balance Gemini (`Helium`, `Hydrogen`, `Neon`, `Carbon`, `Orchestrator`) and Claude (`Sonnet 5.5`, `Opus 5.5`) pools across long sessions.
- **Coordinator Successor**: On complexity spike, ambiguity, or 2+ failures, escalate to `Orchestrator (Neon)` / `Orchestrator (Carbon)` / `Gemini Neon (High)` / `Claude Opus 5.5` (`inherit`) with a compact handoff payload.
- **Structured Payload Compression**: Use `toon` MCP tools (`convert_to_toon` / `convert_to_json`) for structured JSON payloads.
- **Orchestrator Activation**: For 8+ tool calls, `/goal` or `/plan`, or 3+ independent subtasks, activate `vorchestrator`. Full details: `knowledge/orchestration.md`.
- **Concurrent Subagent Fan-Out for Multi-Target/Package Operations**: For multiple packages, repos, modules, or build targets, dispatch concurrent worker subagents (`invoke_subagent` in parallel waves of <=10). For pacman/paru transactions, subagents run pre-builds/audits/clones concurrently and return prepared targets so the coordinator executes one consolidated `paru -S --needed ...` without hitting `/var/lib/pacman/db.lck`.
- **Local / Hermes Execution Backend**: When routing to local Ollama or Hermes Agent (`hermes`), map tiers as: Scout = `qwen2.5:1.5b` / `qwen2.5-coder:7b` (`codegraph`-only MCP); Worker = `qwen2.5-coder:7b` / `14b` (`toon`-only MCP); Architect = `hermes moa` / `qwen2.5-coder:14b` (full MCP suite).
