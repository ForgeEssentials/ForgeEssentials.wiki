**COMMANDS**  
Command: `/autopromote`. Alias: `/ap`

Command Usage                         |Permission Node      |Description
--------------------------------------|---------------------|---
`/ap <zone> get`                      |`fe.perm.autoPromote`|Get the status of autopromote for the zone specified.
`/ap <zone> enable`                   |`fe.perm.autoPromote`|Enables autopromote for that zone.
`/ap <zone> <disable>`                |`fe.perm.autoPromote`|Disables autopromote for that zone.
`/ap <zone> edit add <number> <group>`|`fe.perm.autoPromote`|Add a group to a numbered position the list.
`/ap <zone> edit delete <number>`     |`fe.perm.autoPromote`|Delete a numbered position from the list.
`/ap <zone> message [get]`            |`fe.perm.autoPromote`|Get the current message
`/ap <zone> message enable`           |`fe.perm.autoPromote`|Enables the autopromote message for that zone.
`/ap <zone> message disable`          |`fe.perm.autoPromote`|Disables the autopromote message for that zone.
`/ap <zone> message set <msg ...>`    |`fe.perm.autoPromote`|Set the message. Use %time for the time played, %group for the new group and '&'for color codes.