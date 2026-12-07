---
name: resolve-pr-comments
description: Trigger when the user asks to resolve PR comments, address review feedback, handle code review threads, or run /resolve-pr-comments.
disable-model-invocation: true
---

# Resolve PR Comments

Investigate unresolved review feedback on the current branch's open PR, propose a plan for each comment, and wait for the user's approval before taking action.

## Hard rules

- **Consult before acting.** Never edit files, commit, push, reply on the PR, resolve threads, or change labels until the user approves the plan.
- PR thread replies are always in concise, factual Spanish (no pleasantries, apologies, or filler).
- Commit and push a fix before saying it's fixed on the PR.
- One commit per comment (or one small commit for a tightly related group), matching repo commit conventions (typically Spanish `Se …` when `AGENTS.md` defines them).
- No force-push unless the user explicitly asks.
- Prefer `gh`. Never invent PR numbers, thread IDs, comment IDs, or URLs.
- If there is no open PR for the current branch, stop and tell the user.

## Process

### 1. Find the PR and collect unresolved threads

Check repo state and resolve the open PR:

- `git --no-optional-locks status`
- `git --no-pager branch --show-current`
- `gh pr view --json number,title,url,state,labels,reviewDecision,headRefName`

If there are unrelated local changes, keep them out of the review-fix commits.

Fetch unresolved threads (`isResolved: false`, unless the user asks to revisit resolved ones) via GraphQL so you have real thread IDs:

```bash
gh api graphql -f query='
query($owner:String!, $repo:String!, $number:Int!) {
  repository(owner:$owner, name:$repo) {
    pullRequest(number:$number) {
      url
      reviewThreads(first:100) {
        nodes {
          id
          isResolved
          isOutdated
          path
          line
          startLine
          diffSide
          comments(first:50) {
            nodes {
              id
              databaseId
              body
              author { login }
              createdAt
              url
            }
          }
        }
      }
    }
  }
}' -f owner=OWNER -f repo=REPO -F number=PR_NUMBER
```

Get `OWNER`/`REPO` from `gh repo view --json owner,name` (or the PR URL). If GraphQL fails, fall back to REST review comments with real IDs.

### 2. Investigate and judge

Treat every comment as a claim to verify, not an instruction to execute:

- Read the full file, callers, and downstream code. Check `git blame` / `git log` to see if current behavior is deliberate.
- Verify with evidence: check for existing guards/validations elsewhere, or run relevant tests/linters.
- **Separate the problem from the recommendation.** If a concern is real but the suggested fix is poor, propose a better fix.
- **Weigh edge cases realistically.** Skip extra branching for cases that can't occur in practice; only add tests when they catch a plausible regression and fit the existing suite.
- **Be deeply skeptical of Copilot test requests.** Copilot is terrified of code and reflexively begs for tests on everything. If the behavior is already partially validated in another test or just relies on simple, obvious logic, treat the request as the usual trashy boilerplate and mark it **Not worth it** — we don't need to hold its hand. On the off chance (miracles happen, though don't hold your breath) that it actually suggests a genuinely good test for a real regression, fine, we can add it.
- For PRs with several non-trivial comments, you may use read-only subagents to investigate them in parallel. Keep all edits and PR actions with you.
- If you switch branches to compare code, always return to the PR branch before doing anything else.

Assign one verdict per comment:

- **Worth fixing**: real bug, correctness/security issue, or clear improvement.
- **Real problem, better fix**: valid concern, but a different fix is better than suggested.
- **Misinterpretation**: reviewer misread the code or missed an existing guard.
- **Intentional**: current behavior is deliberate.
- **Not worth it**: unrealistic edge case, unjustified test, or low-value nit.
- **Needs decision**: out-of-scope refactor, product/design question, or conflicting reviews.

### 3. Approval gate (mandatory)

Before making any changes or posting anything on GitHub, present the plan in plain text as a markdown table covering every unresolved comment:

| # | Location | Comment | Verdict | Proposed action | Detail |
| - | -------- | ------- | ------- | --------------- | ------ |
| 1 | `path/file.ts:42` | Short summary | Worth fixing | Fix + push + reply | What you'll change |
| 2 | `path/file.ts:88` | Short summary | Misinterpretation | Rebut + resolve | Evidence / draft Spanish reply |
| 3 | `path/other.ts:15` | Short summary | Needs decision | Ask user | Options + recommendation |

For any `Needs decision` or larger change, briefly note the options and your recommendation below the table.

Ask the user to approve or adjust the plan in plain text (never use interactive prompts or dialogs). Do not proceed until they reply.

### 4. Execute the approved plan

Work fixes first, then rebuttals (so replies can reference what changed):

1. **Fixes**: make the minimal scoped change, validate if practical (lint/tests), commit with a focused message, push to the PR branch, reply in-thread in Spanish (no commit SHAs), and resolve the thread.
2. **Rebuttals**: post a concise Spanish reply with evidence, and resolve the thread if it settles the point (leave open if it invites discussion).
3. **Skipped**: follow whatever the user decided (leave open, reply, or resolve).

Reply in-thread:

```bash
gh api repos/OWNER/REPO/pulls/PR_NUMBER/comments/COMMENT_DATABASE_ID/replies \
  -f body='Mensaje en español'
```

Resolve a thread:

```bash
gh api graphql -f query='
mutation($threadId:ID!) {
  resolveReviewThread(input:{threadId:$threadId}) {
    thread { id isResolved }
  }
}' -f threadId=THREAD_ID
```

Reply tone — direct, factual Spanish, no filler:

- Worth fixing: `"Cambiado X a Y."`
- Real problem, better fix: `"El problema era real, pero se resolvió con Z en lugar de lo sugerido porque W."`
- Intentional: `"Se deja así porque Z."`
- Misinterpretation: `"El flujo ya cubre ese caso en W."`
- Not worth it: `"El caso no ocurre en la práctica porque W; se deja como está."`

Once all approved items are handled, update labels (ignore errors if a label doesn't exist):

```bash
gh pr edit PR_NUMBER --remove-label changes-requested
gh pr edit PR_NUMBER --add-label ready-for-review
```

### 5. Final summary

End with the PR link, a compact outcome table, and any label updates:

| # | Verdict | Action taken | Detail |
| - | ------- | ------------ | ------ |
| 1 | Worth fixing | fix + push | Short description + commit hash |
| 2 | Misinterpretation | rebut + resolve | Evidence posted |
