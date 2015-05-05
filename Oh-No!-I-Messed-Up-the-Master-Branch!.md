Reverting Commits
=================
If you ever find that your or somebody else has messed up the master branch then you can revert their changes.  
  
Reverting changes just means undoing the changes and then pushing them to master.  

The Process
===========
To start run the command
```
git log
```
This will print out every single commit to that repository (scroll with arrow keys).
Next you will want to find the commit that broke master and then copy the long string of numbers and characters.  
After this you can press `q` to exit the log.  
  
Once you have copied the commit address you run the command
```
git revert [COMMIT_ADDRESS]
```
This will make your local repository the same as the repository was when this was committed.  
  
Finally you need to update the master branch with this command
```
git push origin master --force
```