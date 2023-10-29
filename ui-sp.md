# Mantle.ui.sp(s)
```
local menu = vgui.Create('DFrame')
menu:SetSize(150, 300)
menu:Center()
menu:MakePopup()

menu.sp = vgui.Create('DScrollPanel', menu)
Mantle.ui.sp(menu.sp)
menu.sp:Dock(FILL)

for k = 1, 15 do
    local btn = vgui.Create('DButton', menu.sp)
    btn:Dock(TOP)
end
```

## s
UI target