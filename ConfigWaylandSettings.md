## Wayland Session

## General

For overall wayland support LXQt 2.1.x or -git is mandatory while some components support wayland already in v.2.x.
[lxqt-wayland-session](link) has to be installed to enable "Wayland Settings" in "Session Settings".

#### Disabled Components

Some components can't be used under wayland and an information dialog is shown instead. This includes "Keyboard and Mouse", "Shortcut Keys", power key settings in "Power Management" and "Monitor Settings" which will work under kwin_wayland only. Those settings are handled now directly by the compositor and can be configured in its settings.

Note that also ScreenGrab is actually not supporting wayland.

In `lxqt-panel` plugins "Keyboard Indicator" and "Colorpicker" won't work under wayland and the taskbar can have some limitations like disabled button context menus depending on the compositor in use.

#### Compositors

The compositor can be chosen in the settings. Actually supported are Labwc, Wayfire, kwin_wayland (stacking) and Hyprland and Sway (tiling). Other compositors based on wlroots can be used; to use an LXQt session the command `lxqt-session && <logout_command>` has to be added in the autostart setting of the compositor.

For the supported compositors a minimal default setting is shipped and will be installed in `~/.config/lxqt/wayland/` folder at first start.


#### Screenlockers

Supported screenlockers are `swaylock`, `waylock` and `hyprlock`.

#### Third party tools

* [swayidle]() Screen blanking in combination with `wlopm`
* [swaybg]() Background below desktop
* [lswt]() Print window info to use for window rules
* [wlrctl]
* [wlopm]() Turn off monitor(s)
* [kanshi]() Monitor settings
* [wdisplay]() Monitor settings on the fly
* [copyQ]() Clipboard manager
*




