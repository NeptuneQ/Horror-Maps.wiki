# Custom hook

## QTG_HorrorMapsAddMenu (Menu)
Called when adding a main menu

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

## QTG_HorrorMapsAddSettingMenu (Menu)
Called when adding a setting menu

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

Add a test tab to the settings panel

## OnMapRunLua (activator,caller,code)
Called when lua_run runs code, returns true to block, returns string override

```lua
hook.Add('OnMapRunLua','name',function(ac,ca,co)
    if isstring(co) and string.find(co,'PlayerCanPickupWeapon') then
        return true
    end
end)
```

If the map runs the PlayerCanPickupWeapon hook, it will be blocked