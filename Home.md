# What is ChargerLib?

ChargerLib is a Kotlin library that streamlines various common FRC needs. Among its features:
- Classes for some common subsystems (e.g. drivetrains)``
- Wrapping of components from different manufacturers to allow better subsystem compatibility (for example, switching a drivetrain from NEOs to Falcons becomes trivial)
- Idiomatic Kotlin Commands DSL for creating autonomous routines
- Support for units in all values provided through [KMeasure](https://github.com/battery-staple/KMeasure)—no more wondering if `gyro.angle` is in radians or degrees.
