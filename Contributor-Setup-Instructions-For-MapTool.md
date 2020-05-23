# Contributor Setup Instructions For MapTool
MapTool has evolved over the years to make it easier for community members to contribute source code to MapTool. RPTools uses Git for source code control, Gradle for builds, spotless for source code formatting, and GitHub as our source code repository and CI/CD platform integration with a number of 3rd party plugins.

This document contains:
Steps on installing our preferred IDE, IntelliJ Idea from JetBrains (however, you can use any IDE you prefer)
* Instructions on how to download the MapTool source code to your local workstation
* How to build MapTool on your workstation
* How to create a feature branch
* How to submit your feature back to RPTools for review and inclusion in future builds

## Java 14 Installation and Setup
MapTool is moving to Java 14 from Java 10. We package a JVM with our tools so normal tool users don’t need to work about a JDK install. However, if you’re coding or testing unreleased code you’ll need to make sure your development environment points to Open JDK 14. 

The instructions below assume you will download Java 14 into a directory. If your OS has an installation manager who can install Java 14 you can do that instead. 
1. Download OpenJDK 1.4 from https://adoptopenjdk.net/
2. Pick JDK 14 and Hotspot for the JVM from the Open JDK install
3. Install the JDK per the instructions

If this is going to be the Java used for all your applications you can modify your JAVA_HOME and update your PATH to include JAVA_HOME/bin at the system level. If not, you’ll need to create a script you can run to use Java 14 via a command-line interface. Modifying these will require a reboot on Windows. Mac and Linux users should simply need to source their shell's .rc script.

Note that the method for setting your Java environment variables is OS-dependent but a quick search should yield the steps for your workstation. Simply search for ‘setting java_home and path’ and select the option that matches your OS.

## IntelliJ Installation and Setup
1. Download and Install IntelliJ from IDEA following the directions @ ttps://www.jetbrains.com/idea/download
2. Fork MapTool to your own GitHub account (create one, if necessary)
3. During IntelliJ installation, clone your MapTool (or TokenTool, or whatever) repository into a new project. On the screen where it asks for a new project, select the option that will allow you to create one from GitHub. There is a screen to log in, it will present you with a list of repositories. Select the appropriate one.
4. Configure Gradle: from within the project, File -> Settings -> Build Tools -> Gradle and select your JDK
5. Add SDK: File->Project Structure-> SDKs -> select 14
6. Set Project Settings - from the same screen, go to Project settings->Project and set Product SDK, Project Language Level, and Project Compiler Output

### Notes:
* Most things are done via Gradle for you. But if something isn't right, always check these three places and you can run from Gradle or IntelliJ if you want interchangeable in the first screenshot.
* There's also a plugin to pick JDK versions and IntelliJ can download them but the team normally works in the  Command Line Tool plugin.
* To switch to a new JDK or use it for the CLI set the JAVA_HOME environment variable on your system (method varies by OS) and Update your path to JAVA_HOME/bin

## Popular Plugins
Below are a few plugins used by the RPTools developers. The instructions below use the Terminal supplied by the Command Line Tool.
* IdeaVIM - VI editor that is (in)famous for its keystroke commands
* Command Line Tool - brings up a shell window within IntelliJ

## How to Clone MapTool
To either develop new MapTool features, fix bugs, or simply test unreleased code, you’ll need to make a clone of MapTool. These instructions will be specific to GitHub and MapTool but a similar process should work for TokenTool or DiceTool.

If you haven't already done so, create a GitHub account. Even if you don’t develop you should have one to log and track issues. 

You will first need to fork MapTool into your account for the instructions below to work. MapTool resides at https://github.com/RPTools/maptool

These instructions also assume you've installed IntelliJ and have installed the Command Line Tool which allows access to the IntelliJ terminal.

Run the following commands in the IntelliJ terminal window
1. This will check out the develop branch from your repository and set it as your working branch
```
git checkout develop
```
2. This verifies that when you do a pull and push you are pointing to the correct location. 
```
git remote -v 
```
  - The output should look something like
```
origin  https://github.com/[youraccount]/maptool.git (fetch)
origin  https://github.com/[youraccount]/maptool.git (push)
```
3. This adds the RPTools MapTool repository as the authoritative upstream source for code which allows you to pull changes from the RPTools repository directly to your workstation without going through the step of syncing our code to your GitHub repository first.
```
git remote add upstream https://github.com/RPTools/maptool.git
```
4. This gets the latest code from RPTools.
```
git pull -r upstream develop
```
  - The message should show your branch is up to date with your GitHub repository
  - You cannot push to upstream; you must push to origin (your repo) and create a PR.
  - See https://devconnected.com/how-to-set-upstream-branch-on-git/ section on [“Why are upstream branches so useful”](https://devconnected.com/how-to-set-upstream-branch-on-git/)
5. Make sure the changes took effect
```
git remote -v
```
  - should now show
```
origin https://github.com/[youraccount]/maptool.git (fetch)
origin https://github.com/[youraccount]/maptool.git (push)
upstream https://github.com/RPTools/maptool.git (fetch)
upstream https://github.com/RPTools/maptool.git (push)
```
6. To push any changes from your local copy back to your repository, run
``` 
git push -u origin develop
```

You're now ready to do some development and/or testing!  Reward yourself!
## Building MapTool in IntelliJ
You’ll build MapTool via the gradlew command in the terminal window you used to get Git set up. Please note, Linux and Mac users will need to use ./gradlew instead. Windows users may need to use .\gradlew

* Run Spotless against your local copy of MapTool source
```
gradlew spotlessapply
```
* To compile and run MapTool
```
gradlew run
```
* To create an installable package run
```
gradlew jpackage
```
## Contributing Code
1. create a new branch off of develop, so be sure to start by checking out that branch. This is helpful in case you need to go back to a clean develop branch for testing -- just switch back to develop and delete the messed up one. :)
```
git checkout -b some-new-idea-or-issue-number 
```
1. Make your amazing changes
1. Store your changes in your local repository
```
git commit
```
1. upload your changes to your GitHub account fork
```
git push
```
1. Open a PR back to the RPTools develop branch (unless there is a feature branch instead that you are working on)

Happy Coding!
