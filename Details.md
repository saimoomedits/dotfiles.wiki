<div align=center>
<img src="https://user-images.githubusercontent.com/72156551/170246700-043f5a70-e95b-40a8-8790-fd3dec05e278.png" width=220>
</div>

<h1 align=center><samp>Details</samp></h1>

<p align=center>
A bit more depth info about this setup.
</p>

<br>


<br>

- <h3>Applications</h3>

<table>
<tr>
<td>

<br>

* [awesome-git](https://github.com/awesomeWM) - best window manager!
* [picom-git](https://github.com/yshui/picom) - A lightweight compositor for X11.
* [Alacritty](https://github.com/alacritty/alacritty) - A cross-platform, OpenGL terminal emulator.
* [neovim](https://neovim.io/) - Vim-fork focused on extensibility and usability.
* [VScode](https://code.visualstudio.com/) - Cross-platform code editor.
* [pulseaudio](https://www.freedesktop.org/wiki/Software/PulseAudio/) - Sound server system for POSIX OSes.
* [alsa-utils](https://github.com/alsa-project/alsa-utils) - Advanced Linux Sound Architecture utilities.
* [mpd](https://www.musicpd.org/) - Music Player Daemon.
* [ncmpcpp](https://github.com/ncmpcpp/ncmpcpp) - Featureful ncurses based MPD client inspired by ncmpc.
* [Rofi](https://github.com/davatorium/rofi) - A window switcher, application launcher and dmenu replacement.
* [Zathura](https://github.com/pwmt/zathura) - A document viewer.
* [firefox](https://www.mozilla.org/en-US/firefox/new/) - Free and open-source web browser developed by the Mozilla.
* [gucharmap](https://wiki.gnome.org/Apps/Gucharmap) - Unicode character map program.
* [thunar](https://docs.xfce.org/xfce/thunar/start) - Minimal GTK-3 file browser.
* [redshift](http://jonls.dk/redshift/) - Adjusts the color temperature of your screen(s) according to your surroundings.
* [playerctl](https://github.com/altdesktop/playerctl) - A command-line utility and library for controlling media players.
* [bluez](http://www.bluez.org/) - Official Linux Bluetooth protocol stack.
* [lxappearance](https://github.com/lxde/lxappearance) - GTK theme Configuring gui client.
* [brightnessctl](https://github.com/Hummer12007/brightnessctl) - A program to read and control device brightness.
* [upower](https://upower.freedesktop.org/) - An abstraction for enumerating power devices
* [inotify-tools](https://github.com/inotify-tools/inotify-tools) - A set of command-line programs providing a simple interface to inotify.
* [zsh](https://www.zsh.org/) - A shell designed for interactive use.
* [acpid](https://archlinux.org/packages/community/x86_64/acpid/) - A flexible and extensible daemon for delivering ACPI events.


<br>

</td>
</tr>
</table>

<br>
<br>


- <h3>Control center</h3>

   A very useful control center widget with animations!<br>
   Supports multi-monitors.

<br>

* The control Center has many features
    * Profile
    * Lock/Power button
    * Brightness slider
    * Volume slider
    * Music widget with album art
    * Dark mode button
    * Wifi button
    * Bluetooth button
    * Bluelight button
    * Dnd(`do not distrub`) button
    * Microphone button
    * Day, date month
    * Expandable controls
    * Battery status

<br>

* to expand/shrink extra controls
    * Click on the little arrow at the bottom

        <img src="https://user-images.githubusercontent.com/72156551/170327509-79c55bea-3377-4153-826c-e74427ea598b.png" width=300>

<br>
<br>


- <h3>Dock</h3>

     A tasklist dock module with pinned apps.<br>
     This still needs a few more improvements to work on other setups.

     <br>

     * you can use this dock in your awesome config.
     * but the only problem you (might) face is the pinned apps not showing proper icons.
     * This is still being worked on, so please know what your doing before you use it.
     * other than that, it should work perfectly.

     <br>

     * How to configure?
         * You can customize the dock's colors, size, spacing, hide-timeout, etc in your theme file, `eg: theme.lua`
         * example config:

             <br>

              ```lua
              theme.awesome_dock_size = 80
              theme.awesome_dock_pinned = {
                  {"xterm", "terminal"},
                  {"spotify", "spotify"},
                  {"xterm"},
                  {"thunar"}
              }
              theme.awesome_dock_color_active = theme.accent
              theme.awesome_dock_color_inactive = theme.fg_color .. "66"
              theme.awesome_dock_color_minimized = theme.accent .. "33"
              theme.awesome_dock_color_hover = theme.fg_color .. "33"
              theme.awesome_dock_color_bg = theme.bg_color
              theme.awesome_dock_disabled = false
              theme.awesome_dock_spacing = 10
              theme.awesome_dock_timeout = 1.2
              
              ```

              ```lua
              --[[
                 Pinned apps
                 table example:
                 { "app command", "app class"}

                 * `app command` is well. the command that launches that app
                 * `app class` is the class or name of the app for icons.
             ]]
             theme.awesome_dock_pinned = {
                 {"spotify", "spotify"},
                 {"xterm"},
                 {"thunar"}
             }
              ```











