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

