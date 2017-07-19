If you look at the IntelliJ window and look at the upper left, you will see a dropdown with a play button next to it. These are where your build configurations are, and they are useful for quickly deploying without having to type Gradle commands or navigate through several menus for Ant.


Do note that the Ant configuration and Gradle configurations can coexist.

# Adding an Ant configuration

First, you will need to add the `build.xml` file to IntelliJ.

In the row of dropdowns at the top of the window (File, Edit, View, etc), click View -> Tool Windows -> Ant Build.

A new sidebar should have appeared. Click the plus sign, and navigate to `build.xml`

Next, you will need to open the "Edit Configurations" popup.

Click on the empty dropdown, and click on "Edit Configurations". This opens up a new menu where you can add new configurations. Click the plus sign in the upper left, then click "Ant Target". Set `Deploy(Ant)` to be the name, and set the target name to be `deploy`

# Adding a Gradle configuration

First, you will need to add the `build.gradle` file to IntelliJ

In the row of dropdowns at the top of the window (File, Edit, View, etc), click View -> Tool Windows -> Gradle.

A new sidebar should have appeared. Click the plus sign, and navigate to `build.gradle` Click OK. You should now see the name of the folder in the sidebar (i.e `UpdatedRobotCode2017`)

Next, you will need to open the "Edit Configurations" popup.

Click on the empty dropdown, and click on "Edit Configurations". This opens up a new menu where you can add new configurations. Click the plus sign in the upper left, then click "Gradle". Set `Dependencies(Gradle)` to be the name. 

For the Gradle Project field, click the button to the left of the textbox that looks like a folder.  This should automatically fill in the field.

For the tasks field, type `resolveNativeDeps`. This way, whenever you run this configuration, it will update all the Gradle dependencies.

We will add another configuration for building and deploying.

Click the plus sign in the upper left, then click "Gradle". Set `Deploy(Gradle)` to be the name. 

For the Gradle Project field, click the button to the left of the textbox that looks like a folder.  This should automatically fill in the field.

For the tasks field, type `deploy`. For the script parameters field, type `--offline`. This way, it will try to deploy to the robot every time you use the configuration, and it won't try to update libraries from the robot's WiFi.


Now, you can use the dropdown in the upper right to select which configuration you want to use, and then click the play button to use it.


