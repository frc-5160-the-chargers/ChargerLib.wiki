Example for EncoderDifferentialDrivetrain:

```kotlin
private val drivetrain: EncoderDifferentialDrivetrain = sparkMaxDrivetrain(
        leftMotors = EncoderMotorControllerGroup(
            neoSparkMax(canBusId = 6),
            neoSparkMax(canBusId = 9),
        ),
        rightMotors = EncoderMotorControllerGroup(
            neoSparkMax(canBusId = 4),
            neoSparkMax(canBusId = 2),
        ),
        invertMotors = false,
        gearRatio = 1.0/10.71,
        wheelDiameter = 6.inches,
        width = 27.inches
    ) {
        idleMode = CANSparkMax.IdleMode.kBrake
    }
```

The lambda at the end is a configuration lambda, which governs configuration. So, each motor in the drivetrain is now configured with an idleMode of kBrake, and so on.
