Drivetrains include BasicDifferentialDrivetrain, EncoderDifferentialDrivetrain and EncoderHolonomicDrivetrain(swerve).

docs tbd atm.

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

sparkMaxDrivetrain is an inline function that returns an EncoderDifferentialDrivetrain.

Example for EncoderDifferentialDrivetrain(not yet tested as of 8/29/2023, and exclusive to swerve-branch):

```kotlin
private val moduleData = SwerveModule.Data(
    PIDConstants(1.0,0.0,0.1),
    PIDConstants(1.0,0.0,0.1),
    AngularMotorFF(5.volts,1.0,0.0,angleUnit = degrees),
    Precision.Within(1.degrees),
    false
)
private val drivetrain: EncoderHolonomicDrivetrain = talonFXHolonomicDrivetrain(
    topLeft = SwerveModule(
        turnMotor = falcon(canId = 6),
        turnEncoder = CANcoder(5).asChargerEncoder(),
        driveMotor = falcon(canId = 4),
        moduleData
    ),
    topRight = SwerveModule(
        turnMotor = falcon(canId = 6),
        turnEncoder = CANcoder(5).asChargerEncoder(),
        driveMotor = falcon(canId = 4),
        moduleData
    ),
    bottomLeft = SwerveModule(
        turnMotor = falcon(canId = 6),
        turnEncoder = CANcoder(5).asChargerEncoder(),
        driveMotor = falcon(canId = 4),
        moduleData
    ),
    bottomRight = SwerveModule(
        turnMotor = falcon(canId = 6),
        turnEncoder = CANcoder(5).asChargerEncoder(),
        driveMotor = falcon(canId = 4),
        moduleData
    ),
    gyro = NavX(),
    gearRatio = 27.1/2.1,
    wheelDiameter = 1.meters,
    trackWidth = 3.meters,
    wheelBase = 3.meters,
    configureTurnMotor = {inverted = false},
    configureDriveMotor = {inverted = true},
    poseSuppliers = arrayOf(Limelight(), Limelight("hello"))
)
```


