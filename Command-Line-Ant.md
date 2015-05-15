Using `ant` From the Command Line
=================================
Ant is the build tool that FRC projects use. Eclipse will handle all this for you by default, but if you want to go deeper into the build process you will need to use the command line `ant` build tool.

1) Make sure you have created a robot project using Eclipse at least once before. Doing that will create the `wpilib.properties` file in your WPILib directory. Nothing will work if you do not do this!

2) Read the `build.xml` file. Not the one in the repository; the one in your WPILib folder. The WPILib folder is located at `~/wpilib`. Note all the pieces of file that say:
```xml
<target name="xyz" description="Does ABC">
    ...
</target>
```
They are all Ant targets. You can run them in the command line by running `ant <TARGETNAME>`