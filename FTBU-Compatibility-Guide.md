FTB Utilities (FTBU) is not compatible with FE out of the box.  There are some additional configuration steps you must follow to get FTBU to work with FE. Edit these in your `ftbutilities.cfg`:

a) Disable Ranks and Command Override
```
ranks {
    ...
    # Enables ranks and adds command.x permissions and allows ranks to control them.
    B:enabled=false

    # Allow to configure commands with ranks. Disable this if you want to use other permission mod for that.
    B:override_commands=true
    ...
    # Adds chat colors/rank-specific syntax.
    B:override_chat=false
    ...
}
```
b) Disable AFK
```
afk {
    # Enables afk timer.
    B:enabled=false
```

c) Disable Commands
```
commands {
    B:back=false
    B:chunks=true
    B:fly=false
    B:heal=false
    B:home=false
    B:inv=false
    ..
    B:mute=false
    ..
    B:nick=false
    B:ranks=false
    ..
    B:tpa=false
    ..
    B:warp=false
}
```