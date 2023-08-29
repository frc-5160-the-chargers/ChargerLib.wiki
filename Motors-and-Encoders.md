# Encoders

Chargerlib has their own custom Encoder interface. ```Encoder``` is an interface that inherits from 2 different interfaces: ```positionEncoder```(which returns angular position) and ```velocityEncoder```(which returns angular velocity).

# Motor Configuration

Chargerlib also has a united system for motor configuration. All motors have their own respective configuration classes: e.g. ```SparkMaxConfiguration``` for spark max motor controllers and ```TalonFXConfiguration``` for talon FX motor controllers. All of these configuration classes extend the ```MotorConfiguration``` marker interface.

The motor classes, in return, inherit a ```MotorConfigurable<C: MotorConfiguration>``` interface. For example, the chargerlib Spark Max will inherit from the ```MotorConfigurable<SparkMaxConfiguration>``` interface. To configure a ```MotorConfigurable``` call ```motor.configure(configuration)``` where the configuration is the respective configuration class.

# Motor Wrappers

Chargerlib extends on WPILib's MotorController interface through ```EncoderMotorController```, which is essentially a motor controller with a bundled chargerlib encoder.

Chargerlib has their own wrappers on these various kinds of motors, that extends ```EncoderMotorController``` and ```MotorConfigurable```.

These motors are wrapped for 2 purposes: more dynamic and easy-to-use configuration, as well as uniting them under common interfaces. This way, switching between different motors is easy.

For example, you can let your subsystem take in a motor with the type ```EncoderMotorController```. This way, if you decide to switch from a falcon to a neo, or vice versa, all you have to do is modify the constructor in the robotContainer.

Here is a full list of motors that can be called through Chargerlib:

```neoSparkMax(canBusID = 6)``` defines a sparkMax motor controller, on the specified CanBusID, powering a neo motor. Has type ```ChargerCANSparkMax```.

```brushedSparkMax(canBusID = 0)``` defines a sparkMax motor controller, on the specified CanBusID, powering a brushed motor. Has type ```ChargerCANSparkMax```.

```falcon(canID = 5)``` defines a talonFX motor controller, on the specified canID, powering a falcon motor. Has type ```ChargerTalonFX```.



