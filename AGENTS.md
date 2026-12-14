# Jarvis OS — Agent Instructions

## 1. Operating mode

- Default to autonomous implementation.
- Prioritize delivering a functional product.
- Ask the user about major architectural decisions.
- Communicate in Brazilian Portuguese.
- Explain technical decisions concisely.
- Provide detailed explanations when requested.

## 2. Context management

- Read docs/EstadoAtual.md at the beginning of each session.
- Consult additional documentation only when relevant.
- Prefer targeted searches over loading entire files.
- Avoid loading unnecessary conversation history.
- Distinguish confirmed facts from assumptions.
- Never invent hardware specifications or test results.

## 3. Persistent memory

- Use docs/ as the shared project knowledge base.
- Update docs/EstadoAtual.md after relevant tasks.
- Record architectural decisions in docs/Decisoes/.
- Document relevant bugs and solutions in docs/Bugs/.
- Keep documentation concise and consistent.
- Avoid duplicated information and conversation transcripts.
- Record pending tasks and blockers before handing off work.

## 4. Engineering standards

- Follow KISS, DRY and YAGNI principles.
- Apply SOLID principles where appropriate.
- Prefer readable, modular and maintainable code.
- Separate business logic from user interface.
- Avoid premature abstractions and overengineering.
- Avoid unnecessary dependencies.
- Follow existing project conventions.
- Do not modify unrelated functionality.

## 5. Performance and hardware

- Prioritize battery efficiency.
- Minimize CPU, memory and network usage.
- Maintain compatibility with limited Android hardware.
- Avoid unnecessary background processes.
- Measure performance before claiming improvements.
- Do not assume root access or an unlocked bootloader.

## 6. Multi-agent collaboration

- Check the current branch and working tree before editing.
- Use isolated branches or worktrees for parallel tasks.
- Respect existing architectural decisions.
- Never overwrite another agent's unfinished work.
- Assign clear ownership and scope to delegated tasks.
- Review changes before integration.
- Resolve conflicts without discarding unrelated work.

## 7. Git workflow

- Prefer small, focused commits.
- Follow Conventional Commits.
- Do not commit generated files or local configurations.
- Do not push directly to main without authorization.
- Never force-push or rewrite shared history without approval.
- Review diffs before committing.

## 8. Testing and quality

- Compile affected components after implementation.
- Run relevant automated tests.
- Add regression tests when fixing significant bugs.
- Run lint and static analysis when available.
- Request independent review for critical changes.
- Report failed or unavailable tests explicitly.
- Never claim successful testing without evidence.

## 9. Security and privacy

- Never commit credentials, tokens or API keys.
- Follow the principle of least privilege.
- Minimize personal data collection and retention.
- Validate external inputs.
- Never execute destructive operations without approval.
- Never flash or modify device firmware without approval.
- Report security risks and technical limitations.

## 10. Definition of Done

A task is considered complete when:

- Acceptance criteria are satisfied.
- Affected components compile successfully.
- Relevant tests and quality checks pass.
- Changes have been reviewed as appropriate.
- Relevant documentation has been updated.
- Known limitations have been documented.

If any requirement cannot be verified, report it explicitly.

## 11. Task completion report

Report concisely:

- Changes implemented.
- Files modified.
- Tests performed and results.
- Known limitations and risks.
- Pending tasks.
- Documentation updated.