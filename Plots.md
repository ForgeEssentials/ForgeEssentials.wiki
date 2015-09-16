**Note about plots:**  
The plot feature is still considered as a beta-feature. Even though plots work quite good already, keep in mind that some settings or even complete plots might be lost when upgrading FE, until this feature is finished.

# Quickstart

The plot features are available for normal players and no admin interaction is necessary.
 1. Select area (with wand or commands like `//pos1`, `//chunk`, etc.)
 2. Use `/plot claim` to create the plot
 3. Configure guests permissions with `/plot perms`.  
  E.g., `/plot perms build false`

Owners can put their own plots up for sale if they want by using `/plot sell [price]`.
Other players can find those plots by using `/plot list sale`.

# Commands

### `/plot`

The main command for plots. Does nothing on its own.

### `/plot claim`

Creates a plot from your current selection.

### `/plot mods add [user]`

Allows the named player to do the same things as the owner within the plot.

### `/plot perms <type> true|false`

Control what other players can do in a plot. Possible entries for <type>: 
`"build", "interact", "use", "chest", "button", "lever", "door", "animal"`