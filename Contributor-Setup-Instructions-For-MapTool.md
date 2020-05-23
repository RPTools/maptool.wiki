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
* There's also a plugin to pick JDK versions and IntelliJ can download them but the team normally works via the command line via the Command Line Tool plugin.
* To switch to a new JDK or use it for the CLI set the JAVA_HOME environment variable on your system (method varies by OS) and Update your path to JAVA_HOME/bin

# Popular Plugins
Below are a few plugins used by the RPTools developers. The instructions below use the Terminal supplied by the Command Line Tool.
* IdeaVIM - VI editor that is (in)famous for its keystroke commands
* Command Line Tool - brings up a shell window within IntelliJ

# How to Clone MapTool
To either develop new MapTool features, fix bugs, or simply test unreleased code, you’ll need to make a clone of MapTool. These instructions will be specific to GitHub and MapTool but a similar process should work for TokenTool or DiceTool.

1. Fork MapTool to your GitHub account (this should have been done earlier during the IntelliJ install)
a. Create a GitHub account if you don’t already have one.  Even if you don’t develop you should have one to log and track issues.
b. Click the Fork button in the upper right corner of our page: https://github.com/RPTools/maptool
2. Install IntelliJ as above. Make sure to install the Command Line Plugin (although you can just switch directories to your project and run these as well).
3. Run the following commands in the IntelliJ terminal window
* git checkout develop
* git remote -v
* git remote add upstream https://github.com/RPTools/maptool.git
* git pull -r upstream develop
* git remote -v
* git push -u origin develop

4. git remote -v

