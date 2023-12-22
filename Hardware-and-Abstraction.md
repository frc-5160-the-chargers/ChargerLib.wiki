Chargerlib as a whole is a library that is built on the idea of abstraction between hardware layers.

A variety of vendors already provide hardware-interface classes for specific pieces of hardware; like the ```CANSparkMax()```, ```CANcoder()``` and ```PhotonCamera()``` classes. However, the methods used to retreive data and call actions on these pieces of hardware usually vary from vendor-to-vendor; this makes it hard to switch between components. For instance, if you had an Arm Subsystem that started off with a CANSparkMax, it would be very hard to switch that motor to a TalonFX.

ChargerLib solves this problem with wrapper classes and interfaces, which abstract away most of the nessecary implementation between classes. Instead of accepting a motor class, you can now accept an interface within your class and call the methods from the interface instead. 

Most wrapper classes start with the term "Charger" as a prefix; for instance, ```ChargerCANcoder()```, ```ChargerCANSparkMax()```, and ```ChargerPhotonCam()```.

# Encoders

Encoders within chargerlib are handled via 2 interfaces: 

1. ```PositionEncoder```(which returns the measured angular position), and 
2. ```VelocityEncoder```(which returns the measured angular velocity).

For most use cases, you should simply use the ```Encoder``` interface, which extends both ```PositionEncoder``` and ```VelocityEncoder```. 

Example usage:

```kotlin
   
   public class SingleJointedArm(val encoder: Encoder){
       public val position: Angle get() = encoder.angularPosition
       public val velocity: Angle get() = encoder.angularPosition

   }
``` 

Disclaimer: the below implementation is a non-advantagekit implementation. To see advantagekit implementations, check the AdvantageKit Wrapper section.


