[https://www.syncfusion.com/blogs/post/top-10-git-commands-every-developer-should-know.aspx](https://www.syncfusion.com/blogs/post/top-10-git-commands-every-developer-should-know.aspx)


Create a New Git Branch
git branch <new_branch_name>

This doesn’t automatically switch to that branch. To [switch Git branches](https://phoenixnap.com/kb/git-switch-branch), enter the following command:
git checkout <new_branch_name>

Create New Git Branch From Current Branch
git checkout -b <new_branch_name>

Create New Git Branch From a Different Branch
git checkout -b <new_branch_name> <specific_different_branch>

Create a Branch from a Commit
Find the hash key for a specific commit:
git log

![image](https://user-images.githubusercontent.com/82946164/229705167-b5ea2f69-b9a5-4184-8516-757e5dca4386.png)

Create a branch from an older commit:
git branch <new_branch_name> 6009fc
![image](https://user-images.githubusercontent.com/82946164/229705466-a4defc78-1115-4952-9808-46e596cb5643.png)

Create a Branch from a Tag: 
git branch <new_branch_name> <tag_name>

To switch to this branch:
git checkout <new_branch_from_tag>

Create a Branch Using Detached HEAD State
Detached HEAD state happens when you check out a commit that’s not formally part of a branch.
To test, use git log to get the hash of a commit, then enter:
git checkout 6009fc

You are in 'detached HEAD' state. You can look around, make experimental
changes and commit them, and you can discard any commits you make in this
state without impacting any branches by performing another checkout.

To save any changes, stage it and then enter the following:
git commit -m "test_case"
git branch <test_case>
git checkout <test_case>
To add the changes into the master, use the following:
git checkout master
git merge <test_case>

Create a Branch from a Remote Branch
git branch --track <new_branch> origin/<remote_branch>

Alternatively, use the git checkout command to keep the original remote branch name:
git checkout --track origin/<remote_branch>

Create a Branch in a Remote Repository
Use the git push command to create a new branch in a remote repository based on a local branch:
git push -u origin <local_branch>
The command automatically creates the branch in a remote repository. The -u option ensures a tracking connection.

---------------------------
Tracking Branches
https://stackoverflow.com/questions/4693588/what-is-a-tracking-branch

Checking out a local branch from a remote branch automatically creates what is called a tracking branch. Tracking branches are local branches that have a direct relationship to a remote branch. If you’re on a tracking branch and type git push, Git automatically knows which server and branch to push to. Also, running git pull while on one of these branches fetches all the remote references and then automatically merges in the corresponding remote branch.

When you clone a repository, it generally automatically creates a master branch that tracks origin/master. That’s why git push and git pull work out of the box with no other arguments. However, you can set up other tracking branches if you wish — ones that don’t track branches on origin and don’t track the master branch. The simple case is the example you just saw, running git checkout -b [branch] [remotename]/[branch]. If you have Git version 1.6.2 or later, you can also use the --track shorthand:

$ git checkout --track origin/serverfix
Branch serverfix set up to track remote branch refs/remotes/origin/serverfix.
Switched to a new branch "serverfix"
To set up a local branch with a different name than the remote branch, you can easily use the first version with a different local branch name:

$ git checkout -b sf origin/serverfix
Branch sf set up to track remote branch refs/remotes/origin/serverfix.
Switched to a new branch "sf"
Now, your local branch sf will automatically push to and pull from origin/serverfix.

BONUS: extra git status info

With a tracking branch, git status will tell you how far behind your tracking branch you are - useful to remind you that you haven't pushed your changes yet! It looks like this:

$ git status
On branch master
Your branch is ahead of 'origin/master' by 1 commit.
  (use "git push" to publish your local commits)
or

$ git status
On branch dev
Your branch and 'origin/dev' have diverged,
and have 3 and 1 different commits each, respectively.
  (use "git pull" to merge the remote branch into yours)

