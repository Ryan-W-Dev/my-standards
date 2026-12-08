# my-standards

My personal coding standards and conventions, packaged as a Claude Code plugin so Claude applies them consistently across projects.

Each standard is a skill. Claude loads a skill on its own when the task matches its description, so the conventions are followed without being pasted into every project.

## Skills

| Skill | What it covers | When Claude uses it |
|---|---|---|
| [`api-endpoints`](skills/api-endpoints/SKILL.md) | Where route files live, naming, the error handling pattern, the response shape, and the checklist to clear before committing | When adding routes, handlers, or controllers |

To run a skill directly instead of waiting for Claude to pick it up, type `/my-standards:api-endpoints`.

## Install

This repository is both the plugin and its marketplace. Inside a Claude Code session, one command adds the marketplace and installs the plugin (Claude Code 2.1.275 or later):

```
/plugin install my-standards --marketplace Ryan-W-Dev/my-standards
```

Or as two steps from your shell:

```bash
claude plugin marketplace add Ryan-W-Dev/my-standards
claude plugin install my-standards@my-standards-marketplace
```

## Layout

```
.claude-plugin/
  plugin.json         # plugin manifest: name, description, version, author
  marketplace.json    # marketplace listing that points at this repository
  icon.png            # plugin icon, 512 x 512
skills/
  api-endpoints/
    SKILL.md          # one folder per standard
LICENSE
```

## Adding or changing a standard

1. Create `skills/<skill-name>/SKILL.md`, or edit an existing one.
2. Start the file with front matter holding a `description` that says what the skill covers and when to use it. Claude decides whether to load the skill from that line.
3. Write the conventions in the body.
4. Check the manifests and skills with `claude plugin validate .`
5. Try the working copy in a session with `claude --plugin-dir .`
6. Increase `version` in `.claude-plugin/plugin.json`. Installed copies stay on their cached version until that string changes, so a push without a version change reaches nobody.

## License

Released under the [MIT License](LICENSE).
