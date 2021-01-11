
**You can manually configure ammo by adding weaponTag to the def xml of the weapon in the following way.**
**This is only possible for ranged weapons.**

# **Case A - No ammunition system used**

`<weaponTags>`
  `<li>ammo_none</li>`
`</weaponTags>`



# **Case B - Custom ammo type**
Note : Refer to the 'Basic AmmoType Code List'

{AmmoTypeCode}

`<weaponTags>`
  `<li>ammo_primitive</li>`
`</weaponTags>`



# **Case C - Custom ammo type and Magazine amount**
{AmmoTypeCode}/{Magazine amount}

`<weaponTags>`
  `<li>ammo_primitive/999</li>`
`</weaponTags>`



# **Case D - Custom ammo type and Magazine amount and Ammo consume per shot**
{AmmoTypeCode}/{Magazine amount}/{Ammo consume per shot}

`<weaponTags>`
  `<li>ammo_primitive/999/5</li>`
`</weaponTags>`



# **Case E - Custom ammo def**
ammoDef_{YourDefName}/{Magazine amount}/{Ammo consume per shot}

`<weaponTags>`
  `<li>ammoDef_Gold/999/5</li>`
`</weaponTags>`



# **Custom Def Ammo Notes**
To make the custom ammo recipe disappear depending when the Yayo Combat ammo option Off
Make sure to include 'yy_ammo' in the DefName of the RecipeDef that creates the ammo. (Example: yy_ammo_recipe_myAmmo)



# **Basic AmmoType Code List**
Note : _fire means Explosive ammo, _emp means Special ammo

- ammo_primitive
- ammo_primitive_fire
- ammo_primitive_emp

- ammo_industrial
- ammo_industrial_fire
- ammo_industrial_emp

- ammo_spacer
- ammo_spacer_fire
- ammo_spacer_emp




