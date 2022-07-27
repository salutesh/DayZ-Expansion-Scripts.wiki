For more consistent and reliable explosion damage to items, the Expansion damage system can be enabled and will be used in addition to the vanilla damage system.

### **`Enabled`**

Bool.

Turn the whole system on/off (default enabled if using Expansion Basebuilding).

### **`CheckForBlockingObjects`**

Bool.

Whether to check if an object (building or large item) is blocking the path from the explosion source to the target (default enabled). When turning this off, the only determining factor for explosion damage is distance between explosion source and target, regardless if there are any objects in between.

### **`ExplosionTargets`**

Array (string).

List of config or script classnames that should use the Expansion explosion damage system (default `["ExpansionBaseBuilding", "ExpansionSafeBase"]` if using Expansion Basebuilding). **Note** that these are not explosives, but items that should receive the damage!

### **`ExplosiveProjectiles`**

Map (string).

Classnames of explosive projectiles mapped to their respective explosive ammo (e.g. `{"Bullet_40mm_Explosive": "Explosion_40mm_Ammo"}`).
This is needed for some vanilla projectiles like the M79 explosive grenade.

***

Example configuration:

```json
{
    "m_Version": 1,
    "Enabled": 1,
    "CheckForBlockingObjects": 1,
    "ExplosionTargets": [
        "ExpansionBaseBuilding",
        "ExpansionSafeBase"
    ],
    "ExplosiveProjectiles": {
        "Bullet_40mm_Explosive": "Explosion_40mm_Ammo"
    }
}
```