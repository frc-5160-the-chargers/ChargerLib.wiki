# What is ChargerLib?

ChargerLib is a Kotlin library that streamlines various common FRC needs. Among its features:
- Classes for some common subsystems (e.g. drivetrains)``
- Wrapping of components from different manufacturers to allow better subsystem compatibility and hardware abstraction (for example, switching a drivetrain from NEOs to Falcons becomes trivial)
- Idiomatic Kotlin Commands DSL for creating autonomous routines
- Support for units in all values provided through [KMeasure](https://github.com/battery-staple/KMeasure)—no more wondering if `gyro.angle` is in radians or degrees. These units also come with minimal runtime cost, unlike other units libraries.
- Units-based wrappers for WPILib classes, including Pose2d and Pose3d.
- AdvantageKit integration: A custom AdvantageKit wrapper that allows for easier and more streamlined loggable inputs and outputs.