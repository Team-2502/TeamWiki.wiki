# Talons
First, import `com.ctre.CANTalon`

To create a talon:

`CANTalon someTalon = new CANTalon(RobotMap.Motor.SOMETALON)`

Instantiate the CANTalon class, passing in an `int` for the Talon ID into the constructor. Please put this `int` in `RobotMap.Motor` so that we can easily check what the talon ID's are supposed to be.

To drive a talon

`someTalon.set(amount)`

`amount` does different things based on what the control mode is.

# Solenoids
