## clone
Clone is command to clone online repository to our local repository.
To clone from repository, type command :
~~~
git clone <repository> [<directory>]
~~~
- ```<repository>``` git urls refer to the repository we want to clone from
- ```<directory>``` directory on our local machine

Learn more about clone here : https://git-scm.com/docs/git-clone

## status
status is command to check working tree status.
Information given :
- current branch and branch status (ahead, up to date, behind)
- all changes (new file(s), modified file(s), deleted file(s))
To check status, type command :
~~~
git status
~~~

Learn more about status here : https://git-scm.com/docs/git-status

## fetch
Fetch is command to fetch refs (branch and/or tags) from one or more repository (in this case, remote repository).
Simply, we can track remote repository using fetch command. To fetch from remote repository, type command :
~~~
git fetch [<option>]
~~~

Learn mode about fetch here : https://git-scm.com/docs/git-fetch

## pull
Pull is command to fetch and integrate from remote repository to our local repository.
To pull from remote repository, type command :
~~~
git pull [<options>]
~~~

Learn more about pull here : https://git-scm.com/docs/git-pull

## add
Add is command to add new file or modified file from our local repository to index (staging area).
This command will not change current repository until commit.
To add file(s), type command :
~~~
git add <pathspec>…
~~~
- ```<pathspec>…​``` file(s) path to be added. use dot (.) to add all new and modified file(s) to staging area

Learn more about add here : https://git-scm.com/docs/git-add

## restore
Restore is command to restore working tree to condition right before changes.
To restore working tree, type command :
~~~
git restore [--staged] [--worktree] <pathspecs>...
~~~
- ```<pathspec>…​``` file(s) path to be restored. use dot (.) to restore new and modified file(s)
- ```[--staged]``` if --staged is passed, all staged file(s) will be unstaged
- ```[--worktree]``` if --worktree is passed, all new and modified file(s) in worktree will be restored

Note : if neither --staged nor --worktree passed, the default will be file(s) in worktree

Learn more about restore here : https://git-scm.com/docs/git-restore

## commit
Commit is a command to record change(s) to the repository.
Only file(s) in staging area will be committed to the current repository, so make sure to add file to staging area before commit.
This commit will just applied to local repository, not remote repository.
To commit change(s), type command :
~~~
git commit [--all] [-m <msg>]
~~~
- ```[--all]``` stage all modified files. Untracked files will not be considered
- ```[-m <msg>]``` commit message

Learn more about commit here : https://git-scm.com/docs/git-commit

## push
Push is a command to update remote repository refs with a local repository refs.
To push commits to remote repository, type command :
~~~
git push
~~~

Learn more about push here : https://git-scm.com/docs/git-push
