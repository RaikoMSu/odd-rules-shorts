# Use one skill in Claude Code or Codex

A repository download is a source copy. It becomes discoverable only after the host can see a folder named `odd-rules-shorts` with its [SKILL.md](../SKILL.md) and sibling `references` directory. Extract the reviewed private archive or copy only these runtime files from your checkout. A GitHub source download may append `-main` to the folder name. Use exactly one wrapper named `odd-rules-shorts`. Inspect the contents and avoid replacing an existing installation without a backup.

| Host | For one project, relative to its root | Personal folder | Explicit invocation |
|---|---|---|---|
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/odd-rules-shorts/SKILL.md` | `~/.claude/skills/odd-rules-shorts/SKILL.md` | `/odd-rules-shorts` |
| [Codex CLI or IDE](https://developers.openai.com/codex/skills/) | `.agents/skills/odd-rules-shorts/SKILL.md` | `~/.agents/skills/odd-rules-shorts/SKILL.md` | Select via `/skills` or mention `$odd-rules-shorts` |

Pick the desired host and one scope. Keep the same folder contents for both hosts. The tilde represents your home directory. Use your file manager or quote paths containing spaces. In PowerShell, `Test-Path -LiteralPath '.agents/skills/odd-rules-shorts/SKILL.md'` checks the project copy from its root. For Claude Code substitute `.claude` for `.agents`. Restart the host in that project if needed. Automatic selection depends on its discovery and matching rules. No change to the host's configuration is required by the skill itself.

**Claude web** is separate. Where available, follow [Claude's upload guide](https://support.claude.com/en/articles/12512180-use-skills-in-claude) with a ZIP containing only the skill folder. Enable it in the account and check its name.

## Smoke tests

Enter these in the host's prompt box, outside a shell.

- `/odd-rules-shorts Plan a Top 5 ranking with a title and tiny ranks only. No generation.` Expect five ordered slots, a tie rule and minimal overlays.
- `$odd-rules-shorts Make a podcast cut plan. Preserve the guest's caveat. No file is attached.` Expect a source request and transcript check. No invented quotation.
- In a separate fresh session, ask naturally for an exact-match checklist with no reference attached. Look for a request for the actual input before any fidelity claim.

If a skill does not appear, inspect the project root, folder nesting, name, permissions and duplicate copies. Use [the routing tests](workflow.md) for more formats. File checks and successful discovery alone do not establish prompt behavior. Keep live results separate from expected behavior.
