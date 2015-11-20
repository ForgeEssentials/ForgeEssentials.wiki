# Quickstart

To create a portal, select a 1xWxH area with wand which will become the portal surface, move to the target location and then issue `/portal create <name>`

# Commands

## /portal list

Lists all portals on the server.

## /portal create <name> [frame|noframe] [x y z] [dim]

Creates a portal with the given name from a selected position to the player's current position, or to the given coordinates.

If `frame` is specified, a frame will be generated in the space of the portal.

### /portal recreate <name> [frame|noframe] [x y z] [dim]

Also creates a portal, except that it overrides an existing portal with the given name.

## /portal target <name> [x y z] [dim]

Changes a portal's destination to the player's current position, or to the provided coordinates.

## /portal delete <name>

Deletes a portal with the given name.

