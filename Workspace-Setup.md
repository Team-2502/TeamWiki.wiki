# Workspace Setup
We develop the majority of our code in Java. To be able to do this, we will need Java 1.8 which is **usually** available in Self Service. However, if it is not, this page will explain how to manually install JDK 1.8 on a mac with restricted access.

## Pre-Setup
For this we are going to need to be able to view hidden files and folders, to enable this option open `/Applications/Utilities/Terminal.app` and run the command `defaults write com.apple.finder AppleShowAllFiles YES`, once you have run that command you can close Terminal (`Cmd + Q`), then hold the `Alt/Option` key while right clicking on `Finder.app`, and select relaunch.

We will also need an application called `Pacifist` you can download the latest version [here](https://www.charlessoft.com/cgi-bin/pacifist_download.cgi?type=zip).  

For the rest of this guide we will need some basic variables, when referenced they will be encased with percent symbols `%`.  
The first variable we will need is `%USER%`, this will be your username (most likely your student ID).  
The second variable we will need `%USER_DIR%`, this will be defined as `/Users/%USER%/`.

## Java
To get the latest JDK go to the [JDK downloads page](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) and download the file which has a similar name to `jdk-8u144-macosx-x64.dm`.

We will now define a new variable, it is `%MAJOR_MINOR%`. In the example provided (`jdk-8u144-macosx-x64.dm`) `%MAJOR_MINOR%` is `8u144`. This is found by looking at the file name. Another definition is `%JAVA_VERSION_0%`, it is defined similarly to `%MAJOR_MINOR%` except the `u` is replaced with an underscore (`_`) and we put `1.` at the beginning and `.0` before the underscore (`_`). In the example provided, `%JAVA_VERSION_0` is `jdk180_144`. Additionally, the definition for `%JAVA_VERSION_1%` is the same as `%JAVA_VERSION_0%` except without an underscore.  

Once the file is downloaded, open it. Next, drag the pkg file into your downloads folder. Another variable we will need is `%PKG_FILE%` which is the name of the pkg file you just extracted. Run the application [`Pacifist`](#pre-setup), wait the required 15 seconds, and then click `Not Yet`. Now, click on `Open Package`, direct it to your downloads folder (`%USER_DIR%/Downloads`), and open `%PKG_FILE%`. You should now be able to Right-Click `Contents of %PKG_FILE%` and click on `Extract to Custom Location` and navigate it to your downloads folder (`%USER_DIR%/Downloads`) and click `Choose`, deselect `Use Administrator Privileges` and click `Extract`. Rename the extracted folder to `Java` and move it to `%USER_DIR%`. Inside `%USER_DIR%/Library/` (if the folder does not exist, create it), create a new folder named `Java`, and copy the folder `%USER_DIR%/Java/jdk%JAVA_VERSION_1% Folder` into `%USER_DIR%/Library/Java/` (`~/Java/` is a backup folder, you can delete it when you are done if you would like). We now have to rename the `%USER_DIR%/Library/Java/jdk%VERSION_NUMBER_1% Folder` to `%USER_DIR%/Library/Java/jdk%VERSION_NUMBER_0%`. Open `%USER_DIR%/.bash_profile` using `/Applications/TextEdit.app`, we are going to add two lines to this file they are `export JAVA_HOME="%USER_DIR%/Library/Java/%JAVA_VERSION_0%/Contents/Home/"`, and `export PATH="$JAVA_HOME:$PATH"`. Make sure to add a new line at the end of the file and then save it. To update terminal we are going to run the command `. ~/.bash_profile` in `/Applications/Utilities/Terminal.app`. Finally, To see if everything is working run `java -version` in Terminal. The first line of the output should be `java version "%JAVA_VERSION_0"`.
## IntelliJ IDE

### Downloading IntelliJ
An IDE (Integrated Development Environment) is to code as Google Docs is to a paper. It it the tool that programmers use to write code. The official IDE of Team 2502 is IntelliJ IDEA which can be downloaded [here](https://www.jetbrains.com/idea/download/#section=mac). As you are a student, both the Community (free to everyone) and Ultimate versions are free. However, to obtain the Ultimate version will require you to confirm your student email with Jet Brains (creators of IntelliJ IDEA). You can download and install (preferably to `~/Applications`) whichever one you choose.

#### WPIlib
Before you start using this brilliant IDE, you must first install wpilib. This can easily be done by a convienent script we have put together. Simply open Terminal (Press `CMD+Space` and type `Terminal`) and run `curl https://raw.githubusercontent.com/UltraX3/wpilib-host/install.sh | sh`. Wait for this to be completed, and you are ready to open IntelliJ.

#### Git & GitHub
To be able to modify the project, you will need to use a Git and GitHub. These are Version Control Systems (VCS) which allows for an effective way to go back-and-forth between versions of a project. This also allows us to collaborate with ease. To start, signup for [GitHub](https://github.com/), the site that this wiki is on.

##### Optional
If you would not like to use the built-in Git functionality of IntelliJ (if you are confused about what Git is, just do this later), you can install GitHub Desktop [here](https://desktop.github.com/). Note: Many experienced programmers prefer to use the CLI (Command Line Interface) version, but it requires slightly more effort to install and is less beginner-friendly (although more powerful). Once you are done with opening IntelliJ (next step), you can add the project directory to your list of repositories.

#### Opening IntelliJ

Now open IntelliJ, and select the default settings. Then, click `Check out from Version Control` on the right-hand side of the window. Select `GitHub` and then select `Use Password`. After you login, set `Git Repository Url` to `https://github.com/Team-2502/RobotCode2018`. Leave the other settings default, and click `Clone`. Once you open the project, you will most likely get several errors. Click on what it suggests you to do. One of these errors will most likely be that you need Java 1.8. Once you click on the suggested action, you will need to enter the directory `%USER_DIR%/Library/Java/%JAVA_VERSION_0%/Contents/Home/`. Once all of the warnings and errors are gone, you should be ready to go.