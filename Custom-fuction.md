# Custom function

### (CLIENT) Horror.AddMenuTabs (Menu,label=name,icon="icon16/plugin.png",function(menu2))

Quickly create a new tab

```lua
hook.Add('QTG_HorrorMapsAddMenu','name',function(pl)
    Horror.AddMenuTabs(pl,'test','icon16/cog.png',function(panel)
        local Sheet = panel:Add('DPropertySheet')
		Sheet:SetPos(0,0)
		Sheet:Dock(FILL)
		Sheet:SetSize(w,h)
    end)
end)
```

Add a new tab to the panel

### (CLIENT) Horror.AddSettingMenu (Menu,label=name,icon="icon16/plugin.png",function(menu2))

Quickly create a new settings menu

```lua
hook.Add('QTG_HorrorMapsAddMenu','name',function(pl)
    local panels = Horror.AddSettingMenu(pl,'test','icon16/cog.png')

    Horror.AddSettingMenuTab(panels,'test tab','icon16/cog.png',function(pl)
		local Checkbox = pl:Add('DCheckBoxLabel')
		Checkbox:SetPos(15,0)
		Checkbox:SetText('test')
		Checkbox:SetTextColor(Color(0,0,0))
		Checkbox:SetConVar('horror_randomplayermodel')	
		Checkbox:SizeToContents()
    end)
end)
```

### (CLIENT) Horror.AddSettingMenuTab (Menu,label=name,icon="icon16/plugin.png",function(menu2))

Quickly create a new settings tab

```lua
hook.Add('QTG_HorrorMapsAddMenu','name',function(pl)
    local panels = Horror.AddSettingMenu(pl,'test','icon16/cog.png')

    Horror.AddSettingMenuTab(panels,'test tab','icon16/cog.png',function(pl)
		local Checkbox = pl:Add('DCheckBoxLabel')
		Checkbox:SetPos(15,0)
		Checkbox:SetText('test')
		Checkbox:SetTextColor(Color(0,0,0))
		Checkbox:SetConVar('horror_randomplayermodel')	
		Checkbox:SizeToContents()
    end)
end)
```

### (SERVER) Horror.AddPlayerModel (ModelName)

Add new model to random model list

```lua
Horror.AddPlayerModel('male03')
```

### (SERVER) Horror.AddPlayerLoadout (Slot number,WeaponClass=Name)

Add player loadout

```lua
Horror.AddPlayerLoadout(3,'weapon_smg1')
Horror.AddPlayerLoadout(3,'weapon_ar2')

Horror.AddPlayerLoadout(4,'weapon_crossbow')
Horror.AddPlayerLoadout(4,'weapon_shotgun')

Horror.AddPlayerLoadout(5,'weapon_frag')
Horror.AddPlayerLoadout(5,'weapon_rpg')
Horror.AddPlayerLoadout(5,'weapon_slam')
```

### (SERVER) Horror.MapChange (String mapname)

Change maps after 4 seconds

### (SERVER) Horror.AllFrozen (Bool Frozenplayers)

Freeze all players

### (SERVER) Horror.AllowFlashlight (Bool AllowFlashlight)

Allow flashlights for all players

### (SERVER) Horror.MissionFailed (String Reasonforfailure)

If function is runing, game will prompt mission failed

### (SERVER) Horror.NoHeadcrabs (Bool NoHeadcrabs)

All zombies have no headhunter crabs

### (SERVER) Horror.StartWithNothing (Bool StartWithNothing)

Players spawn without any weapons (If there is at least one weapon on the map, it will be turned on automatically)
