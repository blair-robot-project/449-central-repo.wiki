#Overview

This page will explain how to set up and install all the libraries and tools you will need for developing code for Team 449.

These are the software packages one should install to develop for the Team 449

01. Java 8 JDK
02. Git Bash
03. WPILib
04. IntelliJ
05. Gradle (optional)
06. GradleRIO
07. navx-mxp library
08. JSON parsing library
09. Central repo
10. Driver station (Windows only, optional)

# Set up instructions

## Java 8 JDK (1)
* Download and install the lastest version of the *Java SE Development Kit* from this [download site](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).
* Add the following system variables (for windows, type "Edit the system environment variables" in the search bar)
   - *JAVA_HOME*: \<path to your JDK directory (something like *C:\Program Files\Java\jdk1.8.0_73* on Windows)\>
* Append the following to your *PATH* variable
   - *%JAVA_HOME%\bin*
* Open a CLI and type `java -version` to test your installation. If the `java` command is not recognized, restart and retry the steps above.
