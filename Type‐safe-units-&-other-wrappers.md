# How does it work?

ChargerLib is based off the [Kmeasure Units Library](https://github.com/battery-staple/KMeasure). Most of the information regarding the library itself is on the README page; however, here is a great summary.

A. All values are templated off of the ```Quantity<D: Dimension>``` class. This class is an inline value class, with it's sole stored value being the siValue property(a Double). At runtime, ```Quantity<D>```'s are represented as Double's as much as possible; this significantly reduces runtime overhead(and removes the need of a MutableQuantity/MutableMeasure class).
B. The Dimension class represents a generic unit/dimension, and is used to distinguish between different ```Quantity```'s. It is represented using 4 components: Mass(M), Length(L), Time(T) and Current(I). For instance:
```kotlin
val dimensionA: Dimension<Mass0, Length0, Time1, Current0> // dimension = time
val dimensionB: Dimension<Mass1, LengthN1, Time2, Current1> // represents mass^1 * length^-1 * time^2 * current^1
``` 
C. In order to reduce the amount of lines of code(I.E ```Quantity<Dimension<Time1,...>>```), there are named typealiases for common dimensions and Quantity's. For instance:
```kotlin
typealias TimeDimension = Dimension<Mass0, Length0, Time1, Current0>
typealias Time = Quantity<TimeDimension>
```
D. To convert a Int, Long, or Double into a unit, you can either use ```ofUnit```, or an extension property for base units:
```kotlin
val time = 5.ofUnit(seconds)
val time2 = 5.seconds // uses extension property of Double; equivalent to 5.ofUnit(seconds)

val time3 = Time(5.0) // Creates a new Quantity with 5.0 as the si value.

val velocity = 5.ofUnit(meters / seconds)
val velocity2 = 5.meters / 1.seconds
val velocity3 = Velocity(5.0)
```

E. To convert out of a Quantity, use the inUnit extension function:

```kotlin
val timeAsSecs = Time(5.0).inUnit(seconds)
val timeAsHours = Time(5.0).inUnit(hours)
```

F. Units are treated the same as Quantity's

In Kmeasure, a Unit(I.E meters, seconds, etc.) are actually represented by ```Quantity<D>```'s internal, with the quantity representing the conversion factor of the unit from the SI unit.

In order to increase code clarity, ChargerLib adds the ```KmeasureUnit<D: Dimension>``` typealias.

# Units library wrappers

ChargerLib introduces many units library wrappers around common WPILib classes and vendor libraries. 



