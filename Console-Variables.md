Name | Description | Default Value
---- | ---- | ---- |
sm_homingprojectiles_version | The Plugin Version | ***Plugin Version***
sm_homingprojectiles_enable | Enable/Disable the plugin | **1**
sm_homingprojectiles_all | Enable/Disable Homing Projectiles for all | **0**
sm_homingprojectiles_allhead | Enable/Disable Homing Arrow target Head for all | **0**
sm_homingprojectiles_allfeet | Enable/Disable Homing Rocket target Feet for all | **0**
sm_homingprojectiles_canseeeveryone | Enable/Disable Projectiles can see invinsible/disguised spies | **0**
[sm_homingprojectiles_mod](https://github.com/Wh4i/TF2-HomingProjectiles/wiki/Console-Variables/#how-to-use-sm_homingprojectiles_mod-) | Homing Projectiles Target Mod | **4**
[~~sm_homingprojectiles_head~~](https://github.com/Wh4i/TF2-HomingProjectiles/wiki/Changelog/#v160-25122018) | ~~Lock/Unlock the access Homing Arrow automatically target head~~ | ~~**1**~~
[~~sm_homingprojectiles_feet~~](https://github.com/Wh4i/TF2-HomingProjectiles/wiki/Changelog/#v160-25122018) | ~~Lock/Unlock the access for Homing Rocket automatically target feet~~ | ~~**1**~~
sm_homingprojectiles_speed | Speed multiplier of the homing projectile | **0.5**
sm_homingprojectiles_reflectspeed | Speed multiplier of the homing projectile reflected | **1.1**

# How to use sm_homingprojectiles_mod :
Index : 
>  * 0 = None
>  * 1 = The Owner
>  * 2 = The Real Owner (that means not the airblaster)
>  * 4 = Enemies
>  * 8 = Allies
>  * 16 = Smooth projectiles turn (Useless alone, and you lose a little the precision)

If you want your projectiles target : 
* enemies and have smooth turn = 20 because 20 = 4 + 16
* enemies and allies (the closest player is targeted) = 12 because 12 = 4 + 8
* allies and the real owner = 10 because 10 = 2 + 8
* enemies only = 4 because 4 equal 4...