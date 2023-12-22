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
   public class SingleJointedArm(val encoder: Encoder, ...){
       public val position: Angle get() = encoder.angularPosition
       public val velocity: AngularVelocity get() = encoder.angularPosition
   }
   
   // ChargerCANcoder implements Encoder
   val armInstance = SingleJointedArm(ChargerCANcoder(5), ...)
``` 

Encoder implementing classes: ```ChargerCANcoder(id)``` and ```ChargerQuadEncoder(port)```(WPILib encoder wrapper)
PositionEncoder implementing classes: ```AnalogPotentiometerEncoder(port)``` and ```ChargerDutyCycleEncoder(id)```

# Motor Controllers

WPILib already contains the ```MotorController``` interface, which abstracts away most motor controller functions, including setting power and voltage. However, this does not encompass the motor's built in encoder. Thus, ChargerLib has an ```EncoderMotorController``` interface, which adds a subclassed ```Encoder``` to the ```MotorController``` interface.

```kotlin
   public class Elevator(val motor: EncoderMotorController, ...){
       public val position: Distance get() = motor.encoder.angularPosition * 5.meters // * 5 meters transforms the Angle into a Distance
       public val velocity: Velocity get() = motor.encoder.angularVelocity * 5.meters // * 5 meters transforms the AngularVelocity into a Velocity
   }
   
   // neoSparkMax implements Encoder
   val elevatorInstance = Elevator(neoSparkMax(6), ...)
```

In addition, the 2024 version of ChargerLib includes the ```SmartEncoderMotorController``` interface, which allows you to fetch the temperature(```motor.tempCelsius```), applied current(```motor.appliedCurrent```) and applied voltage(```motor.appliedVoltage```) of the motor. Because Kmeasure does not support temperature units, the temperature unit returned is in degrees celsius.

Implementing classes of EncoderMotorController(and SmartEncoderMotorController):
```ChargerCANSparkMax(id)```, ```ChargerTalonFX(id)```, ```ChargerTalonSRX(id)```

Upcoming(unreleased) implementations:
```ChargerCANSparkFlex(id)```


# Gyroscopes, HeadingProvider and IMU

A very basic version of the 


# Configuration of Motors, Encoders, and other hardware










