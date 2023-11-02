# [Item](https://github.com/WillUniRal/Uni-Game/blob/main/Assets/Scripts/Environment/Items/Item.cs) Class

```csharp
public class Item : MonoBehaviour
{
    private enum ItemType
    {
        gun,
        regenPotion,
        shieldPotion,
        spellOfJump,
        spellOfSpeed,
        spellOfInvisibility
    }

    [SerializeField] private ItemType type;

    private void OnTriggerEnter2D(Collider2D collision)
    {
        if (collision.gameObject.tag == "Player")
        {
            Player player = collision.gameObject.GetComponent<Player>();
            if (player == null) return;
            
            switch (type)
            { 
                case ItemType.gun:
                    player.PickUpGun();
                    break;
                case ItemType.regenPotion:
                    player.ApplyRegen(5f);
                    break;
                case ItemType.spellOfJump:
                    player.ApplyJumpBoost(5f);
                    break;
                case ItemType.spellOfSpeed:
                    player.ApplySpeedBoost(5f);
                    break;
                case ItemType.spellOfInvisibility:
                    player.ApplyInvisibility(5f);
                    break;
            }
            Destroy(gameObject);
            Destroy(this);
        }
    }
}
```

This "Item" class represents in-game items that the player can pick up, affecting their abilities.

# Player Class Power-Ups

Im not a fan of the way I (Will R) implemented the Powerups, they should have had their own class that always has a duration and options can be changed with bools allowing different behaviors There could have also been functions in that class that get called after every specified amount of seconds.
In the "Player" class, power-ups are managed through various methods:

## Speed Boost

```csharp
private void SpeedBoost()
{
    // Handle speed boost
    if (speedBoostDuration > 0.0f)
    {
        // Apply speed boost
        speed = baseSpeed * speedBoostMultiplier;
        speedBoostDuration -= Time.deltaTime;

        // Check if speed boost has ended
        if (speedBoostDuration <= 0.0f)
        {
            // Restore normal speed
            speed = baseSpeed;
        }
    }
}
```

## Jump Boost

```csharp
private void JumpBoost()
{
    if (jumpBoostDuration > 0.0f)
    {
        jumpForce = baseJumpForce * jumpBoostMultiplier;
        jumpBoostDuration -= Time.deltaTime;

        if (jumpBoostDuration <= 0.0f)
        {
            jumpForce = baseJumpForce;
        }
    }
}
```

## Regeneration

```csharp
private void Regen()
{
    if (regenDuration > 0.0f)
    {
        float regenDelta = regenDuration;
        regenDuration -= Time.deltaTime;
        if (regenDuration % 0.5 > 0.4f && regenDelta % 0.5 < 0.1f)
        {
            HP = Math.Min(regenHpAmount + HP, 100);
        }
    }
}
```

## Invisibility

```csharp
private void Invis()
{
    if (invisDuration > 0.0f)
    {
        invisDuration -= Time.deltaTime;
        if (invisDuration <= 0.0f)
        {
            gameObject.GetComponent<SpriteRenderer>().color = new Color(1f, 1f, 1f, 1f);
            invis = false;
        }
    }
}

// Apply invisibility to the player
public void ApplyInvisibility(float duration)
{
    invis = true;
    invisDuration = duration;
    gameObject.GetComponent<SpriteRenderer>().color = new Color(1f, 1f, 1f, 1f / 4);
}
```

These methods control power-up effects for the player, enhancing their gameplay experience.
