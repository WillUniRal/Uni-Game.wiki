# The [Humanoid](Assets/Scripts/Humanoid/Humanoid.cs) class 
[Humanoid](Assets/Scripts/Humanoid/Humanoid.cs) is our base class and works like an entity for every human like object. Humanoids can move jump and they have health
# [Player](Assets/Scripts/Humanoid/Player.cs)
[The Player](Assets/Scripts/Humanoid/Player.cs) Is based off Humanoid and has a camera attached, it is moved with A and D, It can die and shoot its gun.
## Death
```cs
private void Die() {
     deathstatus.SetActive(true);
     Debug.Log("You Died");
     // You can add more game over logic here, such as restarting the level or ending the game.
}
```
## Gun
```cs
// Method to pick up the gun
private void PickUpGun()
{
     gun.gameObject.SetActive(true); // Activate the gun
     gun = null; // Remove reference to the gun (assumes you can only carry one gun)
}

// Method to shoot the gun
private void Shoot()
{
     gun.Shoot(); // Call the Shoot method in the Gun script
}
```
## Camera
```cs
private void FixedUpdate()
{ 
    targetPos = new Vector3(
        gameObject.transform.position.x,
        gameObject.transform.position.y,
        cam.transform.position.z
    );

    cam.transform.position = new Vector3(
        Mathf.Lerp(cam.transform.position.x, targetPos.x, camSpeed * Time.fixedDeltaTime),
        Mathf.Lerp(cam.transform.position.y, targetPos.y, camSpeed * Time.fixedDeltaTime),
        cam.transform.position.z
    );
}
```
