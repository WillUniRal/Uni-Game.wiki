# [Parallax](https://github.com/WillUniRal/Uni-Game/blob/main/Assets/Scripts/Environment/Parallax.cs) Class

The `Parallax` class is designed to create parallax scrolling backgrounds. It allows you to define and manage multiple background layers with varying speeds, creating the illusion of depth and movement. 

- **Bgs**: an array of `Background` objects representing the background layers with their respective speeds and GameObjects.
```cs
 [SerializeField] private Background[] bgs = new Background[1];
```
- **Methods**: It has a for loop that will Update the positions of all background layers based on the camera's movement. And a for loop that sets the boundaries for all background layers during initialization.
```cs
void Update() { foreach(Background bg in bgs) bg.MoveBg(transform);}
void Start()  { foreach (Background bg in bgs) bg.SetBounds();}
```

## Inner Class: Background

The `Background` inner class defines individual background layers with properties and methods to control their behavior.

### Properties

- **speed**: The scrolling speed of the background layer.
- **bg**: The GameObject representing the background layer.

### Private Fields

- **xBound**: The horizontal boundary of the background.
- **yBound**: The vertical boundary of the background.
- **camOffset**: A vector for camera offset.

### Methods

- **SetBounds()**: Sets the boundaries for the background layer based on the size of the associated sprite.

```csharp
public void SetBounds()
{
    Sprite sprite = bg.GetComponent<SpriteRenderer>().sprite;
    if (sprite == null) return;
    xBound = sprite.texture.width / sprite.pixelsPerUnit;
    yBound = sprite.texture height / sprite.pixelsPerUnit;
}
```

- **MoveBg(Transform parent)**: Updates the background position based on the parent's position and the background's speed. It also handles boundary checks to ensure the camera doesn't see the edges of the background.

```csharp
public void MoveBg(Transform parent)
{
    // Update the background position for both the X and Y axes
    bg.transform.position = new Vector3(
        (parent.position.x * speed) + camOffset.x,
        (parent.position.y * speed) + camOffset.y,
        bg.transform.position.z
    );

    // Check if the background has gone beyond the x and y boundaries
    float camBgOffsetX = bg.transform.localPosition.x;
    float camBgOffsetY = bg.transform.localPosition.y;

    // Is the camera at the xBounds? If so, move the bg so that the camera doesn't see the edge
    if (xBound <= Mathf.Abs(camBgOffsetX))
        camOffset.x -= camBgOffsetX;

    // Is the camera at the yBounds? If so, move the bg so that the camera doesn't see the edge
    if (yBound <= Mathf.abs(camBgOffsetY))
        camOffset.y -= camBgOffsetY;
}
```

