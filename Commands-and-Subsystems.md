# Commands
Commands are used to control the robot, they activate [Subsystems](#Subsystems) when they get the proper input. The `requires` method makes sure that a subsystem is only accessed by 1 command at a time.

# Command Groups
Command groups are groups of [Commands](#Commands) that are used to control the robot. These are very helpful for autonomous, where you can break all the subroutines into different commands that can be used in multiple autonomous command groups.

# Subsystems
Subsystems are individual parts of the robot like the drive train or ball shooter. They get activated by [Commands](Commands). If you use the `setDefaultCommand` method inside a subsystem's `initDefaultCommand` method, then that command will be running if the subsystem isn't used in any other command at the time. This is useful for subsystems such as drivetrains that require variable input.