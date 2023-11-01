# The [Humanoid](https://github.com/WillUniRal/Uni-Game/blob/main/Assets/Scripts/Humanoid/Humanoid.cs) class 
The `Humanoid`` class is our base class and works like an entity for every human like object. Humanoids can move jump and they have health
## Features
 - **Movement**: The `Humanoid` class provides a method to move the humanoid character horizontally.
```csharp
public void Move(int amount) {
    rb.velocity = new Vector2(speed * amount, rb.velocity.y);
    if (amount == 0) return;
    transform.localScale = new Vector3(
        startScale.x * Math.Sign(amount),
        transform.localScale.y,
        transform.localScale.z
    );
}
```
 - **Jumping**: The `Humanoid` class includes a method for making the humanoid character jump, with a cooldown period.
```cs
public void Jump() {
    if (!Grounded() || JumpCooldown) return;

    rb.AddForceY(jumpForce);
    JumpCooldown = true;
}
```
# [Player](https://github.com/WillUniRal/Uni-Game/blob/main/Assets/Scripts/Humanoid/Player.cs)
The `Player` class is a derived class from the `Humanoid` base class. It represents a player in the game.
## Features
 - **Death**: The player can experience death in the game, which triggers specific actions and messages.
```cs
private void Die() {
     deathstatus.SetActive(true);
     Debug.Log("You Died");
     // More game logic here
}
```
 - **Gun**: The player can interact with a gun in the game. The `Player` class provides methods for picking up and shooting the gun.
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
 - **Camera**: The Player class includes a camera that follows the player's movement.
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
# [Enemy](https://github.com/WillUniRal/Uni-Game/blob/main/Assets/Scripts/Humanoid/Enemy.cs) Class

The `Enemy` class is a derived class from the `Humanoid` base class. It represents non-player characters (enemies) in the game and defines their behavior and characteristics like waypoints.

## Features

- **Target**: The `target` is used for path following, and it can be set to the player, waypoints, or other objects.

    ```csharp
    public void SetTarget(Transform newTarget)
    {
        target = newTarget;
    }
    ```

- **Jumping**: Enemies have the ability to jump to avoid obstacles. They have a jump cooldown timer with customizable intervals.

    ```csharp
    private float jumpCooldownTimer = 0.0f; // Cooldown timer for jumping
    private float jumpIntervalMin = 1.0f; // Minimum time interval for jumping
    private float jumpIntervalMax = 5.0f; // Maximum time interval for jumping

    // Handle jumping at random intervals
    private void HandleJumping()
    {
        // Check if the jump cooldown timer has expired
        if (Time.time >= jumpCooldownTimer)
        {
            Jump(); // Perform a jump
            jumpCooldownTimer = Time.time + UnityEngine.Random.Range(jumpIntervalMin, jumpIntervalMax); // Set a new jump cooldown timer
        }
    }
    ```

- **Obstacle Detection**: Enemies can detect obstacles in front of them to make decisions on movement and jumping.

    ```csharp
    private float obstacleDetectionDistance = 1.0f; // Distance to detect obstacles

    private bool IsObstacleInFront()
    {
        // Cast a ray in the forward direction to detect obstacles
        RaycastHit2D hit = Physics2D.Raycast(transform.position, Vector2.right * transform.localScale.x, obstacleDetectionDistance);

        // If an obstacle is detected, return true; otherwise, return false
        return hit.collider != null;
    }
    ```

- **Waypoints**: Enemies can follow a predefined path using waypoints for their AI movement.

    ```csharp
    private WayPoints[] wayPoints = new WayPoints[1]; // Waypoints for its AI to move
    private int wayPointPos = 0;

    private void FollowPath()
    {
        int thisPos = (wayPointPos + 1) % wayPoints.Length;

        // Calculate direction to the target
        Vector3 directionNotNormalized = wayPoints[thisPos].pos() - transform.position;
        Vector3 direction = directionNotNormalized.normalized;

        // Move left or right using the base class's "Move" method
        Move(Math.Sign(direction.x));

        if (Math.Sqrt(Math.Pow(directionNotNormalized.x, 2)) < Time.deltaTime * speed * 4) wayPointPos++;
    }
    ```

- **Attack**: Enemies have an attack mechanism with customizable damage and cooldown settings.

    ```csharp
    private int attackDamage = 10; // Damage dealt by the enemy (10 HP)
    private float attackCooldown = 2.0f; // Cooldown between attacks (2 seconds)
    private float lastAttackTime = 0.0f; // Time of the last attack 

    // Implement the attack method
    private void Attack()
    {
        // Check if the cooldown time has passed since the last attack
        if (Time.time - lastAttackTime >= attackCooldown)
        {
            // Perform the attack
            // You can add logic to instantiate or activate the enemy's weapon here
            if (weapon != null)
            {
                // Add code to activate the weapon or apply damage to the player
                // For example, weapon.SetActive(true);
                target.GetComponent<Player>().TakeDamage(attackDamage);
            }
            lastAttackTime = Time.time; // Update the last attack time
        }
    }
    ```
