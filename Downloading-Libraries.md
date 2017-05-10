# How to install the NavX libraries to your computer

So you want to work with the NavX stuff. If you have gradle, just do `./gradle resolveNativeDeps` and you should be on your way.

Otherwise, ...

## Step 1: Download and Extract

Go download the NavX library located [here](http://www.kauailabs.com/public_files/navx-mxp/navx-mxp-libs.zip). Next, extract the folder. Inside the place you extracted the folder, you will see another folder called `roborio`. Copy the **contents** of this folder to `~/wpilib/user/`. 

## Step 2: Eclipse Configuration

Follow the instructions found [here](http://www.pdocs.kauailabs.com/navx-mxp/software/roborio-libraries/java/). 

## Step 3: Gradle Config

Grab the `build.gradle` file from the `NavXDevelop` branch and put it in yours.