Ubuntu Unity
------------

Open the `Keyboard` application from the dash, click on the `Shortcuts` tab, click the `+` button, enter:

    Name: Terminal Velocity
    Command: gnome-terminal -t "Terminal Velocity" -e terminal_velocity

Then click on the shortcut to enter a keyboard command for it (I recommend ctrl+space).

The `-e` above represents the executable that's ran for the command. It can be in many places based on how you install the application. The method above relies on the path being set right. If it happens that you typing in `terminal_velocity` results in a `command not found` error in your shell. I suggest you find it and add it to your PATH or right into the command above. Some usual suspects are

`/usr/local/bin/terminal_velocity` and `/home/$USER/.local/bin/terminal_velocity`


TODO: If the keyboard shortcut is hit when there's already a Terminal Velocity window open, focus the window rather than opening another instance.