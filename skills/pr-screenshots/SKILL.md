---
name: pr-screenshots
description: Embed images, videos, or files in a GitHub pull request, issue, or comment. Must always apply when asked to open or update a PR with screenshots, or to attach an image, video, or file to a PR, issue, or comment.
---

1. Prefer screenshots the project already produces over driving a browser. Capture any "before" from the base branch.
2. Look at every image before uploading: right state, no customer data. An upload is hard to undo.
3. Follow the repo's own PR flow and template; this skill only fills in the images. Show a change as a before/after table, and caption anything new with its state.
4. Reference local files in the body, `![Empty state](./after.png)`, and attach each one: `gh pr create --body-file body.md --attach ./before.png --attach ./after.png`. `gh pr edit`, `gh pr comment` and `gh issue` take `--attach` too. On an existing PR, start from its current body, since `--body-file` replaces all of it. Paths in `<img>` tags are not rewritten.
5. For other file types, or a repo you can't push to, use `gh image <file>` and paste its output as is. If it is missing, ask the user to install `drogers0/gh-image`; never install it yourself.
6. Check that the posted body has no local paths left.
7. If an upload fails, report it and stop. Never commit the files or use another host instead.
