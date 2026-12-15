# Running sobaki-factory in Antigravity

Antigravity finds installed skills but has no tool that loads one. The skill and stage files speak in actions ("invoke the `grilling` skill", "dispatch a subagent", "create todos"). In Antigravity, do them like this.

Adapted from obra/superpowers `skills/using-superpowers/references/antigravity-tools.md` (MIT, see `../stages/LICENSE-superpowers`).

| Action the files ask for | In Antigravity |
|---|---|
| Invoke a skill (`grilling`, `domain-modeling`, `impeccable`, `frontend-design`) | Read that skill's `SKILL.md` with the file-read tool and follow it. Look in the project's `.agents/skills/<name>/` first, then the user-level skills folder. If it isn't there, it isn't installed: use the fallback the router names. |
| Read a stage (`stages/<name>/STAGE.md`, `sobaki:<name>`) | Same as in any tool: read the file by path, relative to this skill's folder. |
| Dispatch a subagent (prompts that say `general-purpose`) | `invoke_subagent` with `TypeName: "self"` for work that writes code or files, `TypeName: "research"` for read-only work such as a review. Give it the full prompt from the template; it doesn't see this conversation. |
| Choose a model for a subagent (subagent-driven development, "Model Selection") | Skip it: `invoke_subagent` has no model choice. Every subagent runs on the session's model. |
| Create todos / mark a task complete | A **task artifact**: `write_to_file` with `IsArtifact: true` and `ArtifactMetadata.ArtifactType: "task"`, a markdown checklist, edited with `replace_file_content` as steps finish. Not `manage_task`: that manages background processes. |
| Use a native worktree tool (`EnterWorktree` and similar) | There is none: use the `git worktree` fallback in `stages/using-git-worktrees/STAGE.md`. |
| Ask the user a question at a gate | Ask in chat and stop until they answer. |

## Task tracking

At the start of each stage with several steps, create the task artifact with every step. Mark each step done (`- [x]`) as you finish it, and update the list if the plan changes. In long sessions, read it again before each step. `status.md` in the feature folder stays the record across sessions; the task artifact only tracks the current session.
