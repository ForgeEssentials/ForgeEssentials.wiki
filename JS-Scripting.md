# Scripting

Starting with FE 1.4.5 (for MC 1.7.10), 1.8.6 (for MC 1.8.9) and the new builds for MC 1.10.2
ForgeEssentials integrates a complete new powerful scripting system.

This system is based on the new Nashorn JavaScript engine which is bundled starting with Java 8,
providing rich features and high performance.

ForgeEssentials also automatically generates type definitions for all available features so you can not only write your scripts in oldschool JavaScript, but instead use TypeScript, which will provide awesome features like API documentation, code completion and error detection.

**Note, you still need to transpile your Type Script files back to Javascript since FE can't transpile Typescript natively.***
<!-- TODO: insert sample gif here? -->

## Example

The following example shows the location of all players in the current dimension:

````javascript
function radarCommandHandler(args) {
    if (!args.isEmpty()) {
        return args.confirm('This command has no arguments');
    }
    args.player.getWorld().getPlayerEntities().forEach(function (player) {
        args.confirm('Player ' + player.getName() + ' is at [' +
            player.getX() + ',' +
            player.getY() + ',' +
            player.getZ() + ']');
    });
}
FEServer.registerCommand({
    name: 'radar',
    usage: '/radar: Show all player in this world',
    permission: 'commands.radar',
    opOnly: false,
    processCommand: radarCommandHandler,
});
````

The same written in TypeScript:

````javascript
function radarCommandHandler(args: fe.CommandArgs) {
    if (!args.isEmpty()) {
        return args.confirm('This command has no arguments');
    }
    args.player.getWorld().getPlayerEntities().forEach((player) => {
        args.confirm(`Player ${player.getName()} is at [${player.getX()},${player.getY()},${player.getZ()}]`);
    });
}

FEServer.registerCommand({
    name: 'radar',
    usage: '/radar: Show all player in this world',
    permission: 'commands.radar',
    opOnly: false,
    processCommand: radarCommandHandler,
});
````

[More examples available from project repository.](https://github.com/ForgeEssentials/FEJSScripts)

## API

The API is fully documented as TypeScript typings, which is automatically generated from the internal wrapper classes used to access Minecraft / Forge / ForgeEssentials features.

[Type definition files (`mc.d.ts` and `fe.d.ts`)](https://github.com/ForgeEssentials/ForgeEssentials/releases)  are attached to the release and should be included when writing scripts with a compatible TypeScript editor like [Atom](https://atom.io/).

## Typescript

Even though it is, of course, possible to write scripts as simple JavaScript, we highly recommend writing scripts in TypeScript which will tell you while writing your script, if you are doing something wrong.

Also, you get auto-completion for methods and fields, which makes writing scripts a lot easier.

### Setup for Atom

1. Download and install [Atom](https://atom.io/)
2. Open Atom settings (Ctrl+,) and install `atom-typescript`
3. In Atom, open the directory `./ForgeEssentials/JScripting`
4. Create your own .ts file and start coding!

ForgeEssentials should have already created the necessary `tsconfig.json`, `mc.d.ts` and `fe.d.ts` inside the JScripting directory to help you start coding right out of the box.

### Setup for Visual Studio Code

1. Download and install [Visual Studio Code](https://code.visualstudio.com/download)
2. In Visual Studio Code, open the directory `./ForgeEssentials/JScripting`
3. Create your own .ts file and start coding!

<div style="height: 500px"></div>