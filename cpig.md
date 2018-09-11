(This is likely all moot, given that Java 9+ includes the `javapackager` utility.)

## Criteria for an installer would be:

1. Must be able to build an installer for all of our supported platforms from any of our supported platforms (i.o.w. I want to be able to build Windows, Linux, and Mac installers on any of those platforms).

1. It must support having a bundled JRE that can then be used to execute MT or other RPTools apps.

1. Execution of the installer cannot require a JRE to be preinstalled at the time the installer runs (i.e. no JAR file installers).  This means the installer must be a binary or a script that can be executed natively and can use a bundled JRE.

Examples of some [open source installer generators for Java applications](http://java-source.net/open-source/installer-generators) are on that page, but many of them require a pre-installed JRE to run the installer; that's unacceptable per rule 3, above.

Currently, it looks like Travis-CI can build on Linux and OSX.  A separate build environment will be needed for Windows.  Further, once the build is complete, the release images can be uploaded to GitHub Releases.  Storage space available for GHR is unknown; will verify available space later.
