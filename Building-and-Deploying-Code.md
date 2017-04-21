# Building Code

There are 2 ways to build and deploy 

1. Standard Ant Build
1. Gradle Build

If you are *just building* your code to see if it compiles, run

`./gradlew build`

in the terminal while inside the directory of the robot code for Gradle build, or select the correct build target for the standard Ant build

# Deploying Code

To deploy code

1. Turn on and connect to robot.

2a. To deploy with ant, select the 'deploy' target

2b. To deploy with gradle, `./gradlew deploy --offline`

## Help! It gave me an error about something with "auth" inside it!

See [this article](https://github.com/Team-2502/TeamWiki/wiki/Deploying-to-a-roboRIO-with-a-password) for a fix

## Help! It broke the pipe!

Try again

## Help! I tried 3 times and I can't deploy

If it gives you errors pointing to files that are definitely ours, then there is a bug in our code.

If it doesn't try 

* Powercycling the robot

* Connecting via a different way
