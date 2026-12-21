# claude-review

Shared Claude PR reviewer for my repositories, running on my Claude subscription
(not the API).

- `.github/workflows/review.yml`: the reusable workflow. Prompt, model and tool
  rules live here, so a change here applies to every repo at once.
- `templates/claude-review.yml`: the 20-line caller each repo copies to
  `.github/workflows/claude-review.yml`.

## When it runs

- Once when a PR opens, is reopened, or leaves draft. Not on every push, to keep
  subscription usage low.
- Again whenever someone with write access comments `@claude review` on the PR.

It posts inline comments for real defects (bugs, security, data loss) and one
summary comment starting with `Claude review:`. Default model:
`claude-opus-5-6` at `medium` effort. A caller can override either with the
`model` and `effort` inputs.

## Adding a repository

1. The Claude GitHub app is installed on all repositories
   (https://github.com/apps/claude).
2. Copy `templates/claude-review.yml` to `.github/workflows/claude-review.yml`.
3. Set the secret: `gh secret set CLAUDE_CODE_OAUTH_TOKEN --repo <owner>/<repo>`,
   with the token from `claude setup-token`.

When the token expires, run `claude setup-token` again and update the secret in
every repository that has the caller.

This repository's Actions access is set to "Accessible from repositories owned
by the user" so private repositories can call the workflow.
