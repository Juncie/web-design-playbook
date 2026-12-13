# Use the playbook with a coding agent

Keep one local copy separate from client repositories. Work from the client project. The agent needs read access to the playbook and the permissions appropriate to the current project. A sibling folder alone does not give a tool access.

## Start immediately

Clone once from a directory where you keep reference material.

```sh
git clone https://github.com/Juncie/web-design-playbook.git
```

Open the target project. Replace PLAYBOOK_PATH with the local absolute path to the clone. Send one of these prompts.

**New project**

> Read PLAYBOOK_PATH/STARTHERE.md once. Run the interactive walkthrough here. I want a guided start. Show references before substantial design work and recommend the stack last.

**Short path**

> Read PLAYBOOK_PATH/STARTHERE.md. Autopilot for planning. We need a website for a local workshop that turns repair photos into qualified inquiries. Fill in reversible decisions and show me the brief before implementation.

**Resume**

> Read PLAYBOOK_PATH/STARTHERE.md and our project brief. Resume the next task. Skip settled questions. Check only the relevant sections and identify any changed assumptions.

## Optional persistent setup

Use one pointer per tool. Keep absolute paths in personal settings or untracked local instructions. Merge carefully with existing instructions. Avoid copying playbook modules into client repos. For shared projects where developers have different paths, use the direct prompt above.

| Tool | Where the pointer can go | Check |
| --- | --- | --- |
| [Codex](https://developers.openai.com/codex/guides/agents-md/) | A local project AGENTS.md if appropriate, or scoped personal instructions | Start a new session in the target folder. Confirm the applicable instructions and playbook path. |
| [Claude Code](https://code.claude.com/docs/en/memory) | A local CLAUDE.local.md or a project CLAUDE.md without private paths | Check loaded memory with /memory. Confirm the agent can read the external file. |
| [Cursor](https://cursor.com/docs/context/rules) | A scoped project rule in .cursor/rules or a supported AGENTS.md | Check the active rules in the client. If using the AGENTS.md pointer already, avoid adding a duplicate. |

For Codex and Claude Code, adapt this small block. If placed in personal instructions, name the exact projects it applies to.

```md
For web projects that use my design playbook, read PLAYBOOK_PATH/STARTHERE.md once.
Work in the target project. Use its brief and only the relevant playbook sections.
If the path is inaccessible, tell me before relying on those rules.
```

For a Cursor project rule, save the following as a local `.cursor/rules/design-playbook.mdc` in a project that uses the playbook. Replace PLAYBOOK_PATH. Use a personal rule or direct prompt instead if a local file could be committed accidentally.

```md
---
description: Load the web design playbook index for this project
alwaysApply: true
---
Read PLAYBOOK_PATH/STARTHERE.md once. Work in this project.
Follow its existing brief and load only the sections needed for this task.
Report an unreadable path.
```

## Verify the setup

In a fresh session ask “Which file guided your choice, which module covers a phone paste bug, and what would you check? Do not edit anything.”

Expect the project instructions, the [startup index](../STARTHERE.md) and [phone guidance](../principles/forms.md#phone). Look for paste, excess digits and correction behavior. If an agent invents a path, begins new-project discovery in an established app or reads the learning guide, check access and remove conflicting pointers. Fall back to explicitly attaching the index and relevant module when external folders are inaccessible.

## Keep context small across sessions

Record the revision used in the project brief. Review updates before adopting them mid-project. Preserve consequential decisions, exceptions, evidence and next actions. Drop transcripts, repeated tool output and obsolete proposals. A large design task can move from references to implementation to review without loading every skill at kickoff.

Keep the task index flat while it stays easy to scan. If unrelated entries begin to crowd out useful context or routing tests show frequent misses, group related guides and rerun the tests before adding another level.
