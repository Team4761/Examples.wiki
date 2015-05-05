What is a Merge?
========
A merge is Github's attempt to take the master branch and combine it with your new commits.  
A more in-depth explanation is [this](http://git-scm.com/docs/git-merge).  

The Issue
========
After working on your code for a long time, without pulling the newest code, you will find that often you will get an error message like _Merge Failed_ when trying to push to the repository.  
You will find the when a merge succeeds you will have just committed twice (one is your change and the other is a merge) and that is not the proper way to use git.  

The Fix
=======
The way to fix this is to use the command
```
git rebase master
```
or if your have your changes on a different branch
```
git rebase [BRANCH_NAME]
```
  
If you find that you are still getting errors then you will have to add the changes that are causing trouble by hand.