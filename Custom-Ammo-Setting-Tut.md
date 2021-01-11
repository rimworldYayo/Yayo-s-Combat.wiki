
**You can manually configure ammo by adding weaponTag to the def xml of the weapon in the following way.**

# **Case A - No ammunition system used**

`<weaponTags>`
  `<li>ammo_none</li>`
`</weaponTags>`



# **Case B - Custom ammo type**
{AmmoTypeCode}

`<weaponTags>`
  `<li>ammo_primitive</li>`
`</weaponTags>`



# **Case C - Custom ammo type and Magazine amount**
{AmmoTypeCode}/{Magazine amount}

`<weaponTags>`
  `<li>ammo_primitive/999</li>`
`</weaponTags>`



# **Case D - Custom ammo def and Magazine amount**
ammoDef_{defName}/{Magazine amount}

`<weaponTags>`
  `<li>ammoDef_Gold/999</li>`
`</weaponTags>`




# **AmmoTypeCode List**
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




