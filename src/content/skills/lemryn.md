---
name: lemryn
title: Lemryn
description: Review Lean 4 proofs against an earlier commit and trace changes to theorem statements, assumptions and dependencies.
source: community
author: Eric Angeles
githubUrl: https://github.com/erangeles/lemryn-action
docsUrl: https://docs.lemryn.com/guides/quickstart
category: development
tags:
  - lean4
  - theorem-proving
  - code-review
roles:
  - developer
featured: false
popular: false
isOfficial: false
installCommand: |
  git clone --depth 1 --branch v0.6.18 https://github.com/erangeles/lemryn-action.git
  mkdir -p ~/.qoder/skills
  cp -R lemryn-action/skills/lemryn ~/.qoder/skills/
date: 2026-12-14
---

## Use cases

- Check whether a proof edit changed the original theorem or relied on a helper containing `sorry`.
- Ask an agent to find an unfinished theorem, preserve the baseline commit and explain any remaining proof obligations.

## Example

Try the static examples without a Lean project.

```bash
npx --yes github:erangeles/lemryn-action#v0.6.18 demo
```

In a Lean Git checkout, ask “Use Lemryn to review my uncommitted proof against HEAD. Explain changed assumptions before editing anything.”

## Notes

Requires Git, Node.js 20 or later and npm. The first CLI run downloads code from GitHub. Static checks run locally by default. Only authorize Lean and Lake checks in trusted projects because builds can execute project code. Review the sync preview before opting in to sharing.
