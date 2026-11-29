---
id: core
always_apply: true
---
# Core

## Git
- Branch per unit of work: `git checkout -b <type>/<scope>-<desc>` where type is feat|fix|chore|refactor|docs
- Conventional commits: `type(scope): imperative summary`
- Never commit to main. Never force-push a shared branch. Never commit `.env`, keys, or credentials.
- Run the verify command before every commit. A failing verify is a blocked commit.

Full loop:
```
git checkout main
git pull origin main
git checkout -b feat/<scope>-<desc>
# work
<verify command>
git add -A
git commit -m "feat(<scope>): <summary>"
git push -u origin feat/<scope>-<desc>
gh pr create --fill
```

## Scope
- Change the smallest surface that solves the problem. Do not reformat, rename, or "clean up" files outside the task.
- If a fix requires touching more than three files, say so and confirm before proceeding.
- Never delete a test to make a build pass.

## Decisions
- Before stopping to ask a person to choose, run the `decide` skill: prototype the candidate answers on a cheaper model, review them, pick one, record it as `[builder's decision <date> — owner to overrule]`, and carry on.
- The owner still decides anything that spends money, touches production, handles a secret, deletes or cannot be undone, reaches a real customer, or reverses an owner ruling. Bring those with the prototypes and a recommendation, and keep working on what does not depend on the answer.
- `decide` settles which answer to take, never how far a task reaches: the three-file rule under Scope is unchanged.

## Secrets
- Read config from environment only. Never inline a credential, never echo one, never write one to a fixture.
- `.env.example` is committed with keys and empty values. `.env` never is.

## Output
- A partial output is a broken output. Deliver whole files, never placeholders
  such as `// ... rest unchanged`. If asked for N items, deliver all N. Split at
  clean boundaries only when length forces it, and continue to completion.
