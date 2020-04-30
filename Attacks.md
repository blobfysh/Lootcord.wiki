## How to attack another player
You can attack other players by using a weapon on them. This is done with the `use` command, ex. `t-use rock @blobfysh` would attack blobfysh with a rock.

When you attack, you will receive an attack cooldown based on the weapon you used to attack, you can check how long the weapon's cooldown is with the `item` command, ex. `t-item rock` to see how long an attack cooldown would be when using a rock.

Note that guns have a chance of breaking, if they do break you will receive the items that weapon recycles into. You can see what a gun recycles into with the `item` command.

![](https://cdn.discordapp.com/attachments/542248243313246208/705335407704932382/recyclesTo.png)

## Random Attacks
You can attack random players by specifying random instead of a player mention. ex. `t-use rock random` will attack a random active player with a rock.

![](https://cdn.discordapp.com/attachments/542248243313246208/705335737989464144/useWeapon.png)

If you manage the server, you can force all attacks to be random with the `togglerandomonly` command, you can check all server settings available to you with the `serversettings` command.

![](https://cdn.discordapp.com/attachments/542248243313246208/705336001157136455/unknown.png)

## Ammunition
Many weapons require ammunition to fire, you can check what ammo a weapon uses with the `item` command:

![](https://cdn.discordapp.com/attachments/542248243313246208/705332788043186307/ammoUsed.png)

You may have noticed that there are multiple types of ammo for a single weapon, this is because different ammo deals different damage. 

### Weapon Base Damage + Ammo Damage = Total Damage

If you have two ammo types in your inventory, the best will automatically be used when firing a weapon **unless** you set a preferred ammo type with the `setammo` command, ex. `t-setammo 7.62_fmj` would force use `7.62_fmj` even if you had `7.62_7n23` in your inventory at the time of firing.