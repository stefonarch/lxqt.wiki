## Wayland Session

## General

For overall Wayland support LXQt 2.1.x or -git is mandatory while most components support Wayland already in v.2.x.

[lxqt-wayland-session](https://github.com/lxqt/lxqt-wayland-session) has to be installed to enable "Wayland Settings" in "Session Settings". The panel can choose a different backend for the panel for different compositors, enabling workspace switcher and other workspace related menu items and more. At the moment available backends are X11 (xcb), a general one for wlroots and one for kwin_wayland.

#### Disabled Components

Some components can not be used under Wayland and an information dialog is shown instead. This includes "Keyboard and Mouse", "Shortcut Keys", power key settings in "Power Management" and "Monitor Settings" which will work under kwin_wayland only. Those settings are handled now directly by the compositor and can be configured in its settings. Some panel widgets are not supported at all or not on every compositor, depending on available dedicated backend. Some right click menu items in taskbar plugin are greyed out if unavailable.

 Widget | Kwin | Labwc | Wayfire | Hyprland | Sway | River
 -------|:-----:|-------|---------|----------|------|------
 Desktop Switch| x| - | - | - | -| -
 Show Desktop| x<kbd>*</kbd> | - | - | - | - | -| -
 Taskbar menu items| most | basic | basic | basic | basic | basic | basic
 Keyboard State Indicator | - | - | - | - | - | -
 Colorpicker | - | - | - | - | -| -


Note that also ScreenGrab is actually not supporting Wayland.

#### Compositors

The compositor can be chosen in the settings. Actually supported are Labwc, Wayfire, kwin_wayland (stacking) and Hyprland,river and Sway (tiling). Other compositors based on wlroots can be used; to use an LXQt session the command `lxqt-session && <logout_command>` has to be added in the autostart setting of the compositor.

For the supported compositors a minimal default setting based on the default setting is shipped and will be installed in `~/.config/lxqt/wayland/` folder at first start, except for `kwin_wayland` and Labwc where the default configuration is used. A GUI configuration tool is available for Labwc (labwc-tweaks) and Wayfire (wcm).
| Features        | Hyprland | Labwc    | Kwin_wayland | River  | Sway   | Wayfire  |
|-------------------|:--------:|:--------:|:------------:|:------:|:------:|:--------:|
| Type              | Tiling   | Stacking | Stacking     | Tiling | Tiling | Stacking |
| Gui Configuration |       -  | partial  | yes          |     -  |    -   | yes      |
| Animations/Effects| yes      | Shadows only  | yes          |     -  |    -   | yes |
| Titlebar Menu     | -        | Custom   |  Fixed       | -      | -      | -        |
| Config File Format| custom   | xml      | ini          | script | custom | ini      |
|                   |          |          |              |        |        |          |
|                     |          |          |              |        |        |          |
|                           |          |          |              |        |        |          |
|                           |          |          |              |        |        |          |
#### Screenlockers

Supported screenlockers are `swaylock`, `waylock` and `hyprlock`.

#### Global Shortcuts

Shortcuts are handled exclusively by the compositor and applications opened by them are not gently closed.
To avoid lost of settings, list of recent opened files and similar the applications can be opened indirectly by pcmanfm-qt, which will exits them when the session ends. Example for Hyprland:

Instead of `exec = featherpad` use `exec = pcmanfm-qt '/usr/share/applications/featherpad.desktop'`.
The corresponding `.desktop` file has to be marked as "Trusted" in `/usr/share/applications` to avoid the dialog window popping up.


#### Third party tools (mostly for wlroots aka NOT kwin_wayland)

* `swayidle` Screen blanking/monitor off in combination with `wlopm`
* `swaybg` Background below desktop (splash)
* `lswt` list Wayland toplevels (windows), useful for window rules
* `wlrctl` Command line utility for miscellaneous wlroots extensions
* `wlopm` Turn off monitor(s)
* `wtype` Sending keystrokes (p.e. in custom command plugin or shortcuts)
* `kanshi` Monitor settings
* `wdisplay` Monitor settings on the fly
* `copyQ` Clipboard manager, needed as on Wayland clipboard content is lost when the app is closed.
* `wvkbd` Virtual keyboard
* `wev` List keypress and mouse events
* `grim` and `slurp` Screenshot 
* `wshot` GUI for screenshots

#### Notes for compositors

##### Kwin_wayland

* screenblanking (todo)
* Double screenlocking todo

##### Labwc

##### Wayfire

##### Hyprland

##### Sway

##### River
* Taskbar cannot handle window switching when tags are used.
* Custom command plugin can activate tags using wtype

#### Tips and Tricks

* 3fingerswipe to switch WSpace also in other comps not only kwin and hyprland
* Screenshot shortcuts with grim/slurp

#### Running SDDM under Wayland

`/etc/sddm.conf`
```
[General]
...
DisplayServer=wayland


[Wayland]
...
SessionLogFile=/tmp/wayland-session.log
CompositorCommand=labwc
```

SDDM uses `/var/lib/sddm/` as home directory where the compositor should be configured, otherwise default settings will be applied:

`/var/lib/sddm/.config/labwc/rc.xml`
```
<?xml version="1.0"?>
<labwc_config>

<keyboard>
    <keybind key="A-Space">
      <action name="ShowMenu" menu="client-menu" />
    </keybind>
    <keybind key="A-k">
      <action name="Execute">
        <command>wvkbd-mobintl</command>
      </action>
    </keybind>
</keyboard>

  <mouse>
    <default />
  </mouse>
  <libinput>
    <device category="default">
      <naturalScroll>no</naturalScroll>
      <pointerSpeed>0.8</pointerSpeed>
      <accelProfile>adaptive</accelProfile>
      <tap>yes</tap>
      <disableWhileTyping>yes</disableWhileTyping>
    </device>
  </libinput>
</labwc_config>



