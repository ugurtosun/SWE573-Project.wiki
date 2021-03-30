## Git Study Notes
 
### Useful Command List

```git init```
_To make directory a git repository_

```git add <file or directory name>```
_Adds files in the to the staging area for Git. Before a file is available to commit to a repository, the file needs to be added to the Git index (staging area). There are a few different ways to use git add, by adding entire directories, specific files, or all unstaged files._

```git commit -m "Commit message"```
_Record the changes made to the files to a local repository. For easy reference, each commit has a unique ID._

```git status```
_This command returns the current state of the repository. "git status" will return the current working branch. If a file is in the staging area, but not committed, it shows with git status. Or, if there are no changes it’ll return nothing to commit, working directory clean._

```git branch```

_To determine what branch the local repository is on, add a new branch, or delete a branch._

Create a new branch `git branch <branch_name>`

List all remote or local branches `git branch -a`

Delete a branch `git branch -d <branch_name>`

```git checkout <branch_name>```
_To start working in a different branch, use git checkout to switch branches._

Also, ı had opportunity to review my already having Git functions such as;

* git push
* git pull
* git merge
* git remote
* git clone
* git fetch


