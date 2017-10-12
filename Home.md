# GIT Cheats


## Clone repository:

git clone https://github.com/uchandra/git-command.git To get to fetch new/recent repository

## // Update latest code from Gir repository
git pull origin master

## To check status of latest changed of worked file

git status

## To show difference of the changes in repository

git diff
git diff path/to/file(s)

## To add files to next commit

git add path/to/file(s)

## To commit changes (added before):

git commit -m "commit message"

To commit changes and automatically add modified files (doesn't add new files):

## git commit -am "message"

## To push commits from local repo to github (local master branch to remote master branch):

git push origin master

## Change commit message of the last commit:

git commit --amend

## Revert changes from last commit (doesn't remove the commit, safe when commit already pushed)

git revert HEAD

## Remove last commit from history (don't do it if commit was already pushed):

git reset --soft HEAD~1

Where --soft means you want to keep changed files in workspace. Using `--hard' option will drop your changes.

To edit some past commits (change messages, amend, merge to single commit - again, don't do it for pushed changes):

git rebase -i HEAD~5
Where ~5 is the number of commits in the past you want to change.
