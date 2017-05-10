# Commands
Commands are used to control the robot, they activate [Subsystems](#Subsystems) when they get the proper input. The `requires` method makes sure that a subsystem is only accessed by 1 command at a time.

## Command Types

There are 4 types of command: `CommandGroup`, `InstantCommand`, `Command`, and `TimedCommand`.

### InstantCommand

`InstantCommand` has `protected boolean isFinished() { return true; }` by default. You can put the thing you want to do inside `initialize`. Very useful for setting pneumatic, running motors for `Button.whileHeld`, etc

### TimedCommand

`TimedCommand` runs a command for a certain time. You will need to have `super(<runtime>);` be the first line in your constructor for it to work.

### CommandGroup

What if you could run a bunch of commands one after another and maybe even simultaneously? This is what `CommandGroups` are. They do not have any abstract methods, and have the `addSequential()` and `addParallel()` methods. Consult [Consult ScreenSteps for more info.](https://wpilib.screenstepslive.com/s/3120/m/7952/l/80210-creating-groups-of-commands)

These are very helpful for autonomous, where you can break all the subroutines into different commands that can be used in multiple autonomous command groups.

### Regular ol' Command

Comes with all your standard stuff. Has the following methods you can override:

* `initialize`

* `execute`

* `isFinished`

* `end`

* `interrupted`

# Subsystems
Subsystems are individual parts of the robot like the drive train or ball shooter. They get activated by [Commands](Commands). If you use the `setDefaultCommand` method inside a subsystem's `initDefaultCommand` method, then that command will be running if the subsystem isn't used in any other command at the time. This is useful for subsystems such as drivetrains that require variable input.