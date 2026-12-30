# jstack

A very particular set of skills. For agents.

## Skills

| Skill | What it does |
|---|---|
| [`pr-screenshots`](skills/pr-screenshots/SKILL.md) | Embeds images, videos, and files in a GitHub PR, issue, or comment. |

## Install

Symlink a skill, so edits land in this repo:

```bash
ln -s "$PWD/skills/<name>" ~/.claude/skills/<name>
```

## Requirements

`pr-screenshots` needs an authenticated [GitHub CLI](https://cli.github.com), version 2.99.0 or later. The [`gh-image`](https://github.com/drogers0/gh-image) extension is optional: it covers files that are not images or videos, and repos you can't push to.

## License

[MIT](LICENSE)
