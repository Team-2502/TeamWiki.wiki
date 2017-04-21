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

