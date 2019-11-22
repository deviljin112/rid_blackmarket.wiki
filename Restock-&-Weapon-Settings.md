# Restock & Weapon Settings

### Refill Settings

```Config.Refill_stock = true```
* With this set to TRUE, Your stock will refill when server restart/script restart occurs.
* Set this to FALSE to disable this whole module completely.

`Config.Pistol_stock` `Config.Shotgun_stock` `Config.Smg_stock` `Config.Rifle_stock` `Config.Sniper_stock` `= math.random(#,#)`
* Here you can choose the amount of guns to restock, if Config.Refill_stock is enabled.
* You can either use `math.random(#,#)` to generate a random amount between the 2 numbers of your choosing
* Or use a static number such as `6` by removing `math.random(#,#)` function and placing just a single number in its place.

### Restock Settings

```Config.Timed_restock = true```
* If this is set to TRUE, The weapons will be restocked at a time chosen by you in the next setting below!
* Set this to FALSE to disable this whole module completely.

```Config.Hour = 18```
* What hour do you want the RESTOCKING to occur? (24 hour cycle. Ex. 18 = 6PM).

```Config.Minute = 00```
* What minute do you want the RESTOCKING to occur? (00-59) (Combined with hour is currently set to 18:00 aka 6:00pm.)

### Weapon Settings

```Config.Cat_pistols = 3```
```Config.Cat_rifles = 3```
```Config.Cat_snipers = 3```
```Config.Cat_shotgun = 3```
```Config.Cat_smg = 3```
* Here you can choose how many weapons are in each category to randomly choose from. 
* (Be sure to make sure the Config.Weapon_restock below this has that many weapons in it)

```
Config.Weapon_restock = {

	pistol	= {
		
		{
			name			= "WEAPON_PISTOL",
			price			= 300,
			starting_stock	= math.random(8,16),
		},

		{
			name			= "WEAPON_COMBATPISTOL",
			price			= 500,
			starting_stock	= math.random(6,18)
		},

		{
			name			= "WEAPON_HEAVYPISTOL",
			price			= 2000,
			starting_stock	= math.random(4,8)
		}
	},

	shotgun	= {
		
		{
			name			= "WEAPON_PUMPSHOTGUN",
			price			= 3000,
			starting_stock	= math.random(4,8)
		},

		{
			name			= "WEAPON_SAWNOFFSHOTGUN",
			price			= 2500,
			starting_stock	= math.random(2,8)
		},

		{
			name			= "WEAPON_HEAVYSHOTGUN",
			price			= 5500,
			starting_stock	= math.random(1,6)
		}
	},

	smg	= {
		
		{
			name			= "WEAPON_MICROSMG",
			price			= 1000,
			starting_stock	= math.random(4,8)
		},

		{
			name			= "WEAPON_SMG",
			price			= 1500,
			starting_stock	= math.random(2,8)
		},

		{
			name			= "WEAPON_MINISMG",
			price			= 2500,
			starting_stock	= math.random(1,6)
		}
	},

	rifle	= {
		
		{
			name			= "WEAPON_ASSAULTRIFLE",
			price			= 5000,
			starting_stock	= math.random(6,10)
		},

		{
			name			= "WEAPON_CARBINERIFLE",
			price			= 6000,
			starting_stock	= math.random(4,12)
		},

		{
			name			= "WEAPON_SPECIALCARBINE",
			price			= 8000,
			starting_stock	= math.random(2,8)
		}
	},

	sniper = {

		{
			name			= "WEAPON_SNIPERRIFLE",
			price			= 12000,
			starting_stock	= math.random(1,6)
		},

		{
			name			= "WEAPON_HEAVYSNIPER",
			price			= 20000,
			starting_stock	= math.random(1,4)
		},

		{
			name			= "WEAPON_MARKSMANRIFLE",
			price			= 22000,
			starting_stock	= math.random(1,4)
		}

	}

}
```
* In this section, You can set various different features.
  * Firstly, "name =" - Add the weapon spawn name of a weapon you want a random chance of stocking in your black market.
  * Second, "price =" - Set the price you want the gun to sell for in the black market.
  * Third, "starting_stock =" - You can set how many of that gun stock. You can use math.random(#,#) to get a RANDOM amount, or change "math.random(#,#)" to a static number like "6" to get exactly 6 if that weapon is chosen.
