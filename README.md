# .github

Default issue templates for every repo in [kubernetes-learning-platform](https://github.com/kubernetes-learning-platform/docs), a live Kubernetes lab with an optional AI helper. GitHub uses the templates in `.github/ISSUE_TEMPLATE/` for every repo in the organization that has no `ISSUE_TEMPLATE` folder of its own, private ones included. This repo has to be public for that to work.

| Template | For |
|---|---|
| Task | Planned work: a one-line description, a "Done when" checklist and a `Branch:` line, the format every issue uses |
| Bug | Something broken: what happens, the steps, and a `fix/` branch, with the `fix` label |

The labels the templates use come from `platform`'s `scripts/labels.json`. Blank issues stay allowed, so issues written with `gh issue create` are unaffected.

Changes go straight to `main`, like the `docs` repo: Conventional Commits, one line, no body.

## License

[MIT](LICENSE)
