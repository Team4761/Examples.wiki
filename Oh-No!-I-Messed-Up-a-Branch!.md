Reverting Commits
=================
If you ever find that your or somebody else has messed up a branch then you can revert their changes.  
  
Reverting changes just means undoing the changes and then pushing them to master.  

The Process
-----------
To start run the command
```
git log
```
This will print out every single commit to that branch in the repository (scroll with arrow keys).
Next you will want to find the commit that broke everything and then copy the long string of numbers and characters.  
After this you can press `q` to exit the log.  
  
Once you have copied the commit address you run the command
```
git revert [COMMIT_ADDRESS]
```
This will make your local repository the same as the remote repository was when this was committed.  
  
Finally you need to update the branch with this command
```
git push origin [BRANCH] --force
```
Keep in mind that forcing a push will cause issues for anyone who has pulled from that branch since the faulty commit was pushed, so use it sparingly. They will need to all revert the changes on their local git repositories or pull the entire repo all over again.

Someone may also force a push on their end after you and overwrite your changes, breaking everything once again. Make sure to let everyone know that you will be forcing a push before you go ahead with it.