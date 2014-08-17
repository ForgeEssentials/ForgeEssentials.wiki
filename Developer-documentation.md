The information here is mainly for developers.

On the beta builds page [link](http://ci.forgeessentials.com) you will find 3 additional files, javadoc, source and deobf packages. For developing with FE you will need the deobf package. This deobf package consists of the full FE core, as well as the full FE API. Simply place this jar in your /libs folder.

The source contains the API source, the javadocs contain HTML-generated FE javadocs. These can be optionally added to your development workspace. If you are running 1.6.4, you will also need to get [this file](https://github.com/ForgeEssentials/ForgeEssentialsMain/raw/master/lib/minecraftforge-9.11.1.965-permsAPIonly-deobf.jar) as well.

Use com.forgeessentials.api.APIRegistry as the main entry point to FE functions.

To register permissions (1.6.4, 1.3.0.1 and below only), you will need to have a method, annotated with the @PermRegister annotation, and taking com.forgeessentials.api.permissions.IPermRegisterEvent as the only argument. To do the actual registration, call event.registerPermissionLevel. You can see how this is done in the actual FE code.

If you're using 1.3.0.2 simply call methods in APIRegistry.permReg.