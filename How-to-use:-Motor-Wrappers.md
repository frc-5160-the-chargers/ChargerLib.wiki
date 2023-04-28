Chargerlib has custom motor wrappers that wrap most of the important motors in FRC use.

These motors are wrapped for 2 purposes: more dynamic and easy-to-use configuration, as well as uniting them under common interfaces. This way, switching between different motors is easy.

For example, you can let your subsystem take in a motor with the type ```EncoderMotorController```. This way, if you decide to switch from a falcon to a neo, or vice versa, all you have to do is modify the constructor in the robotContainer.

Here is a full list of motors that can be called through Chargerlib:

```neoSparkMax(canBusID = 6)``` defines a sparkMax motor controller, on the specified CanBusID, powering a neo motor.

```brushedSparkMax(canBusID = 0)``` defines a sparkMax motor controller, on the specified CanBusID, powering a brushed motor.

```falcon(canID = 5)``` defines a talonFX motor controller, on the specified canID, powering a falcon motor.
