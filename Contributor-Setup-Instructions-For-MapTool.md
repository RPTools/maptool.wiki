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
