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