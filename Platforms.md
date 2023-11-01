# [MovingPlatform](https://github.com/WillUniRal/Uni-Game/blob/main/Assets/Scripts/MovingPlatformEditor.cs) Class

The `MovingPlatform` class is a versatile script for creating moving platforms with adjustable physics properties and connectors. It provides a way to define a path for the platform to follow, handle player interactions, and visualize the platform's connections in the Unity editor. The script offers flexibility for creating complex platform movement behaviors.

## Properties

### Path

- **wayPoints**: An array of waypoints that define the platform's path.

### Physics

- **height**: The height of the platform.
- **frequency**: The frequency of the platform's movement.
- **damping**: The damping ratio of the platform.

### Connections/Connectors

- **connectorOffset**: Offset for the connectors.
- **connectionOffset**: Offset for connections.
- **connectionHeightOffset**: Height offset for connections.

### Hidden Properties

- **points**: An array of game objects representing platform points.
- **connectors**: An array of vectors for connectors.
- **connections**: An array of vectors for connections.
- **joints**: An array of spring joints for platform connections.
- **startPos**: The initial position of the platform.
- **realSPos**: The real initial position of the platform.
- **currentPathTarget**: The current target position on the path.
- **pathPos**: The current position on the path.
- **wait**: A flag indicating if the platform is waiting.
- **waitTime**: The time to wait before moving to the next waypoint.

## Methods

- **CreateOffsets**: Creates arrays of connectors and connections with specified offsets.

```csharp
private Vector3[] CreateOffsets(float o, float y)
{
    Vector3[] connections = {
        new(o ,y, o),
        new(-o,y, o),
    };
    return connections;
}
```

- **PathFollow**: Handles the platform's movement along the defined path, including waypoint navigation.

```csharp
private void PathFollow()
{ 
    //Get the current waypoint position, If there are two waypoints it will count 0,1,0,1 if there are 3 it will count 0,1,2,0,1,2
    int thisPos = (pathPos + 1) % wayPoints.Length;
    int lastPos = pathPos % wayPoints.Length;

    //when it gets to the next waypoint it will wait until the waitTime has completed
    if (wait)
    {
        waitTime += Time.deltaTime;
        if (waitTime >= wayPoints[lastPos].waitTime)
        {
            wait = false;
            waitTime = 0;
        }
        else return;
    }

    //This function does a lot of the maths for me, it calculates where the platform needs to be at next
    Vector2 pathXY = Vector2.MoveTowards(
        new Vector2(transform.position.x, startPos.y),
        new Vector2(wayPoints[thisPos].pos().x, wayPoints[thisPos].pos().y),
        wayPoints[lastPos].speed * Time.deltaTime
    );

    startPos = new Vector3(
        pathXY.x,
        pathXY.y,
        transform.position.z //z is not needed since its a 2D game
        );
    //This draws a redline in the inspector that shows where the current pos in the path is
    Debug.DrawLine(startPos, wayPoints[thisPos].pos(), Color.red, Time.deltaTime); 
    transform.position = new Vector3(
        startPos.x,
        transform.position.y,
        transform.position.z
    );

    //if at the end of path
    if (Vector2.Distance(new (startPos.x, startPos.y), new(wayPoints[thisPos].pos().x,wayPoints[thisPos].pos().y)) < wayPoints[lastPos].speed * Time.deltaTime)
    {
        //NEXT WAYPOINT
        pathPos++;
        wait = true;
    }
} 
```

- **OnCollisionStay2D**: Detects collisions with the player and updates their position based on the platform's movement.

```csharp
private void OnCollisionStay2D(Collision2D collision)
{
    int thisPos = (pathPos + 1) % wayPoints.Length;
    int lastPos = pathPos % wayPoints.Length;
    //if colliding with the player
    if (collision.gameObject.GetComponent<Rigidbody2D>() && collision.gameObject.GetComponent<Humanoid>() && !wait)
    {
        //take its movement path
        Vector2 pathXY = Vector2.MoveTowards(
            new Vector2(transform.position.x, startPos.y),
            new Vector2(wayPoints[thisPos].pos().x, wayPoints[thisPos].pos().y),
            wayPoints[lastPos].speed * Time.deltaTime
        );
        //get the entities poition and move it along with the platform
        collision.transform.position -= new Vector3(
            transform.position.x - pathXY.x,
            0f,
            0f
        );
    }

} 
```

- **InstantiateConnectors**: Creates connectors, connections, and spring joints for the platform.

```csharp
public void InstantiateConnectors()
{
    if (!Application.isPlaying) startPos = transform.position;

    //create 2 corners 
    connectors = CreateOffsets(connectorOffset, transform.position.y + height);
    connections = CreateOffsets(connectionOffset, connectionHeightOffset)/*- height*/;

    points = new GameObject[2];

    while (GetComponents<SpringJoint2D>().Length != 0) DestroyImmediate(GetComponents<SpringJoint2D>()[0]);
    for (int i = 0; i < points.Length; i++)
    {
        if (points[i] != null) DestroyImmediate(points[i]);

        //if (joints[i] != null) DestroyImmediate(joints[i]); 
        GameObject newObj = new GameObject();
        points[i] = newObj;

        Rigidbody2D rb = points[i].AddComponent<Rigidbody2D>();
        rb.isKinematic = true;

        //add spring joints for both corners
        joints[i] = gameObject.AddComponent<SpringJoint2D>(); 
        //these settings work well for what im trying to do
        joints[i].autoConfigureConnectedAnchor = false;
        joints[i].autoConfigureDistance = false;
        joints[i].connectedBody = rb; 

        //set the settings to variables that can be modified in inspector so they you can experiment easily
        joints[i].frequency = frequency;
        joints[i].dampingRatio = damping;
        joints[i].distance = height;
        joints[i].anchor = connections[i];

        points[i].name = "point " + (i + 1).ToString(); 
        points[i].transform.position = connectors[i] + new Vector3(startPos.x, 0f, 0f);
    }
}
```

- **SetConnectors**: Sets connectors and connections for the platform.

```csharp
public void SetConnectors()
{
    if (!Application.isPlaying) startPos = transform.position;

    connectors = CreateOffsets(connectorOffset, startPos.y + height);
    connections = CreateOffsets(connectionOffset, connectionHeightOffset)/*- height*/;

    for (int i = 0; i < points.Length; i++)
    {
        joints = GetComponents<SpringJoint2D>();
        //sets the transform of points and what its attached to.
        points[i].transform.position = connectors[i] + new Vector3(startPos.x, 0f, 0f);  
        joints[i].anchor = connections[i]; 
    }
}
```

- **OnDrawGizmos**: Visualizes platform connectors and connections in the Unity editor.

```csharp
private void OnDrawGizmos()
{
    if (points == null || points.Length != 2) return;
    SetConnectors();
    for (int i = 0; i < points.Length; i++)
    {
        //this draws what the platform is being held up by in inspector
        int firstPoint = (i) % 2;
        int secoundPoint = (i + 1) % 2;
        Gizmos.color = Color.cyan;
        Gizmos.DrawLine(points[firstPoint].transform.position, points[secoundPoint].transform.position/*, Color.cyan,0.5f*/);
        Gizmos.DrawLine(Vector3Multiply(connections[firstPoint], transform.localScale) + transform.position, Vector3Multiply(connections[secoundPoint], transform.localScale) + transform.position/*, Color.cyan, 0.5f*/);
        Gizmos.color = new Color { r = 0.988f, g = 0.55686f, b = 0.247058f, a = 1 };
        Gizmos.DrawLine(points[firstPoint].transform.position, Vector3Multiply(connections[firstPoint], transform.localScale) + transform.position/*, Color.blue, 0.5f*/);

    }
}
```

- **Vector3Multiply**: Multiplies two Vector3 values element-wise.

```csharp
private Vector3 Vector3Multiply(Vector3 a, Vector3 b)
{
    return new Vector3(
        a.x * b.x,
        a.y * b.y,
        a.z * b.z
    );
}
```
# [PlatformEditor](https://github.com/WillUniRal/Uni-Game/blob/main/Assets/Scripts/MovingPlatformEditor.cs) Class

The `PlatformEditor` class is a custom editor script in Unity designed for the `MovingPlatform` component. It extends the functionality of the Unity Inspector by providing additional options to manipulate the `MovingPlatform` properties.

## Editor Functions

### `OnInspectorGUI`

The `OnInspectorGUI` function is called when the `MovingPlatform` component is selected in the Unity Inspector. It extends the default Inspector GUI by adding custom buttons and functionality.

```csharp
public override void OnInspectorGUI()
{
    base.OnInspectorGUI();

    MovingPlatform plt = (MovingPlatform)target;

    // Initiate the offset
    if (GUILayout.Button("Generate connections")) plt.InstantiateConnectors();
    // Set the offset if there are four points
    if (plt.points != null && plt.points.Length == 2) plt.SetConnectors();
}
```

- The `Generate connections` button allows you to create connectors and connections for the `MovingPlatform` component.
- The script checks if there are two points and allows you to set the offset for the connectors.

The `PlatformEditor` class enhances the functionality of the `MovingPlatform` component by providing a custom Inspector interface with additional options for creating connections and setting offsets.

Please note that the class is conditionally compiled for the Unity Editor (`#if UNITY_EDITOR`). It is only active in the editor environment.

