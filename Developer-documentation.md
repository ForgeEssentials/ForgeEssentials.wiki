# FE developer information

The information here is mainly for developers.

## Setting up the API

For developing with FE, you can get our deobf and API jars off the MinecraftForge repository.

Add the following to your build.gradle:

```gradle
repositories {
        maven {
            name = "forge"
            url = "http://files.minecraftforge.net/maven"
        }
}
```

(if you don't already have this for some other mod)

```gradle
dependencies {
    compile 'com.forgeessentials:forgeessentials:1.4.0-SNAPSHOT`
}
```

## Using the API

Use com.forgeessentials.api.APIRegistry as the main entry point to FE functions.

If you're using 1.3.0.2 or the 1.7.10 versions please use `net.minecraftforge.permission.PermissionManager.registerPermission`. More information can be found in the javadocs you can view when developing with FE in your IDE.

## Any other queries

Please do not hesitate to contact us on IRC.

We are on `irc.esper.net`, channel `#forgeessentials`.