---
name: executing-plans
description: Use when you have a written implementation plan to execute in a separate session with review checkpoints
---

> **sobaki-factory stage.** The sobaki-factory router runs this file; it is not a standalone skill. `sobaki:<name>` means the stage file `stages/<name>/STAGE.md` in the sobaki-factory skill folder: read it by path. Copied from obra/superpowers 6.1.1 (MIT, see `stages/LICENSE-superpowers`) and adapted. When this stage is done, return to the router (`SKILL.md`).

# Executing Plans

## Overview

Load plan, review critically, execute all tasks, report when complete.

**Announce at start:** "I'm using the executing-plans skill to implement this plan."

**When this stage runs:** the user chose the inline build mode, or the tool has no subagents (the router says so to the user). Work in the worktree the router set up.

## The Process

### Step 1: Load and Review Plan
1. Read plan file
2. Review critically - identify any questions or concerns about the plan
3. If concerns: Raise them with your human partner before starting
4. If no concerns: Create todos for the plan items and proceed

### Step 2: Execute Tasks

For each task:
1. Mark as in_progress
2. Follow each step exactly (plan has bite-sized steps)
3. Run verifications as specified
4. Mark as completed

### Step 3: Complete Development

After all tasks complete and verified:
- Update `status.md`: build done.
- Return to the sobaki-factory router. It runs the verify stage and the stages after it. Do not merge, push or open a PR from here.

## When to Stop and Ask for Help

**STOP executing immediately when:**
- Hit a blocker (missing dependency, test fails, instruction unclear)
- Plan has critical gaps preventing starting
- You don't understand an instruction
- Verification fails repeatedly

**Ask for clarification rather than guessing.**

## When to Revisit Earlier Steps

**Return to Review (Step 1) when:**
- Partner updates the plan based on your feedback
- Fundamental approach needs rethinking

**Don't force through blockers** - stop and ask.

## Remember
- Review plan critically first
- Follow plan steps exactly
- Don't skip verifications
- Reference skills when plan says to
- Stop when blocked, don't guess
- Never start implementation on main/master branch without explicit user consent

## Integration

**Required workflow skills:**
- **sobaki:using-git-worktrees** - Ensures isolated workspace (creates one or verifies existing)
- **sobaki:writing-plans** - Creates the plan this skill executes
- **the sobaki-factory router (it runs the next stage)** - Complete development after all tasks
