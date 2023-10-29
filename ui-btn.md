# Mantle.ui.btn(s, icon, icon_size, btn_color, btn_radius, off_grad_bool, btn_color_hov, off_hov_bool)
```
local menu = vgui.Create('DFrame')
menu:SetSize(120, 120)
menu:Center()
menu:MakePopup()

menu.btn = vgui.Create('DButton', menu)
Mantle.ui.btn(menu.btn, Material('icon16/accept.png'), 16, Color(25, 25, 25), 4, false, Color(237, 79, 79), false)
menu.btn:Dock(FILL)
```

## s
UI target
## icon
Button icon
## icon_size
Icon size
## btn_color
The color of the button in the standard form
## btn_radius
Button rounding (px)
## off_grad_bool
Whether to turn off the gradient of the button
## btn_color_hov
The color of the button on hover
## off_hov_bool
Whether to disable the color change on hover