# Origin-Skript
# This is made for the plugin NotCredits. You can always use any other one by simply changing the placeholder to your economy.
# Dependencies: Skript, SkBee, vault, notcredits, luckperms.

command /origin:
    trigger:
        if world of player is "Survival1" or "world":
            originGUI(player)
        else if world of player is "Survival1_nether":
            send "&cJe kan hier geen origins gebruiken!" to player



on inventory click:
	if event-inventory = (metadata tag "originGUI" of player):
		cancel event
		if index of event-slot is 13:
			if {origin::%uuid of player%} is not "Chicken":
				if player has permission "skript.origin.chicken":
					set {origin::%uuid of player%} to "Chicken"
					send formatted "<#1565c0>&lᴏ<#176dca>&lʀ<#1875d4>&lɪ<#1a7ede>&lɢ<#1b86e8>&lɪ<#1d8ef2>&lɴ<#1e96fc>&lꜱ &8→ &aYou selected the &2ᴄʜɪᴄᴋᴇɴ&a origin!"
					setEffects(player)
				else:
					if {credits::%uuid of player%} < 500:
						close player's inventory
						send "<#1565c0>&lᴏ<#176dca>&lʀ<#1875d4>&lɪ<#1a7ede>&lɢ<#1b86e8>&lɪ<#1d8ef2>&lɴ<#1e96fc>&lꜱ &8→ &cYou don't have enough credits!"
					else:
						set {origin::%uuid of player%} to "Chicken"
						setEffects(player)
						send formatted "<#1565c0>&lᴏ<#176dca>&lʀ<#1875d4>&lɪ<#1a7ede>&lɢ<#1b86e8>&lɪ<#1d8ef2>&lɴ<#1e96fc>&lꜱ &8→ &aYou selected the &2ᴄʜɪᴄᴋᴇɴ&a origin!"
						console command "credits remove %player% 500"
						console command "lp user %player% permission set skript.origin.chicken true"
						close player's inventory
						wait 1 tick
						originGUI(player)
			else:
				close player's inventory
				send formatted "<#1565c0>&lᴏ<#176dca>&lʀ<#1875d4>&lɪ<#1a7ede>&lɢ<#1b86e8>&lɪ<#1d8ef2>&lɴ<#1e96fc>&lꜱ &8→ &cYou already have this origin selected!" to player
		else if index of event-slot is 14:
			if {origin::%uuid of player%} is not "Frog":
				if player has permission "skript.origin.frog":
					set {origin::%uuid of player%} to "Frog"
					send formatted "<#1565c0>&lᴏ<#176dca>&lʀ<#1875d4>&lɪ<#1a7ede>&lɢ<#1b86e8>&lɪ<#1d8ef2>&lɴ<#1e96fc>&lꜱ &8→ &aYou selected the &2ꜰʀᴏɢ&a origin!"
					setEffects(player)
				else:
					if {credits::%uuid of player%} < 500:
						close player's inventory
						send "<#1565c0>&lᴏ<#176dca>&lʀ<#1875d4>&lɪ<#1a7ede>&lɢ<#1b86e8>&lɪ<#1d8ef2>&lɴ<#1e96fc>&lꜱ &8→ &cYou don't have enough credits!"
					else:
						set {origin::%uuid of player%} to "Frog"
						setEffects(player)
						send formatted "<#1565c0>&lᴏ<#176dca>&lʀ<#1875d4>&lɪ<#1a7ede>&lɢ<#1b86e8>&lɪ<#1d8ef2>&lɴ<#1e96fc>&lꜱ &8→ &aYou selected the &2ꜰʀᴏɢ&a origin!"
						console command "credits remove %player% 500"
						console command "lp user %player% permission set skript.origin.frog true"
						close player's inventory
						wait 1 tick
						originGUI(player)
			else:
				close player's inventory
				send formatted "<#1565c0>&lᴏ<#176dca>&lʀ<#1875d4>&lɪ<#1a7ede>&lɢ<#1b86e8>&lɪ<#1d8ef2>&lɴ<#1e96fc>&lꜱ &8→ &cYou already have this origin selected!" to player
		else if index of event-slot is 21:
			if {origin::%uuid of player%} is not "Axolotl":
				if player has permission "skript.origin.axolotl":
					set {origin::%uuid of player%} to "Axolotl"
					send formatted "<#1565c0>&lᴏ<#176dca>&lʀ<#1875d4>&lɪ<#1a7ede>&lɢ<#1b86e8>&lɪ<#1d8ef2>&lɴ<#1e96fc>&lꜱ &8→ &aYou selected the &2ᴀxᴏʟᴏᴛʟ&a origin!"
					setEffects(player)
				else:
					if {credits::%uuid of player%} < 500:
						close player's inventory
						send "<#1565c0>&lᴏ<#176dca>&lʀ<#1875d4>&lɪ<#1a7ede>&lɢ<#1b86e8>&lɪ<#1d8ef2>&lɴ<#1e96fc>&lꜱ &8→ &cYou don't have enough credits!"
					else:
						set {origin::%uuid of player%} to "Axolotl"
						setEffects(player)
						send formatted "<#1565c0>&lᴏ<#176dca>&lʀ<#1875d4>&lɪ<#1a7ede>&lɢ<#1b86e8>&lɪ<#1d8ef2>&lɴ<#1e96fc>&lꜱ &8→ &aYou selected the &2ᴀxᴏʟᴏᴛʟ&a origin!"
						console command "credits remove %player% 500"
						console command "lp user %player% permission set skript.origin.axolotl true"
						close player's inventory
						wait 1 tick
						originGUI(player)
			else:
				close player's inventory
				send formatted "<#1565c0>&lᴏ<#176dca>&lʀ<#1875d4>&lɪ<#1a7ede>&lɢ<#1b86e8>&lɪ<#1d8ef2>&lɴ<#1e96fc>&lꜱ &8→ &cYou already have this origin selected!" to player
		else if index of event-slot is 22:
			if {origin::%uuid of player%} is not "Enderman":
				if player has permission "skript.origin.enderman":
					set {origin::%uuid of player%} to "Enderman"
					send formatted "<#1565c0>&lᴏ<#176dca>&lʀ<#1875d4>&lɪ<#1a7ede>&lɢ<#1b86e8>&lɪ<#1d8ef2>&lɴ<#1e96fc>&lꜱ &8→ &aYou selected the &2ᴇɴᴅᴇʀᴍᴀɴ&a origin!"
					setEffects(player)
				else:
					if {credits::%uuid of player%} < 1000:
						close player's inventory
						send "<#1565c0>&lᴏ<#176dca>&lʀ<#1875d4>&lɪ<#1a7ede>&lɢ<#1b86e8>&lɪ<#1d8ef2>&lɴ<#1e96fc>&lꜱ &8→ &cYou don't have enough credits!"
					else:
						set {origin::%uuid of player%} to "Enderman"
						setEffects(player)
						send formatted "<#1565c0>&lᴏ<#176dca>&lʀ<#1875d4>&lɪ<#1a7ede>&lɢ<#1b86e8>&lɪ<#1d8ef2>&lɴ<#1e96fc>&lꜱ &8→ &aYou selected the &2ᴇɴᴅᴇʀᴍᴀɴ&a origin!"
						console command "credits remove %player% 1000"
						console command "lp user %player% permission set skript.origin.enderman true"
						close player's inventory
						wait 1 tick
						originGUI(player)
			else:
				close player's inventory
				send formatted "<#1565c0>&lᴏ<#176dca>&lʀ<#1875d4>&lɪ<#1a7ede>&lɢ<#1b86e8>&lɪ<#1d8ef2>&lɴ<#1e96fc>&lꜱ &8→ &cYou already have this origin selected!" to player
		else if index of event-slot is 23:
			if {origin::%uuid of player%} is not "Witch":
				if player has permission "skript.origin.witch":
					set {origin::%uuid of player%} to "Witch"
					send formatted "<#1565c0>&lᴏ<#176dca>&lʀ<#1875d4>&lɪ<#1a7ede>&lɢ<#1b86e8>&lɪ<#1d8ef2>&lɴ<#1e96fc>&lꜱ &8→ &aYou selected the &2ᴡɪᴛᴄʜ&a origin!"
					setEffects(player)
				else:
					if {credits::%uuid of player%} < 1000:
						close player's inventory
						send "<#1565c0>&lᴏ<#176dca>&lʀ<#1875d4>&lɪ<#1a7ede>&lɢ<#1b86e8>&lɪ<#1d8ef2>&lɴ<#1e96fc>&lꜱ &8→ &cYou don't have enough credits!"
					else:
						set {origin::%uuid of player%} to "Witch"
						setEffects(player)
						send formatted "<#1565c0>&lᴏ<#176dca>&lʀ<#1875d4>&lɪ<#1a7ede>&lɢ<#1b86e8>&lɪ<#1d8ef2>&lɴ<#1e96fc>&lꜱ &8→ &aYou selected the &2ᴡɪᴛᴄʜ&a origin!"
						console command "credits remove %player% 1000"
						console command "lp user %player% permission set skript.origin.witch true"
						close player's inventory
						wait 1 tick
						originGUI(player)
			else:
				close player's inventory
				send formatted "<#1565c0>&lᴏ<#176dca>&lʀ<#1875d4>&lɪ<#1a7ede>&lɢ<#1b86e8>&lɪ<#1d8ef2>&lɴ<#1e96fc>&lꜱ &8→ &cYou already have this origin selected!" to player
		else if index of event-slot is 30:
			if {origin::%uuid of player%} is not "Blaze":
				if player has permission "skript.origin.blaze":
					set {origin::%uuid of player%} to "Blaze"
					send formatted "<#1565c0>&lᴏ<#176dca>&lʀ<#1875d4>&lɪ<#1a7ede>&lɢ<#1b86e8>&lɪ<#1d8ef2>&lɴ<#1e96fc>&lꜱ &8→ &aYou selected the &2ʙʟᴀᴢᴇ&a origin!"
					setEffects(player)
				else:
					if {credits::%uuid of player%} < 2000:
						close player's inventory
						send "<#1565c0>&lᴏ<#176dca>&lʀ<#1875d4>&lɪ<#1a7ede>&lɢ<#1b86e8>&lɪ<#1d8ef2>&lɴ<#1e96fc>&lꜱ &8→ &cYou don't have enough credits!"
					else:
						set {origin::%uuid of player%} to "Blaze"
						setEffects(player)
						send formatted "<#1565c0>&lᴏ<#176dca>&lʀ<#1875d4>&lɪ<#1a7ede>&lɢ<#1b86e8>&lɪ<#1d8ef2>&lɴ<#1e96fc>&lꜱ &8→ &aYou selected the &2ʙʟᴀᴢᴇ&a origin!"
						console command "credits remove %player% 2000"
						console command "lp user %player% permission set skript.origin.blaze true"
						close player's inventory
						wait 1 tick
						originGUI(player)
			else:
				close player's inventory
				send formatted "<#1565c0>&lᴏ<#176dca>&lʀ<#1875d4>&lɪ<#1a7ede>&lɢ<#1b86e8>&lɪ<#1d8ef2>&lɴ<#1e96fc>&lꜱ &8→ &cYou already have this origin selected!" to player
		else if index of event-slot is 31:
			if {origin::%uuid of player%} is not "Warden":
				if player has permission "skript.origin.warden":
					set {origin::%uuid of player%} to "Warden"
					send formatted "<#1565c0>&lᴏ<#176dca>&lʀ<#1875d4>&lɪ<#1a7ede>&lɢ<#1b86e8>&lɪ<#1d8ef2>&lɴ<#1e96fc>&lꜱ &8→ &aYou selected the &2ᴡᴀʀᴅᴇɴ&a origin!"
					setEffects(player)
				else:
					if {credits::%uuid of player%} < 2000:
						close player's inventory
						send "<#1565c0>&lᴏ<#176dca>&lʀ<#1875d4>&lɪ<#1a7ede>&lɢ<#1b86e8>&lɪ<#1d8ef2>&lɴ<#1e96fc>&lꜱ &8→ &cYou don't have enough credits!"
					else:
						set {origin::%uuid of player%} to "Warden"
						setEffects(player)
						send formatted "<#1565c0>&lᴏ<#176dca>&lʀ<#1875d4>&lɪ<#1a7ede>&lɢ<#1b86e8>&lɪ<#1d8ef2>&lɴ<#1e96fc>&lꜱ &8→ &aYou selected the &2ᴡᴀʀᴅᴇɴ&a origin!"
						console command "credits remove %player% 2000"
						console command "lp user %player% permission set skript.origin.warden true"
						close player's inventory
						wait 1 tick
						originGUI(player)
			else:
				close player's inventory
				send formatted "<#1565c0>&lᴏ<#176dca>&lʀ<#1875d4>&lɪ<#1a7ede>&lɢ<#1b86e8>&lɪ<#1d8ef2>&lɴ<#1e96fc>&lꜱ &8→ &cYou already have this origin selected!" to player
		else if index of event-slot is 12:
			close player's inventory
			set {origin::%uuid of player%} to "None"
			set scale attribute of player to 1
			set max health attribute of player to 20
			set water movement efficiency attribute of player to 0
			clear all the potion effects of player
		else if index of event-slot is 25:
			setEffects(player)
			send "<#1565c0>&lᴏ<#176dca>&lʀ<#1875d4>&lɪ<#1a7ede>&lɢ<#1b86e8>&lɪ<#1d8ef2>&lɴ<#1e96fc>&lꜱ &8→ &aEffects refreshed!"

function setEffects(p: player):
	clear all the potion effects of {_p}
	if {origin::%uuid of {_p}%} is "Chicken":
		set scale attribute of {_p} to 0.5
	else if {origin::%uuid of {_p}%} is "Frog":
		set scale attribute of {_p} to 0.7
		apply infinite potion of jump of tier 2 without particles to {_p}
	else if {origin::%uuid of {_p}%} is "Axolotl":
		set scale attribute of {_p} to 0.5
		apply infinite potion of water breathing of tier 1 without particles to {_p}
	else if {origin::%uuid of {_p}%} is "Enderman":
		set scale attribute of {_p} to 1.2
	else if {origin::%uuid of {_p}%} is "Witch":
		set scale attribute of {_p} to 1.1
		apply infinite potion of regeneration of tier 1 without particles to {_p}
	else if {origin::%uuid of {_p}%} is "Blaze":
		set scale attribute of {_p} to 1.2
		apply infinite potion of fire immunity of tier 1 without particles to {_p}
	else if {origin::%uuid of {_p}%} is "Warden":
		set scale attribute of {_p} to 1.5
		apply infinite potion of strength of tier 1 without particles to {_p}
		apply infinite potion of haste of tier 1 without particles to {_p}


function originGUI(p: player):
	set {credits::%uuid of {_p}%} to the placeholder "notcredits_credits" from {_p} parsed as integer
	set metadata tag "originGUI" of {_p} to chest inventory with 5 rows named "                 Origins"
	set slot (integers between 0 and 44) of metadata tag "originGUI" of {_p} to black stained glass pane named " "
	set slot (integers between 30 and 32) of metadata tag "originGUI" of {_p} to gray stained glass pane named " "
	set slot 12 of metadata tag "originGUI" of {_p} to player head with name "&c&lᴅᴇꜰᴀᴜʟᴛ ᴏʀɪɢɪɴ" with lore "&8ᴏʀɪɢɪɴ ᴛʏᴘᴇ", "", "&a✔ &fx1.0 Size" and "&c❌ &fNo Extra Powers", "", "&4⚠ &cYou will &nNOT&c get any credits back!", "" and "&e→ &n&lCLICK&e to select."
	set slot 4 of metadata tag "originGUI" of {_p} to book with name "Info" with lore "..." and "..."
	set slot 25 of metadata tag "originGUI" of {_p} to nether star named "&b&lʀᴇꜰʀᴇꜱʜ ᴇꜰꜰᴇᴄᴛꜱ" with lore "&8ɪɴᴛᴇʀᴀᴄᴛɪᴠᴇ ɪᴛᴇᴍ", "", "&fClick this button to refresh", "&fyour effects.", "" and "&e→ &n&lCLICK&e to refresh."
# TIER 1
	if {_p} has permission "skript.origin.chicken":
		set slot 13 of metadata tag "originGUI" of {_p} to player head with name "&7&lᴄʜɪᴄᴋᴇɴ ᴏʀɪɢɪɴ" with lore "&a✔ ᴜɴʟᴏᴄᴋᴇᴅ", "", "&a✔ &fx0.5 Size" and "&a✔ &fNo Fall Damage", "" and "&e→ &n&lCLICK&e to activate." with nbt from "{""minecraft:profile"":{id:[I;-863555920,479085043,-2114480269,-169370634],properties:[{name:""textures"",value:""eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNThjMjMxYmY0NjRmOWE2YzY3ODZhMjJhNGQxMTllYTVlNTA1NzYyNGM1YTM5MTQ3MGQzNWZhMmI2ZmZhNTE4MyJ9fX0=""}]}}"
	else:
		set slot 13 of metadata tag "originGUI" of {_p} to player head with name "&7&lᴄʜɪᴄᴋᴇɴ ᴏʀɪɢɪɴ" with lore "&c❌ ʟᴏᴄᴋᴇᴅ", "", "&a✔ &fx0.5 Size" and "&a✔ &fNo Fall Damage", "", "&b⛃ &fCredits: &b500", "" and "&e→ &n&lCLICK&e to purchase." with nbt from "{""minecraft:profile"":{id:[I;-863555920,479085043,-2114480269,-169370634],properties:[{name:""textures"",value:""eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNThjMjMxYmY0NjRmOWE2YzY3ODZhMjJhNGQxMTllYTVlNTA1NzYyNGM1YTM5MTQ3MGQzNWZhMmI2ZmZhNTE4MyJ9fX0=""}]}}"
	if {_p} has permission "skript.origin.frog":
		set slot 14 of metadata tag "originGUI" of {_p} to player head with name "<##70e000>&lꜰʀᴏɢ ᴏʀɪɢɪɴ" with lore "&a✔ ᴜɴʟᴏᴄᴋᴇᴅ", "", "&a✔ &fx0.7 Size" and "&a✔ &fJump Boost", "" and "&e→ &n&lCLICK&e to activate." with nbt from "{""minecraft:profile"":{id:[I;-863555920,479085043,-2114480269,-169370634],properties:[{name:""textures"",value:""eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNjE1N2YxOWRhMDc3YTNkZjQ5YjI5MjVmYjZlOGI0MDAyMjJiYTZlNTU5ZTg2ODE1ZjliMjk2ZDllOTY2N2RkNyJ9fX0=""}]}}"
	else:
		set slot 14 of metadata tag "originGUI" of {_p} to player head with name "<##70e000>&lꜰʀᴏɢ ᴏʀɪɢɪɴ" with lore "&c❌ ʟᴏᴄᴋᴇᴅ", "", "&a✔ &fx0.7 Size" and "&a✔ &fJump Boost", "", "&b⛃ &fCredits: &b500", "" and "&e→ &n&lCLICK&e to purchase." with nbt from "{""minecraft:profile"":{id:[I;-863555920,479085043,-2114480269,-169370634],properties:[{name:""textures"",value:""eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNjE1N2YxOWRhMDc3YTNkZjQ5YjI5MjVmYjZlOGI0MDAyMjJiYTZlNTU5ZTg2ODE1ZjliMjk2ZDllOTY2N2RkNyJ9fX0=""}]}}"
	if {_p} has permission "skript.origin.axolotl":
		set slot 21 of metadata tag "originGUI" of {_p} to player head with name "&d&lᴀxᴏʟᴏᴛʟ ᴏʀɪɢɪɴ" with lore "&a✔ ᴜɴʟᴏᴄᴋᴇᴅ", "", "&a✔ &fx0.5 Size" and "&a✔ &fWater Breathing", "" and "&e→ &n&lCLICK&e to activate." with nbt from "{""minecraft:profile"":{id:[I;-863555920,479085043,-2114480269,-169370634],properties:[{name:""textures"",value:""eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNDE0OWRjOWU0MWQ3ZDQ4OTQyZmFhYjZmYzNhNWIyYjMyODE1ZWE3N2FjZThkMTZhNzA5MTYyODI2ZDU4NjJlZiJ9fX0=""}]}}"
	else:
		set slot 21 of metadata tag "originGUI" of {_p} to player head with name "&d&lᴀxᴏʟᴏᴛʟ ᴏʀɪɢɪɴ" with lore "&c❌ ʟᴏᴄᴋᴇᴅ", "", "&a✔ &fx0.5 Size" and "&a✔ &fWater Breathing", "", "&b⛃ &fCredits: &b500", "" and "&e→ &n&lCLICK&e to purchase." with nbt from "{""minecraft:profile"":{id:[I;-863555920,479085043,-2114480269,-169370634],properties:[{name:""textures"",value:""eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNDE0OWRjOWU0MWQ3ZDQ4OTQyZmFhYjZmYzNhNWIyYjMyODE1ZWE3N2FjZThkMTZhNzA5MTYyODI2ZDU4NjJlZiJ9fX0=""}]}}"
# TIER 2
	if {_p} has permission "skript.origin.enderman":
		set slot 22 of metadata tag "originGUI" of {_p} to player head with name "<##6e44ff>&lᴇɴᴅᴇʀᴍᴀɴ ᴏʀɪɢɪɴ" with lore "&a✔ ᴜɴʟᴏᴄᴋᴇᴅ", "", "&a✔ &fx1.2 Size" and "&a✔ &fTeleport By Clicking", "" and "&e→ &n&lCLICK&e to activate." with nbt from "{""minecraft:profile"":{id:[I;-863555920,479085043,-2114480269,-169370634],properties:[{name:""textures"",value:""eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvOGUxZTA1OTVkZGM0Mjk1Y2Q2ODA2ZDAyODc3MzVkZWZmYTNhMjVkY2E0Zjk2ZjZjY2UzMjZjM2MzMmY2MjlkMCJ9fX0=""}]}}"
	else:
		set slot 22 of metadata tag "originGUI" of {_p} to player head with name "<##6e44ff>&lᴇɴᴅᴇʀᴍᴀɴ ᴏʀɪɢɪɴ" with lore "&c❌ ʟᴏᴄᴋᴇᴅ", "", "&a✔ &fx1.2 Size" and "&a✔ &fTeleport By Clicking", "", "&b⛃ &fCredits: &b1,000", "" and "&e→ &n&lCLICK&e to purchase." with nbt from "{""minecraft:profile"":{id:[I;-863555920,479085043,-2114480269,-169370634],properties:[{name:""textures"",value:""eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvOGUxZTA1OTVkZGM0Mjk1Y2Q2ODA2ZDAyODc3MzVkZWZmYTNhMjVkY2E0Zjk2ZjZjY2UzMjZjM2MzMmY2MjlkMCJ9fX0=""}]}}"
	if {_p} has permission "skript.origin.witch":
		set slot 23 of metadata tag "originGUI" of {_p} to player head with name "<##c86bfa>&lᴡɪᴛᴄʜ ᴏʀɪɢɪɴ" with lore "&a✔ ᴜɴʟᴏᴄᴋᴇᴅ", "", "&a✔ &fx1.1 Size" and "&a✔ &fRegeneration", "" and "&e→ &n&lCLICK&e to activate." with nbt from "{""minecraft:profile"":{id:[I;-863555920,479085043,-2114480269,-169370634],properties:[{name:""textures"",value:""eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvOGFhOTg2YTZlMWMyZDg4ZmYxOThhYjJjMzI1OWU4ZDI2NzRjYjgzYTZkMjA2Zjg4M2JhZDJjOGFkYTgxOSJ9fX0=""}]}}"
	else:
		set slot 23 of metadata tag "originGUI" of {_p} to player head with name "<##c86bfa>&lᴡɪᴛᴄʜ ᴏʀɪɢɪɴ" with lore "&c❌ ʟᴏᴄᴋᴇᴅ", "", "&a✔ &fx1.1 Size" and "&a✔ &fRegeneration", "", "&b⛃ &fCredits: &b1,000", "" and "&e→ &n&lCLICK&e to purchase." with nbt from "{""minecraft:profile"":{id:[I;-863555920,479085043,-2114480269,-169370634],properties:[{name:""textures"",value:""eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvOGFhOTg2YTZlMWMyZDg4ZmYxOThhYjJjMzI1OWU4ZDI2NzRjYjgzYTZkMjA2Zjg4M2JhZDJjOGFkYTgxOSJ9fX0=""}]}}"
# TIER 3
	if {_p} has permission "skript.origin.blaze":
		set slot 30 of metadata tag "originGUI" of {_p} to player head with name "&6&lʙʟᴀᴢᴇ ᴏʀɪɢɪɴ" with lore "&a✔ ᴜɴʟᴏᴄᴋᴇᴅ", "", "&a✔ &fx1.2 Size" and "&a✔ &fFire Resistance" and "&a✔ &fAuto Smelt", "" and "&e→ &n&lCLICK&e to activate." with nbt from "{""minecraft:profile"":{id:[I;-863555920,479085043,-2114480269,-169370634],properties:[{name:""textures"",value:""eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvMTgwNDZkMzhhOTdjOTFmNTk5NDllYTc0MmVmZDc0ODI3Y2NlZGVmZTk4NTI4NTUyY2QzMjdiNGI2MWMzOWI1ZiJ9fX0=""}]}}"
	else:
		set slot 30 of metadata tag "originGUI" of {_p} to player head with name "&6&lʙʟᴀᴢᴇ ᴏʀɪɢɪɴ" with lore "&c❌ ʟᴏᴄᴋᴇᴅ", "", "&a✔ &fx1.2 Size" and "&a✔ &fFire Resistance" and "&a✔ &fAuto Smelt", "", "&b⛃ &fCredits: &b2,000", "" and "&e→ &n&lCLICK&e to purchase." with nbt from "{""minecraft:profile"":{id:[I;-863555920,479085043,-2114480269,-169370634],properties:[{name:""textures"",value:""eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvMTgwNDZkMzhhOTdjOTFmNTk5NDllYTc0MmVmZDc0ODI3Y2NlZGVmZTk4NTI4NTUyY2QzMjdiNGI2MWMzOWI1ZiJ9fX0=""}]}}"
	if {_p} has permission "skript.origin.warden":
		set slot 31 of metadata tag "originGUI" of {_p} to player head with name "<##38a3a5>&lᴡᴀʀᴅᴇɴ ᴏʀɪɢɪɴ" with lore "&a✔ ᴜɴʟᴏᴄᴋᴇᴅ", "", "&a✔ &fx1.5 Size" and "&a✔ &fStrength" and "&a✔ &fHaste", "" and "&e→ &n&lCLICK&e to activate." with nbt from "{""minecraft:profile"":{id:[I;-863555920,479085043,-2114480269,-169370634],properties:[{name:""textures"",value:""eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvOGZhYzgzNTg0OTdmNDhlN2QwZGY0NWQ3MTBjMWNlOGI3ZTk1NjZlMmE2ZGY0NDU5Njc5ODRlODFmN2Q3NDcyOSJ9fX0=""}]}}"
	else:
		set slot 31 of metadata tag "originGUI" of {_p} to player head with name "<##38a3a5>&lᴡᴀʀᴅᴇɴ ᴏʀɪɢɪɴ" with lore "&c❌ ʟᴏᴄᴋᴇᴅ", "", "&a✔ &fx1.5 Size" and "&a✔ &fStrength" and "&a✔ &fHaste", "", "&b⛃ &fCredits: &b2,000", "" and "&e→ &n&lCLICK&e to purchase." with nbt from "{""minecraft:profile"":{id:[I;-863555920,479085043,-2114480269,-169370634],properties:[{name:""textures"",value:""eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvOGZhYzgzNTg0OTdmNDhlN2QwZGY0NWQ3MTBjMWNlOGI3ZTk1NjZlMmE2ZGY0NDU5Njc5ODRlODFmN2Q3NDcyOSJ9fX0=""}]}}"

	#set slot 12 of metadata tag "originGUI" of {_p} to player head with name "&2&lᴢᴏᴍʙɪᴇ ᴏʀɪɢɪɴ" with lore "&8ᴏʀɪɢɪɴ ᴛʏᴘᴇ", "", "&a✔ &fx1.0 Size" and "&a✔ &fInfinite Saturation" with nbt from "{""minecraft:profile"":{id:[I;-863555920,479085043,-2114480269,-169370634],properties:[{name:""textures"",value:""eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNzRiYmVhZTUwNjZkYTE1YWMxMGI2ZTdiZDRkZDNkMTdiNzkzODY0MmFlZGE0MjZjMWE2NWUwMTZlYzkwMWE1ZCJ9fX0=""}]}}"
	open (metadata tag "originGUI" of {_p}) to {_p}


placeholderapi placeholder with the prefix "skriptorigins":
	if the identifier is "name":
		set the result to "%{origin::%uuid of player%}%"

on damage:
	damage was caused by fall
	{origin::%uuid of victim%} = "Chicken"
	cancel event

on block break:
	player's gamemode = survival
	if event-block is copper ore, deepslate copper ore, iron ore, deepslate iron ore, ancient debris, gold ore or deepslate gold ore:
		if {origin::%uuid of player%} is "Blaze":
			#draw 1 of small_flame particle at location of event-block
			draw 5 lava at the event-block to the player
			set {_t} to random integer between 1 and level of fortune of the player's tool ? 1
			if event-block is copper ore or deepslate copper ore:
				cancel drops of items
				drop {_t} of copper ingot at event-block
			if event-block is iron ore or deepslate iron ore:
				cancel drops of items
				drop {_t} of iron ingots at event-block
			if event-block is gold ore or deepslate gold ore:
				cancel drops of items
				drop {_t} of gold ingot at event-block
			if event-block is ancient debris:
				cancel drops of items
				drop {_t} of netherite scrap at event-block

on right click:
	event-player is sneaking:
		player's held item is air
		if {origin::%uuid of player%} is "Enderman":
			if difference between now and {endermanorigin::%player's uuid%::cooldown} is less than 9 seconds:
				send "<#6e44ff>&lᴛ<#7b4cff>&lᴇ<#8754ff>&lʟ<#945cff>&lᴇ<#a165ff>&lᴘ<#ae6dff>&lᴏ<#ba75ff>&lʀ<#c77dff>&lᴛ &8→ &cAbility is on cooldown!" to player
			else:
				cancel event
				set {_loc} to location above targeted block
				if block above location of targeted block is air:
					send "<#6e44ff>&lᴛ<#7b4cff>&lᴇ<#8754ff>&lʟ<#945cff>&lᴇ<#a165ff>&lᴘ<#ae6dff>&lᴏ<#ba75ff>&lʀ<#c77dff>&lᴛ &8→ &aWoah! You teleported!" to event-player
					teleport player to {_loc}
					draw 50 glow at {_loc} to the event-player
					play sound "entity.enderman.teleport" to player
					set player block interaction range attribute of event-player to 4.5
					set {endermanorigin::%player's uuid%::cooldown} to now
				else:
					send "<#6e44ff>&lᴛ<#7b4cff>&lᴇ<#8754ff>&lʟ<#945cff>&lᴇ<#a165ff>&lᴘ<#ae6dff>&lᴏ<#ba75ff>&lʀ<#c77dff>&lᴛ &8→ &cTeleport location not safe!" to event-player


on sneak toggle:
	{origin::%uuid of player%} is "Enderman"
	if player is not sneaking:
		set player block interaction range attribute of event-player to 16
	else:
		set player block interaction range attribute of event-player to 4.5

command /resetorigin <player>:
	executable by: console
	trigger:
		delete {origin::%uuid of arg-1%}
		set scale attribute of arg-1 to 1
		console command "lp user %arg-1% permission set skript.origin.chicken false"
		console command "lp user %arg-1% permission set skript.origin.frog false"
		console command "lp user %arg-1% permission set skript.origin.axolotl false"
		console command "lp user %arg-1% permission set skript.origin.enderman false"
		console command "lp user %arg-1% permission set skript.origin.witch false"
		console command "lp user %arg-1% permission set skript.origin.blaze false"
		console command "lp user %arg-1% permission set skript.origin.warden false"
		send "ok;%arg-1%;*"
