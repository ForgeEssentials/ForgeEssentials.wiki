This page is only a **COPY** of the original, dynamically created file on your own server which can be found in `ForgeEssentials/Scripting/methods.txt`.

# Script methods

## !permcheck
`!permcheck <perm> [error message...]`  
Negated permission check (with error message)

## !permchecksilent
`!permchecksilent <perm>`  
Negated permission check (without error message)

## checktimeout
`checkTimeout <id> [error msg...]`  
Check, if a timeout finished. Use %s in error message to print the remaining time.

## confirm
Send confirmation message to the player

## confirmall
Send confirmation message to all players

## echo
Send message without any special formatting to the player

## echoall
Send message without any special formatting to all players

## error
Send error message to the player

## errorall
Send error message to all players

## fail
Send error message to the player and fail script execution

## failall
Send error message to all players and fail script execution

## notify
Send notification message to the player

## notifyall
Send notification message to all players

## pay
`pay <amount> [to-player]`  
Make the player pay some amount of money and fail, if he can't afford it

## permcheck
`permcheck <perm> [error message...]`  
Permission check (with error message)

## permchecksilent
`permchecksilent <perm>`  
Permission check (without error message)

## permset
Modify permissions (like /p command)

## random
`random <success-chance-in-percent>`  
This method will randomly success or fail.  
If it fails, the rest of the script will not be executed any more.

## starttimeout
`startTimeout <id> <t>`  
Start a timeout

## teleport
`teleport <player> <to-player>`  
`teleport <player> <x> <y> <z> [dim]`

## timeout
`timeout <delay> <command...>`  
Make another command run after a delay (in ms).  
Can be used with pattern commands to make more complex timed scripts.

## warn
Send warning message to the player

## warnall
Send warning message to all players