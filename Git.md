## Useful Commands
Ask Git what branches contain a particular commit: `git branch -a --contains 4f08c85ad`

Calculating Ahead / Behind: `git rev-list --left-right dev/dm-stbl...dev/dm/new-features`

"Put everything between `development` and `feature` onto `master`": `git rebase --onto master development feature`

## Tools

* Manage multiple Git repositories: https://github.com/mixu/gr