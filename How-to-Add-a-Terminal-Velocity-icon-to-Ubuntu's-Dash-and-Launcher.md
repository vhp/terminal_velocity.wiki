To add a Terminal Velocity icon to Ubuntu's dash and launcher, create a file at `.local/share/applications/terminalvelocity.desktop` with these contents:

```
[Desktop Entry]
Version=1.0
Name=Terminal Velocity
Comment=Fast note-taking app
Exec=gnome-terminal --disable-factory --class=terminal_velocity --title='Terminal Velocity' --geometry=80x24+220+120 -e terminal_velocity
Terminal=false
X-MultipleArgs=false
Type=Application
Icon=gnome-desktop-item-edit
StartupNotify=false
StartupWMClass=Terminal Velocity
Categories=Internet;
```

Now if you open the dash and search for terminal velocity, you should see an icon that launches it. You can drag this icon to the launcher like any other dash icon.

TOOD: This seems a bit broken, if you click on the icon while there's already a Terminal Velocity window open, nothing happens.

***

## Another Example
from Chris Johnston

```
[Desktop Entry]
Comment=Fast note-taking app
StartupWMClass=terminal_velocity
Name=Terminal Velocity
Exec=gnome-terminal --disable-factory --class=terminal_velocity --title="Terminal Velocity" --geometry=80x24+220+120 -e "terminal_velocity -c ~/.tv"
StartupNotify=false
Terminal=false
Version=1.0
X-MultipleArgs=false
Type=Application
Categories=Utility;
Icon=menu-editor
```

Changes:
* I was having an issue where everytime I clicked on the icon, a new T_V opened up, instead of just showing the already opened T_V. I changed StartupWMClass to fix that issue.
* I changed the '' for --title to "" to make it pass validation
* I added "-c ~/.tv" to the Exec= line to specify my config file.
* I changed the category to a closer match of what the app does
* I changed the icon to something that I liked.. It doesn't matter, just I though it was a fairly descriptive icon, and to me, looks similar (although in color) to how T_V looks.
