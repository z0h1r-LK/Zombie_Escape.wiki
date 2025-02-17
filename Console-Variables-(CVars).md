**You will find here all CVars are exist in `zombie_escape.cfg` full description.**

## 💠 General CVars :

`mp_roundtime` :  
Time before round ended in minutes.
* Default: `8.0`
* Min: `0`
* Max: `500`
***
`mp_freezetime` :  
Freeze period at the beginning of rounds.
* Default: `10`
* Min: `0`
* Max: `500`
***
`mp_maxrounds` :
* Default: `0`
* `0`: To obey `mp_timelimit` (Time Left)
* `>=1` Maximum number of rounds to be played on a map.
***
`ze_required_players` :  
Number of the required players to starts the game (*Gamemodes*), If player not enough.  
To disabled that, Sets value 1 or 0.
* Default: `2`
* Disabled: `1` or `0`
* Min: `0`
* Max: `32`
***
`ze_painshockfree` :  
Prevent slowdown when a player takes damage.
* Default: `3`
* 0 = Disabled.
* 1 = Humans only.
* 2 = Zombies only.
* 3 = Humans and Zombies.
***
`ze_lasthuman_die` :  
When remains last human will be takes damage until died like Zombie Plague 4.3/5.0/6.2
* Default: `0`
* `0` = Gets infect.
* `1` = Takes damage.
***
`ze_block_kill` :
Block clients from sending command `kill` to server to avoid suicide.
* Default: `1`
* `0` = Allow.
* `1` = Block.
***
`ze_block_hp_ar_rdr` :  
Hide Health, Armor, Radar and Damage Icons for all clients.
* Default: `1`
* `0` = Show HUDs.
* `1` = Hide HUDs.
***
`ze_block_money` :  
Hide Money HUD for all clients.
* Default: `1`
* `0` = Show HUDs.
* `1` = Hide HUDs.
***
`ze_block_blood` :  
Prevent blood effects and decals for all clients, This also reduce messages sent to clients.
* Default: `0`
* `0` = Allow.
* `1` = Block.
***
`ze_block_MOTD` :  
Prevent appearing MOTD when player joined the server. Causes freeze or crashing games of some no-steam players. 
* Default: `1`
* `0` = Allow.
* `1` = Block.
***
`ze_block_hintmsg` :   
Prevent appearing Hint messages like Tutorial DHUDs, This also reduce messages sent to clients.
* Default: `1`
* `0` = Allow.
* `1` = Block.
***
`ze_block_tank` :  
Prevent a specific team from using Tank entities such as [`func_tank, func_tankmortar`, ...].
* `0` = Allow everybody.
* `1` = Block Zombies only.
* `2` = Block Humans only.
* `3` = Block everybody.
***
`ze_check_update` :
Checks from available update for the Mod from our server ([Forum](https://escapers-zone.net))  
**Attention:** This maybe freeze your server for 15s when startup or change the map, If FPS your server's weak, Required high FPS!
* Default: `0`
* `0` = Disabled.
* `1` = Enabled.
***

## 💠 Class: Humans 
**_This CVars works only when `ze_class_human_old.amxx` If plug-in enabled in `plugins-ze.ini`_**

`ze_human_health` :  
Human HP amount.
* `0` = Disabled (Let engine sets HP.)
* Min: `1`
* Max: `2147483647`
***
`ze_human_armor` :  
Human Armor amount (Shield).
* `0` = Disabled.
* Min: `1`
* Max: `2147483647`
***
`ze_human_gravity` :  
Human Gravity.
* `0` = Disabled.
* `value>800` = High Gravity.
* `value<800` = Low Gravity.
***
`ze_human_speed` :  
Static max speed, Speed will remain static and will not change when the player switches guns
* Default: `25.0`
* `0` = Disabled, Switch to CVar `ze_human_speed_factor`.
* `>0.0` = Static speed.
***
`ze_human_speed_factor` :  
Dynamic max speed, Speed will change when the player switches weapons. This means weapon speed + CVar value.  
**NOTE: Every weapon has a specific speed. This CVar will adds CVar speed value to the weapon's speed. Ex: Knife speed is 240, then (240 + 25 = 265). So the server will set 265 as the player's speed.**
* `0` = Disabled (Let engine sets speed).
* `>0.0` = Dynamic speed.
***

## 💠 Class: Human (Options) :  

`ze_human_weapon_strip` :  
Remove all weapons from Humans (Keep Knife Only).  
* Default: `1`
* `0` = Keep the Weapons.
* `1` = Strip the weapons.
***
`ze_human_shield` :  
Make armor act as a shield against Infection, It protects humans from zombie attacks. When a player takes damage from Zombies, It will affect the Armor.  
* Default: `1`
* `1` = Enabled.
* `2` = Disabled.
*** 

* **Rest of CVars coming...** 😊🙃