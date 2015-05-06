Setup
=====
To get this project, and future projects, in Eclipse do the following these instructions assume you have [Eclipse](http://www.eclipse.org/) along with the [FRC plugins](http://wpilib.screenstepslive.com/s/4485/m/13809/l/145002-installing-eclipse-c-java) and [EGit](http://www.eclipse.org/egit/).

The "Clean" Method
------------------
This method is the "clean" method, meaning that it doesn't involve any hacks or workarounds. This is the easier of the two and doesn't require the git command line client, but it produces a less fully-featured end product. With this you will not get Javadocs, code-correction, or the ability to build and deploy code. You will need to commit from your computer and then pull on a computer which is connected to the robot and is configured with the "dirty" method.

1. **Get the Clone URL** In order to get the project we need to download it from github and we do so by getting a URL. The URL for this repository is given on GitHub (the white box that says `HTTPS clone URL`) this needs to copied to our clipboard.  

2. **Clone the Project** Now we need to clone the project to our hard disk. In Eclipse go to `File > Import` then in the window select the `Git` folder, and then `Project from Git`. Now select `Clone URI`. In the box for a URI paste the URL we copied in the previous step.  

3. **After that, branches and wizards** Select the `master` branch (or the branch that you should be working on). Hit Next, and select a place for your project to be saved to. Hit Next, and *most importantly*, please, check the box next to `Import as general project` for your wizard (this might be subject to change depending upon if the IDE-independence philosophy is kept.) hit Next, choose a good project name for yourself, and hit Finish. You are all set! :octocat:

The "Dirty" Method
------------------
With this method you will get a project in Eclipse that is recognized as a Robot Java project. You will get a project on your computer that is the same as one that you created with `File > New > Project... > FRC Robot Projects` but has full git functionality. This method requires the [git command line client](https://help.github.com/articles/set-up-git/#platform-all) **as well as EGit**

1. **Create a new Robot Project in Eclipse.** Pick the project format of your choice in the `File > New > Project... > FRC Robot Projects` menu. Simple Robot is reccomended for small projects, while Command-Based is recommended for medium-large projects.

2. **Clone the repository in a separate directory.** In a folder not attached to Eclipse, clone the repository. Use the command `git clone <CLONE URL>`, replacing <CLONE URL> with the projects actual clone URL. You can get the clone URL by following the instructions in step one of the "clean" method.

3. **Merge the two folders together.** Copy all the files in your "clone" folder to your clip board, and paste them into the folder of your Eclipse project. Make sure to grab hidden files and folders as well. **Important: Triple check that you got the hidden ".git/" folder from your clone folder. Nothing else will work if you don't!** Make sure to click "yes" if your file manager asks you if you wish to merge folders or overwrite files with later versions.

4. **Remove the clone folder.** After you copy everything over, you have no need for it.

5. **Clean your Eclipse folder (1 of 2).** Go into your project folder that is tied to Eclipse and run `git clean -n -d`. This will do a dry run of cleaning your folder of stuff Eclipse made that is not in the remote repository. If the output is something like 
`fatal: Not a git repository (or any parent up to mount point /home/simon)
Stopping at filesystem boundary (GIT_DISCOVERY_ACROSS_FILESYSTEM not set).` then you didn't copy over the .git/ directory. Start over.

6. **Clean your Eclipse folder (2 of 2).** If you don't have a problem with the files removed in the dry run, then in the same directory, run `git clean -f -d`. This will remove all unneeded files.

7. **Refresh Eclipse.** Select the Package Explorer and press F5.

8. **Configure Eclipse for git.** Right click on your project and go to `Team > Share...`. Follow the steps in the wizard.  
  
The Jake Way
-----------
As far as I know I, Jake Kinsella, am the only one who uses the following method.  
  
1. **Clone the Repository** Run the command `git clone [CLONE_URL] in any directory that you want.
2. **Create an Eclipse Project** Create an FRC Command Based Eclipse Project, and name it whatever you like.
3. **Get the Code** Copy the 'src' folder from the clone of the repository you did in step 1, and paste it into your new project, overwriting the old 'src' folder.
4. **Prepare Your Changes** Whenever you have new changes copy the 'src' folder in your Eclipse project and paste it into your local repository.
5. **Commit Your Changes** Now commit your changes normally through terminal/command prompt.