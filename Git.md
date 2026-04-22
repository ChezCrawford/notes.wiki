## Useful Commands
Ask Git what branches contain a particular commit: `git branch -a --contains 4f08c85ad`

Calculating Ahead / Behind: `git rev-list --left-right dev/dm-stbl...dev/dm/new-features`

"Put everything between `development` and `feature` onto `master`": `git rebase --onto master development feature`

Delete branches with remote references that no longer exist: `git branch -vv | grep ': gone]' | awk '{print $1}' | xargs git branch -d`

Stash a single file or path of files: `git stash push -m "some message" path/to/file`

Reset a branch to the corresponding remote branch: `git reset --hard @{u}`

Summary of changes: `git diff --stat <commit-ish> <commit-ish>`

Check out a single file from another branch: `git restore --source main -- src/utils/foo.go`

## Tools

* Manage multiple Git repositories: https://github.com/mixu/gr