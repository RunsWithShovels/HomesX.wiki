The basic commands for HomesX are as follows:
* **[/home](#home-command)**
* **[/sethome](#sethome-command)**
* **[/delhome](#delhome-command)**
* **[/homelist](#homelist-command)**
* **[/hxreload](#hxreload-command)**

***


### Home Command
There are three different variations in the format of the home command.

The first is the basic usage form: **/home**
* This format is used for players that only have access to set and have one homeset.
* This format is affected by the home-cooldown timer.
* The permission to use this is **hx.home**

The second form of the command is: **/home HOMENAME** 
* This format is used for players that have access to set and have multiple homesets.
* This format is affected by the home-cooldown timer.
* The permission to use this is **hx.home.multiple**

The third form of the command is: **/home -o PLAYER HOMENAME** 
* This format is used for players that have access to teleport to other players homesets.
* Access to this command format should be given to staff only. 
* It has no cooldown timer, or teleport delay timer attached to it.
* The permission to use this is **hx.home.other**

***

### Sethome Command
There are three different variations in the format of the sethome command.

The first is the basic usage form: **/sethome** 
* This format is used for players that only have access to set and have one homeset.
* This format is affected by the sethome-cooldown timer.
* The permission to use this is **hx.sethome**

The second form of the command is: **/sethome HOMENAME** 
* This format is used for players that have access to set and have multiple homesets.
* This format is affected by the sethome-cooldown timer.
* The permission to use this is **hx.sethome.multiple**
* In addition the the above permission the player must have a custom permission to set the allowable amount of homesets they can have.
* This is done by the following: If you want the player to have **5 homesets** you would give them the permission **hx.sethome.multiple.5**

The third form of the command is: **/sethome -o PLAYER HOMENAME** 
* This format is used for players that have access to set other players homesets.
* Access to this command format should be given to staff only. 
* It has no cooldown timer, or teleport delay timer attached to it.
* The permission to use this is **hx.sethome.other**

***

### Delhome Command
There are two different variations in the format of the delhome command.

The first is the basic usage form: **/home HOMENAME**
* This format is used by all players regardless of single or multiple homeset permissions.
* This command is not affected by a cooldown timer.
* The permission to use this is **hx.delhome**

The second form of the command is: **/home -o PLAYER HOMENAME** 
* This format is used for players that have access to delete other players homesets.
* Access to this command format should be given to staff only. 
* It has no cooldown timer, or teleport delay timer attached to it.
* The permission to use this is **hx.delhome.other**

***

### Homelist Command
There are two different variations in the format of the homelist command.

The first is the basic usage form: **/homelist**
* This command displays as list of the player's homes.
* This format is used by all players regardless of single or multiple homeset permissions.
* This command is not affected by a cooldown timer.
* The permission to use this is **hx.homelist**

The second is the basic usage form: **/homelist PLAYER**
* This command displays as list of the target player's homes.
* This format is used by all players regardless of single or multiple homeset permissions.
* This command is not affected by a cooldown timer.
* The permission to use this is **hx.homelist.other**

***

### Hxreload Command

The usage of this command is: **/hxreload**
* This command reloads the config.yml and messages.yml file.
* The permission to use this is **hx.reload**