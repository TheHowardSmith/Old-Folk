## Working alongside other Claude sessions

Two Claude accounts work on this repo, so check before starting:

- List open pull requests and recent branches (`gh pr list`, or `gh api repos/TheHowardSmith/Old-Folk/pulls` where `gh pr` is unavailable, and `git branch -r`). If one already covers this task or touches the same files, stop and ask Miro instead of starting.
- Claim the work: on your first commit, push a branch named `claude/<topic>` and open a draft pull request that says what the task is, with "Closes #N" when there is an issue.
- Keep pull requests small, and rebase on `main` before marking one ready.
