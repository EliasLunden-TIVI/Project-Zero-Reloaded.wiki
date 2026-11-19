## Basics

>[!NOTE]
> This page is early WIP

<img width="270" height="250" alt="image" src="https://github.com/user-attachments/assets/15bef9db-75b7-43a8-b33d-dcbf9f6aec6b" />


NPC's consist of area2D nodes that trigger different types of systems:


### Hurtbox:

Each NPC has a Hurtbox, which serves as the area that the NPC can be hit in.

- The hurtbox is connected to NPC_Core through an `_on_area_entered()` function that checks if an entering area is in the group "Projectile" and has the function "Get_Damage" which transmits a projectiles damage to the NPC.

```GDscript

# When something enter the collision area
func _on_npc_hurtbox_torso_area_entered(area: Area2D) -> void:
	if area.is_in_group("Projectile"):
		if area.has_method("Get_Damage"):
			# GET DAMAGE FROM PROJECTILE
			var Damage: int = area.Get_Damage()
			Take_Damage(Damage)
	

func Take_Damage(Damage):
	if State != "Dead":
		Health -= Damage
		
		if Health <= 0:
			Die()
		
			#print_debug("NPC killed")
			
		if target_visible == false:	
			
			target = $"../Player"
			Turning_To_Target = true # Start turning toward player

```

- Each NPC has their own health variable (100 by default).
- If an NPC's health reaches `0`, the NPC dies and stops all functions.
- If the NPC lives after the attack, the NPC turns around to face the player.


## View area

The view area manages the line of sight of the NPC. 

- If the player moves in front of the view area, the NPC triggers a Raycast to check line of sight..
- If the Raycast hits an object in the way, the player isn't detected.
- If the Raycast hits the player, the player is detected, and the NPC starts their combat/navigation loop. 

