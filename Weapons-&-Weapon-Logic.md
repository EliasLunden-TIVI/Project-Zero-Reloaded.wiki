# Logic

## Reloading

There are different types of reloads, depending on player input and the state of the weapon.

| Type | Condition | Effect |
|---|---|---|
| Retention | Weapon is fully loaded | Slow, saves remaining ammo |
| Empty | Weapon is fully empty | Faster than retention, slower than Emmergency |
| Emmergency | Weapon is empty but chambered | Fastest reload, discards all ammo |

## Weapon data:

Weapon data is loaded and saved into a `Dictionary` that holds values for all weapons in the game.

- These values are loaded and referenced when needed during gameplay.

### Weapon stats:

| Statistic | Explanation |
|---|---|
| Caliber | What type of ammo the weapon uses |
| Fire Rate | How long the delay between shots is |
| Recoil | How much firing the weapon affects the accuracy cone |
|Recoil recovery | How long it takes to reset accuracy after firing |
| Capacity | How many bullets are in a single magazine |
| Reload Speed | How long reloading the weapon takes |

>[!NOTE]
> Recoil and Recoil recovery stats are not yet implemented in the game.

### Stat tracking: 

**Example:**

```GDscript
const WEAPONS = {
	"92FSX": {
		"fire_rate": 0.2,
		"fire_mode": 1,
		"capacity": 15,
		"reload_speed": 2,
		"reload_type": "magazine",
		"ammo_type": "lightAmmo",
		"max_spread": 3, 
		"projectile_count": 1,
		"projectile": preload("res://Resources/Weapons/Projectiles/Projectile_9x19.tscn")
	},


```

## Projectiles

Weapons fire different projectile types with different characteristics. The bullet type is usually referred to as "Caliber".

- Projectile manages weapon damage independently from the weapon itself.
- Statistics like weapon spread are managed by the weapon independently from the projectile.

### Projectile stats:

| Type | Effect |
|---|---|
| Damage | How much damage the projectile causes to NPCs and the environment |
| Penetration | How well the projectile penetrates enemy armor and the environment |
| Velocity | How fast the projectile moves | 
| Projectile Count | How many projectiles are there in one bullet |

>[!NOTE]
> Penetration stats are not yet implemented in the game.

### Stat tracking:

Projectile values, similarly to weapon values, are tracked through a dictionary.

**Example:**

```GDscript

const CALIBERS = {
	"9x19mm": {
		"damage": 25,
		"velocity": 150,
		"penetration": 2,
		"projectilecount": 1
	},
	
	"4.6x30mm": {
		"damage": 20,
		"velocity": 250,
		"penetration": 3,
		"projectilecount": 1
	}
}

```


# Weapons

## Handgun

Handguns are quick and nimble weapons, but use weaker ammunition and are less accurate than long-guns.

### 92FSX

_One of the original "Wonder nine" handguns, the 92FS has been used by multiple different militaries, police forces and organizations during its long lifetime. This weapon is a model X variant, having improved ergonomics, tritium sights, a full sized frame with a picattiny rail, a milled slide for optics, and an threaded barrel for muzzle devices._

#### Gallery

![alt](https://github.com/EliasLunden-TIVI/Project-Zero-Reloaded/blob/cb55139bfb130b234a5b9f8f08411495ec515db3/Textures/Weapons/92FSX/GUI/92FSX.png)

#### Statistics

| Statistic | Stat | Explanation |
|---|---|---|
| Caliber | 9x19mm | What type of ammo the weapon uses |
| Fire Rate | 0.15/s | How long the delay between shots is |
| Recoil | 5° | How much firing the weapon affects accuracy cone |
|Recoil recovery | 0.3s | How long does it take to reset accuracy after firing |
| Capacity | 15 | How many bullets are in a single magazine |
| Reload Speed | 2s | How long reloading the weapon takes |

## Submachinegun

Submachineguns are compact automatic weapons intented for close range combat. They lack in stopping power compared to rifles.

### SPS-7 

_The picturesque special forces submachinegun, developed after the need for a compact weapon capable of penetrating most bodyarmor. The SPS-7 features the specialized 4.6x30mm caliber ammunition designed to defeat bodyarmor. The weapon has extensive customization capabilities, featuring multiple picatinny rails and an threaded barrel._

#### Gallery

![alt](https://github.com/EliasLunden-TIVI/Project-Zero-Reloaded/blob/cb55139bfb130b234a5b9f8f08411495ec515db3/Textures/Weapons/SPS-7/GUI/SPS-7.png)

#### Statistics

| Statistic | Stat | Explanation |
|---|---|---|
| Caliber | 4.6x30mm | What type of ammo the weapon uses |
| Fire Rate | 0.1/s | How long the delay between shots is |
| Recoil | 4.5° | How much firing the weapon affects accuracy cone |
| Recoil recovery | 0.3s | How long does it take to reset accuracy after firing |
| Capacity | 30 | How many bullets are in a single magazine |
| Reload Speed | 2.5s | How long reloading the weapon takes |

## Shotgun

Submachineguns are compact automatic weapons intented for close range combat. They lack in stopping power compared to rifles.

### 870TS 

_The standardized shotgun platform used internationally by civilians, law-enforcement, militaries and contractors alike. The 870 uses a sturdy, but light polymer and machined steel construction. Being the frontrunner in reliability and modularity compared to other platforms, the 870TS is also capable of firing different types of shotgun ammunition, ranging from less lethal beanbag rounds to incendiary magnesium loads._

#### Gallery

<img width="1600" height="400" alt="870TS-Side 1" src="https://github.com/user-attachments/assets/abd11aaa-d4a5-49c8-9783-f0a85d38cabb" />

#### Statistics

| Statistic | Stat | Explanation |
|---|---|---|
| Caliber | 12x70 | What type of ammo the weapon uses |
| Fire Rate | 1/s | How long the delay between shots is |
| Recoil | 10° | How much firing the weapon affects accuracy cone |
| Recoil recovery | 0.8s | How long does it take to reset accuracy after firing |
| Capacity | 6 | How many bullets are in a single magazine |
| Reload Speed | 1s/Shell | How long reloading the weapon takes |