## LXQt Wayland Session

## General

For overall Wayland support LXQt 2.1.x or -git is mandatory while most components support Wayland already in v.2.x.

[lxqt-wayland-session](https://github.com/lxqt/lxqt-wayland-session) has to be installed to enable "Wayland Settings" in "Session Settings". The panel can choose a different backend for the panel for different compositors, enabling workspace switcher and other workspace related menu items and more. At the moment available backends are X11 (xcb), a general one for wlroots and one for kwin_wayland.

#### Disabled Components

Some components can not be used under Wayland and an information dialog is shown instead. This includes "Keyboard and Mouse", "Shortcut Keys", power key settings in "Power Management" and "Monitor Settings" which will work under kwin_wayland only. Those settings are handled now directly by the compositor and can be configured in its settings. Some panel widgets are not supported at all (Keyboard State) or not on every compositor (Desktop Switcher, Show Desktop), depending if there is an dedicated backend available or not. Some right click menu items in taskbar window buttons are greyed out if unavailable.

Note that also ScreenGrab is actually not supporting Wayland.

#### Compositors

The compositor can be chosen in the settings. Actually supported are Labwc, Wayfire, kwin_wayland (stacking) and Hyprland,river and Sway (tiling). Other compositors based on wlroots can be used; to use an LXQt session the command `lxqt-session && <logout_command>` has to be added in the autostart setting of the compositor.

For the supported compositors a minimal default setting based on the default setting is shipped and will be installed in `~/.config/lxqt/wayland/` folder at first start, except for `kwin_wayland` and Labwc where the default configuration is used. A GUI configuration tool is available for Labwc (labwc-tweaks) and Wayfire (wcm).


| Features          | Hyprland | Labwc    | Kwin_wayland | River  | Sway   | Wayfire  |
|-------------------|:---------|:---------|:-------------|:-------|:-------|:---------|
| Type              | Tiling   | Stacking | Stacking     | Tiling | Tiling | Stacking |
| Gui Configuration |       -  | partial  | yes          |     -  |    -   | yes      |
| Animations/Effects| yes      | Shadows only | yes      |     -  |    -   | yes      |
| Titlebar Menu     | -        | Custom   |  Default     | -      | -      | -        |
| Config File Format| custom   | xml      | ini          | script | custom | ini      |   
| Screen Magnifier  | yes      | yes      | yes          |     -  |  -     | yes      |       
| Notes             |          |          |Kwin has its own lock settings consider disabling it.|Taskbar cannot activate windows on other tags.|        |     |   |     

Consider disabling the shortcut for exiting compositor to avoid accidental killing of the session.

#### Screenlockers

Supported/tested screenlockers are `swaylock`, `waylock` and `hyprlock`. On kwin_wayland `loginctl lock-session` has to be set in the mask. Other Wayland screenlockers may work as well.

#### Global Shortcuts

Shortcuts are handled exclusively by the compositor and applications opened by them are not gently closed.
To avoid lost of settings, list of recent opened files and similar the applications can be opened indirectly by pcmanfm-qt, which will exits them when the session ends. Example for Hyprland:

Instead of `exec = featherpad` use `exec = pcmanfm-qt '/usr/share/applications/featherpad.desktop'`.
The corresponding `.desktop` file has to be marked as "Trusted" in `/usr/share/applications` to avoid the dialog window popping up.

#####  Brightness, Volume, Multimedia Keys

Please check your compositor configuration if some of them aren't working. Sway for example uses `pactl` (part of libpulse) for volume, while labwc uses `pamixer which may not be present in your installation.

#### Third party tools (mostly for wlroots aka NOT usable under kwin_wayland)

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
* `wf-recorder ` Screencast
* `wshot` GUI for screenshots


* Custom command plugin can activate tags using wtype

#### Issues, Tips and Tricks

##### Generic Icons in Taskbar

Check "Use icons by window class" in taskbar settings

##### 3-finger-swipe to switch workspace also in other compositors as kwin and Hyprland.

`~/.config/libinput-gestures.conf :

```
#$ Add this to auto-start in compositor: libinput-gestures-setup start
# https://github.com/bulletmark/libinput-gestures

# sway
gesture: swipe left 3   swaymsg -t command workspace next_on_output
gesture: swipe right 3  swaymsg -t command workspace prev_on_output

# labwc (with C-A-right configured in rc.xml)
gesture: swipe left 3   wtype  -M ctrl -M alt -P right
gesture: swipe right 3 wtype  -M ctrl -M alt -P left

```

##### Screenshot shortcuts examples with grim/slurp

Save to executable files `screenshot_full` and `screenshot_area and set shortcuts like Alt+Print/Ctrl+Print.
```
grim /tmp/screen_full_$(date +'%a_%T_.png') &&
 notify-send -a grim -i screengrab -t 2000 "Full screenshot saved"
lximage-qt /tmp/screen_full_$(date +'%a_%T_.png')
```
```
grim -g "$(slurp -d)" - | wl-copy -t image/png && notify-send -a grim -i screengrab -t 2000 "Screenshot saved to clipboard"
```

##### Custom command plugin on the panel can trigger actions for which shortcuts are configured, using `wtype`. Example: Go to workspace right|left.

##### Display keyboard layout in panel (2 layouts only)

Add to XKB_DEFAULT_OPTIONS: `grp_led:scroll`, example labwc:
`XKB_DEFAULT_OPTIONS=grp:caps_toggle,grp_led:scroll`

Add `if [ "$(cat /sys/class/leds/input3\:\:scrolllock/brightness)" == "1" ]; then echo "US";else echo "DE"; fi` as command. Repeat every second. `/sys/class/leds/input3` can be different on different OS.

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



