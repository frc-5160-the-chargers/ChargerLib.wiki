Chargerlib as a whole is a library that is built on the idea of abstraction between hardware layers.

A variety of vendors already provide hardware-interface classes for specific pieces of hardware; like the ```CANSparkMax()```, ```CANcoder()``` and ```PhotonCamera()``` classes. However, the methods used to retreive data and call actions on these pieces of hardware usually vary from vendor-to-vendor; this makes it hard to switch between components. For instance, if you had an Arm Subsystem that started off with a CANSparkMax, it would be very hard to switch that motor to a TalonFX.

ChargerLib solves this problem with wrapper classes and interfaces, which abstract away most of the nessecary implementation between classes. Instead of accepting a motor class, you can now accept an interface within your class and call the methods from the interface instead. 

Most wrapper classes start with the term "Charger" as a prefix; for instance, ```ChargerCANcoder()```, ```ChargerCANSparkMax()```, and ```ChargerPhotonCam()```.

Disclaimer: the subsystem implementations below are non-advantagekit. To see advantagekit implementations, check the AdvantageKit Wrapper section.



# Encoders

Encoders within chargerlib are handled via 2 interfaces: 

1. ```PositionEncoder```(which returns the measured angular position), and 
2. ```VelocityEncoder```(which returns the measured angular velocity).

For most use cases, you should simply use the ```Encoder``` interface, which extends both ```PositionEncoder``` and ```VelocityEncoder```. 

```kotlin
   public class SingleJointedArm(val encoder: Encoder, .....){
       public val position: Angle get() = encoder.angularPosition
       public val velocity: AngularVelocity get() = encoder.angularPosition
   }
   
   // ChargerCANcoder implements Encoder
   val armInstance = SingleJointedArm(ChargerCANcoder(5), .....)
``` 

Finally, the ```TimestampedEncoder``` associates timestamped values with encoder readings. For instance:


```
val canCoder: TimestampedEncoder = ChargerCANcoder(6)

println(canCoder.timestampedAngularPosition.value) // Angle
println(canCoder.timestampedAngularVelocity.timestamp) // Time
```

Encoder implementing classes: ```ChargerCANcoder(id)``(provides timestamps)` and ```ChargerQuadEncoder(port)```(WPILib encoder wrapper)
PositionEncoder implementing classes: ```AnalogPotentiometerEncoder(port)``` and ```ChargerDutyCycleEncoder(id)```




# Motor Controllers

WPILib already contains the ```MotorController``` interface, which abstracts away most motor controller functions, including setting power and voltage. However, this does not encompass the motor's built in encoder. Thus, ChargerLib has an ```EncoderMotorController``` interface, which adds a subclassed ```Encoder``` to the ```MotorController``` interface.

```kotlin
   public class Elevator(val motor: EncoderMotorController, ....){
       public val position: Distance get() = motor.encoder.angularPosition * 5.meters // * 5 meters transforms the Angle into a Distance
       public val velocity: Velocity get() = motor.encoder.angularVelocity * 5.meters // * 5 meters transforms the AngularVelocity into a Velocity
   }
   
   // neoSparkMax implements Encoder
   val elevatorInstance = Elevator(neoSparkMax(6), ....)
```

In addition, the 2024 version of ChargerLib includes the ```SmartEncoderMotorController``` interface, which allows you to fetch the temperature(```motor.tempCelsius```), applied current(```motor.appliedCurrent```) and applied voltage(```motor.appliedVoltage```) of the motor. Because Kmeasure does not support temperature units, the temperature unit returned is in degrees celsius.

Implementing classes of EncoderMotorController(and SmartEncoderMotorController):
```ChargerCANSparkMax(id)```, ```ChargerTalonFX(id)```, ```ChargerTalonSRX(id)```

Upcoming(unreleased) implementations:
```ChargerCANSparkFlex(id)```



# Gyroscopes, HeadingProvider and IMU

A basic class that can return the heading of the robot is represented as a ```HeadingProvider```, which is accessed using the ```heading``` property:

```kotlin
val headingProvider: HeadingProvider = EncoderDifferentialDrivetrain(....)
val headingProviderTwo: HeadingProvider = ChargerNavX()

val heading: Angle get() = headingProviderTwo.heading
```

In addition, there are the ```ThreeAxisGyroscope```, ```ThreeAxisAccelerometer``` and ```ThreeAxisSpeedometer``` classes, which measure angle, acceleration and velocity, respectively, in all 3 axes. For instance:

```kotlin
val navX = ChargerNavX()
val gyroscope: ThreeAxisGyroscope = navX.gyroscope

println(gyroscope.yaw) // Angle

val accelerometer: ThreeAxisAccelerometer = navX.accelerometer

println(accelerometer.xAcceleration) // Acceleration

val speedometer: ThreeAxisSpeedometer = navX.speedometer

println(accelerometer.xVelocity) // Velocity
```

Classes that provide the function of all 3 interfaces, a HeadingProvider, and more are abstracted via the IMU interface.
This interface contains properties for a ```gyroscope```, ```accelerometer```, ```speedometer``` and ```compass```(which is a HeadingProvider). It also provides a reset() functions, altitude measurements(via the ```altitude``` nullable distance property), and is itself a ```HeadingProvider```.

```kotlin
val pigeon: IMU = ChargerPigeon2()

println(pigeon.altitude)

println(pigeon.gyroscope.yaw)

println(pigeon.accelerometer.xAcceleration)

println(pigeon.heading) // fused heading

println(pigeon.compass.heading) // compass heading
```
IMU implementing classes(also implement HeadingProvider): ```ChargerPigeon2()```, ```ChargerNavX()```.
HeadingProvider implementing classes: drivetrain subsystems

Finally, there is the ```ZeroableHeadingProvider``` interface that adds the ```zeroHeading()``` function in addition to being able to provide heading.


# Vision
Note: most of this is untested on the real robot as of 2024; bug fixes might be coming soon.

Instead of providing abstractions per vision camera, ChargerLib provides the nessecary abstractions for every vision pipeline. 

Tracked vision targets are represented with the ```VisionResult``` sealed class. At the moment, there are 3 supported ```VisionResult```s: 

A. ```VisionResult.Generic(tx: Double, ty: Double, areaPercent: Double)```, which represents a Generic vision target(I.E a color target or a (now removed) retroreflective target).

B. ```VisionResult.AprilTag(tx, ty, areaPercent, id: Int, targetTransformFromCam: UnitTransform3d)```, which represents an AprilTag vision target. The id represents the fiducial ID of the tag.

C. ```VisionResult.ML(tx, ty, areaPercent, id: Int)```, which represents a ML vision target. The id represents the classified ID of the target.


```NonLoggableVisionData<R: VisionResult>``` represents a compendium of many ```VisionResult```'s(vision targets), where there is data on the best target, other targets found, and the timestamp of the results. On the other hand, ```VisionData<R: VisionResult>``` is vision data that can be logged to AdvantageKit(see more in the AdvantageKit section).

The interface ```VisionPipeline<R: VisionResult>``` represents a vision pipeline that can fetch ```VisionResult```s and ```VisionData<R>``` of a certain type.

Nessecary implementing methods and properties include:

A. ```val visionData: NonLoggableVisionData<R>?```: represents the current vision results/targets obtained.

B. ```val index: Int```: the pipeline index of the VisionPipeline.

C. ```val lensHeight: Distance```: self explanatory; used for distance to target calculation.

D. ```val mountAngle: Angle```: self explanatory; used for distance to target calculation.

E. ```fun require()```: Requires the overarching vision camera, preventing other places from requiring it at the same time. Recommended to call at the start of commands.

F. ```fun removeRequirement()```: Removes the requirement of the overarching vision camera. This MUST BE CALLED at the end of all commands.

G. ```fun reset()```: resets the vision pipeline. This usually involves resetting the pipeline index of the overarching vision camera, but it can do other things. Recommended to call at the initialize() block of commands and the init{} block of subsystems.


Implemented methods:

A. ```val bestTarget: R?```: Simply fetches the best result from the visionData getter, returning null if no targets are present.

A. ```fun distanceToTarget(targetHeight: Distance)```: calculates the horizontal distance to target using the lens height and mount angle.

B. ```fun diagonalDistanceToTarget(targetHeight: Distance)```: calculates the diagonal distance to target using the lens height and mount angle.

Example usage:

```kotlin
val ll = ChargerLimelight(LENS_HEIGHT, MOUNT_ANGLE)
var apriltagPipeline: VisionPipeline<VisionResult.AprilTag> = ll.ApriltagPipeline(6, ....)

apriltagPipeline.reset()
apriltagPipeline.require()

println(apriltagPipeline.bestTarget?.tx)
println(apriltagPipeline.visionData?.otherTargets?.get(1)?.targetTransformFromCam)

var apriltagPipeline = ChargerPhotonCam("5160 photon cam", ....).ApriltagPipeline(5, ....)

apriltagPipeline.removeRequirement()
```

Finally, a simpler ```Classifier<T>``` interface exists for purely neural classifier pipelines. This contains the same reset(), require() and removeRequirement() functions as VisionPipeline; however, it only has 1 getter(itemType: T).

# Pose Estimation

Pose estimation is always controlled using the ```RobotPoseSupplier``` interface.

# Configuration of Motors, Encoders, and other hardware

Instead of being configured within the subsytem, ChargerLib hardware classes that are configurable all have the option to configure themselves BEFORE they are passed into the subsystem. This allows for the use of other abstract interfaces that don't nessecarily provide configuration.
 
Configuration in ChargerLib is abstracted using the ```HardwareConfiguration``` and ```HardwareConfigurable<HardwareConfiguration>``` interfaces.

All configuration objects implement the ```HardwareConfiguration``` interface, which has no required implementation of it's own:

```kotlin
class SparkMaxConfiguration(....): HardwareConfiguration
```

While configurable hardware implements the ```HardwareConfigurable<C: HardwareConfiguration>``` interface:

```kotlin
class ChargerCANSparkMax(....): HardwareConfigurable<SparkMaxConfiguration>{
    override fun configure(configuration: SparkMaxConfiguration){....}
}
```
All HardwareConfigurable's must implement the ```configure``` function, which configures the class.

While not enforced, it is standard for HardwareConfiguration's to have only nullable input parameters, with null representing an unconfigured parameter. This allows for configuration multiple times without overriding existing configs.

It is usually customary for ```MotorConfigurable```s to have inline factory functions which accept a "configure" function in the end that is applied to a new configuration before configuring the motor. For instance:

```kotlin
var sparkMax1 = ChargerCANSparkMax(6)
sparkMax1 = neoSparkMax(6){
    // this block has the context of a SparkMaxConfiguration(essentially equivalent to calling the function WITHIN the config class itself).
    inverted = false
    voltageCompensationNominalVoltage = 12.volts
    ....
}

val talonFX = falcon(6){
    // this block has the context of a TalonFXConfiguration(essentially equivalent to calling the function WITHIN the config class itself).
    forwardSoftLimitEnable = true
    forwardSoftLimitTreshold = Angle(5.0)
}

```



