This page is only a **COPY** of the original, dynamically created file on your own server which can be found in `ForgeEssentials/Scripting/methods.txt`.

# Script methods

## checktimeout
`checkTimeout <id> [error msg...]`  
Check, if a timeout finished. Use %s in error message to print the remaining time.

## permchecksilent
`permchecksilent <perm>`  
Permission check (without error message)

## notifyall
Send notification message to all players

## teleport
`teleport <player> <to-player>`  
`teleport <player> <x> <y> <z> [dim]`

## permcheck
`permcheck <perm> [error message...]`  
Permission check (with error message)

## pay
`pay <amount> [to-player]`  
Make the player pay some amount of money and fail, if he can't afford it

## echo
Send message without any special formatting to the player

## error
Send error message to the player

## starttimeout
`startTimeout <id> <t>`  
Start a timeout

## notify
Send notification message to the player

## echoall
Send message without any special formatting to all players

## errorall
Send error message to all players

## timeout
`timeout <delay> <command...>`  
Make another command run after a certain delay.
Can be used with pattern commands to make more complex timed scripts.

## confirm
Send confirmation message to the player

## warn
Send warning message to the player

## fail
Send error message to the player and fail script execution

## confirmall
Send confirmation message to all players

## failall
Send error message to all players and fail script execution

## !permchecksilent
`!permchecksilent <perm>`  
Negated permission check (without error message)

## warnall
Send warning message to all players

## !permcheck
`!permcheck <perm> [error message...]`  
Negated permission check (with error message)

## permset
Modify permissions (like /p command)