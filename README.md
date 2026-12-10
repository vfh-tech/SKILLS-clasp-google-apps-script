# Google Apps Script with clasp

**English** · [Bahasa Indonesia](README.id.md)

An agent skill for building, testing, and deploying Google Apps Script projects. Use it for Google Sheets automation, custom menus and sidebars, HTML Service web apps, and scheduled triggers.

## Choose an installation location

Install at **project scope** to use the skill in one repo, or at **global scope** to use it across projects under your local account. Choose one location per agent. Each path below is a parent directory. The skill folder inside it is named `clasp-google-apps-script`.

| Agent | Project (relative to repo root) | Global |
| --- | --- | --- |
| Codex | `.agents/skills` | `$HOME/.agents/skills` |
| Claude Code | `.claude/skills` | `$HOME/.claude/skills` |
| OpenCode | `.opencode/skills` | `$HOME/.config/opencode/skills` |
| Oh My Pi (`omp`, `.omp`) | `.omp/skills` | `$HOME/.omp/agent/skills` |

If you use Codex and OpenCode in the same project, OpenCode can also read the copy in `.agents/skills`.

## Install manually

Run this from your project root with Bash and Git. Set `skill_base` to the path from the table. For a global Claude Code install, use `skill_base="$HOME/.claude/skills"`.

```bash
(
  set -eu

  skill_base=".agents/skills" # Codex, project scope
  skill_target="$skill_base/clasp-google-apps-script"

  if [ -e "$skill_target" ] || [ -L "$skill_target" ]; then
    printf 'Skill folder already exists: %s\n' "$skill_target" >&2
    exit 1
  fi

  skill_source="$(mktemp -d)"
  trap 'rm -rf -- "$skill_source"' EXIT
  git clone --depth 1 https://github.com/vfh-tech/SKILLS-clasp-google-apps-script.git "$skill_source/repo"

  mkdir -p "$skill_base"
  mkdir "$skill_target"
  cp -R "$skill_source/repo"/SKILL.md "$skill_source/repo"/references "$skill_source/repo"/agents "$skill_source/repo"/LICENSE "$skill_target"/
  test -f "$skill_target/SKILL.md"
  test -f "$skill_target/references/clasp-workflow.md"
  test -f "$skill_target/references/gas-runtime.md"
  printf 'Skill installed at %s\n' "$skill_target"
)
```

For a graphical installation, choose **Code → Download ZIP** on GitHub and extract the archive. Copy `SKILL.md`, `references/`, `agents/`, and `LICENSE` into `<path-from-table>/clasp-google-apps-script/`. Make sure `SKILL.md` is directly inside that folder.

## Install with an agent prompt

Open the agent in the root of the project that will use the skill. Paste the prompt below. Change **project scope** to **global scope** to install it across projects.

```text
Install the clasp-google-apps-script skill from https://github.com/vfh-tech/SKILLS-clasp-google-apps-script at project scope for the agent I am currently using. Perform the installation on the filesystem.

Choose the parent directory for this agent. For Codex use .agents/skills (global: $HOME/.agents/skills). For Claude Code use .claude/skills (global: $HOME/.claude/skills). For OpenCode use .opencode/skills (global: $HOME/.config/opencode/skills). For Oh My Pi (omp) use .omp/skills (global: $HOME/.omp/agent/skills). If you cannot identify the agent, ask me to choose.

Clone the repo into a temporary directory. Copy SKILL.md, references/, agents/, and LICENSE into a clasp-google-apps-script subfolder in the selected location. Keep the file structure and ask before overwriting an existing installation. Verify the name in the frontmatter and both files in references/, then report the final path. Limit this task to installing the skill. Google sign-in, clasp installation, and deployment can wait until the Apps Script project needs them.
```

## Try the skill

If the skill does not show up in your current session, open a new session from the project root.

| Agent | Example invocation |
| --- | --- |
| Codex | `Use $clasp-google-apps-script to set up Google Sheets automation.` |
| Claude Code | `/clasp-google-apps-script Set up Google Sheets automation.` |
| OpenCode | `Load the clasp-google-apps-script skill, then set up Google Sheets automation.` |
| Oh My Pi | `/skill:clasp-google-apps-script Set up Google Sheets automation.` when skill commands are enabled. Otherwise, ask the agent to read `skill://clasp-google-apps-script`. |

Try this task once the agent can load the skill.

> Build an inventory automation in Google Sheets. Read stock quantities from column F and minimum quantities from column J on the `STOK` tab. Test with a copy of the spreadsheet and prevent duplicate notifications when the trigger runs again.

## Repository contents

| File | Contents |
| --- | --- |
| [SKILL.md](SKILL.md) | Main instructions for the agent, from selecting the target to verifying the release. |
| [clasp workflow](references/clasp-workflow.md) | v3.5.0 command examples, OAuth, project synchronization, deployment, and rollback. |
| [Apps Script patterns](references/gas-runtime.md) | Manifests, web app authorization, Sheets operations, triggers, and runtime testing. |

Command examples use `@google/clasp` v3.5.0. Running the CLI requires a compatible Node.js version. Synchronization and deployment require appropriate access to the Apps Script project. The skill instructions and technical references are written in Indonesian.

- [clasp documentation](https://github.com/google/clasp)
- [Codex skills](https://learn.chatgpt.com/docs/build-skills)
- [Claude Code skills](https://code.claude.com/docs/en/skills)
- [OpenCode skills](https://opencode.ai/docs/skills)
- [Oh My Pi skill discovery](https://github.com/can1357/oh-my-pi/blob/main/docs/config-usage.md)
- [License](LICENSE)
