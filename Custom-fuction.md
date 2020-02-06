# Custom function

### Horror.AddMenuTabs (Menu,label=name,icon="icon16/plugin.png",function(menu2))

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

### Horror.AddSettingMenu (Menu,label=name,icon="icon16/plugin.png",function(menu2))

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

### Horror.AddSettingMenuTab (Menu,label=name,icon="icon16/plugin.png",function(menu2))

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

### Horror.AddPlayerModel (ModelName)

Add new model to random model list

```lua
Horror.AddPlayerModel('male03')
```

### Horror.AddPlayerLoadout (Slot number,WeaponClass=Name)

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