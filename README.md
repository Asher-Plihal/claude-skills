# claude-skills

A small library of custom [Claude Code](https://claude.com/claude-code) skills — each one packages a procedure so an agent follows it the same way every time, instead of the process getting re-explained in every session.

## Skills

| Skill | What it does |
|---|---|
| `handoff` | Prepares a complete context handoff — commits in-progress work, updates progress/memory files, writes a `HANDOFF.md`, and produces a ready-to-paste prompt — so work can continue in a fresh chat with no information loss. |
| `repo-hygiene` | Cleans up a codebase's file and folder structure (domain folders instead of junk-drawer `/utils`/`/helpers`, explicit naming, dead code removed) without changing behavior — a gardener, not a renovator. |
| `server-security` | Audits a production server's security posture in three phases: a read-only check against an expected-state baseline, a severity-ranked report, then approval-gated fixes. |

## Install

​```bash
git clone https://github.com/Asher-Plihal/claude-skills.git
# copy the skill folders into your skills directory:
cp -r claude-skills/handoff claude-skills/repo-hygiene claude-skills/server-security ~/.claude/skills/
​```

## Use

Inside a Claude Code session, invoke a skill by name (e.g. `/handoff`) or let Claude trigger it automatically when the task matches the skill's description.
