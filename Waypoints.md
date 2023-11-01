# WayPoints Class

The `WayPoints` class is a custom serializable class designed to represent waypoints for the `MovingPlatform` and `Enemy` scripts. It provides essential properties and methods for defining the behavior of waypoints.

## Properties

- **wayPointPosition**: The position of the destination where the object will end up.
- **speed**: The speed at which the object will move to that position.
- **waitTime**: The duration the object will wait at that position.

### Constructors

- **WayPoints(Vector3 defaultt, float spd, float wait)**: A constructor that initializes the `WayPoints` instance with a default position, speed, and wait time.
- **WayPoints()**: A default constructor.

### Methods

- **pos()**: A method that returns the position of the waypoint. It's a convenient way to access the position without directly accessing `wayPointPosition.position`.

```csharp
public Vector3 pos()
{
    try
    {
        return wayPointPosition.position;
    }
    catch (System.NullReferenceException)
    {
        return defaultPos;
    }
}
```

This class is marked as `[System.Serializable]`, making it suitable for use in the Unity Inspector for defining waypoints.