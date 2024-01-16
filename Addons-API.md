[Addons](https://github.com/CryptoMorin/KingdomsX/wiki/Addons) are no different than normal plugins, however sometimes these isolated software are purely designed for kingdoms plugin. If you made a compatbility addon for kingdoms, you can ask me to add it too!

This page only contains information about API that is mostly not found in a normal plugin, so a lot of other information is on the [main API page](https://github.com/CryptoMorin/KingdomsX/wiki/API) instead.

### Basics

First, you'd need to implement the `Addon` class from kingdoms. This is usually done in the same class that `JavaPlugin` is extended.\
Before going deeper in the features, there are already many open source addons like [Peace Treaties](https://github.com/CryptoMorin/KingdomsX/blob/master/peace-treaties/src/main/java/org/kingdoms/peacetreaties/PeaceTreatiesAddon.java) and [Outposts](https://github.com/CryptoMorin/KingdomsX/blob/master/outposts/src/main/java/org/kingdoms/outposts/OutpostAddon.java) that you can take a look at.

First of all, you need to be registering all your Namespace'd values [onLoad](https://github.com/CryptoMorin/KingdomsX/blob/5953c9719f8f920369b48e791aee04d82ed66d5a/peace-treaties/src/main/java/org/kingdoms/peacetreaties/PeaceTreatiesAddon.java#L42-L61) because you cannot register them later.

Another important thing is to look if the plugin was [correctly enabled](https://github.com/CryptoMorin/KingdomsX/blob/5953c9719f8f920369b48e791aee04d82ed66d5a/peace-treaties/src/main/java/org/kingdoms/peacetreaties/PeaceTreatiesAddon.java#L65-L69)

### Configs

You can register new configs like [this](https://github.com/CryptoMorin/KingdomsX/blob/master/peace-treaties/src/main/java/org/kingdoms/peacetreaties/config/PeaceTreatyConfig.java) and optionally register them for file watchers like [this](https://github.com/CryptoMorin/KingdomsX/blob/5953c9719f8f920369b48e791aee04d82ed66d5a/peace-treaties/src/main/java/org/kingdoms/peacetreaties/PeaceTreatiesAddon.java#L82-L89).\
If you want to complete your config suite, you can optionally add new config validators for config schemas if you have any new data like [this](https://github.com/CryptoMorin/KingdomsX/blob/master/peace-treaties/src/main/java/org/kingdoms/peacetreaties/config/CustomConfigValidators.java).

### Disabling

A **very very important** thing to remember is that you need to call **signalDisable()** on your [onDisable()](https://github.com/CryptoMorin/KingdomsX/blob/5953c9719f8f920369b48e791aee04d82ed66d5a/peace-treaties/src/main/java/org/kingdoms/peacetreaties/PeaceTreatiesAddon.java#L95-L99) if you've registered namespace'd values in the plugin. If you don't do this the plugin can't correctly save data.

### Placeholders

If you want to register new placeholders to the plugin, you can do so like [this](https://github.com/CryptoMorin/KingdomsX/blob/5953c9719f8f920369b48e791aee04d82ed66d5a/peace-treaties/src/main/java/org/kingdoms/peacetreaties/data/PeaceTreaties.kt#L86-L105), enums are a pretty easy and common way to register placeholders, even tho they'll never be used within the code itself, if you don't like that approach, all you need to do is to register placeholders using **KingdomsPlaceholder.of(name, defaultValue, translator)** function which ultimately implements **KingdomsPlaceholder** class and registers it with `KingdomsPlaceholder.register(instance)`.

### Addon Respository

Finally if you have a main plugin and you want to make an addon for kingdoms compatibility, you can register the addon as an available downloadable content using `new AddonRepository(pluginInstance, name, path, metaFileURL, description).register()` where `name` is any displayname and `path` is the data node (it's not a file or URL path) and `metaFileURL` points to a `URL` which must point to an accessible `.yml` file containing addon information like [this one](https://github.com/CryptoMorin/KingdomsX/blob/master/addons/addon-meta.yml). A direct URL to that file for example would be `new URL("https://raw.githubusercontent.com/CryptoMorin/KingdomsX/master/addons/addon-meta.yml")`\
If you don't have a main plugin, you can simply ask me to add your addon information to the original addon-meta file, but that'd require me to update it every time a new version is out.

# FSCK Checkup Handlers

This is a completely optional component, but recommended to implement. Please read [Data Corruption](https://github.com/CryptoMorin/KingdomsX/wiki/Troubleshooting#data-corruption) first for more info. This adds a way to process data when the command is executed so you can do your own corrections for your own addon.

Additionally, you might want to implement a `ChunkEditingHandler` instead if you wish to perform operations on chunk block/entity data.

```java
public final class MyDataCheckup extends CheckupHandler {
    private static final MyDataCheckup INSTANCE = new MyDataCheckup();
    private static final Messenger MSG = new StaticMessenger("{$c}Something is corrupted! %broken%");
    
    static {
        CheckupHandler.addCheckupHandler(INSTANCE);        
    }

    MyDataCheckup() {
      // Another way to handle data which only works for Kingdom, Nation, KingdomPlayer, Land and Mail.
      // This is simply to prevent looping the data again and using the main loop used by the default FSCK.
      addPredefinedHandlers(Kingdom.class, kingdom -> {
        if (something == null) ...
      });
    }
    
    @Override
    public void handle(@NotNull CheckupProcessor checkupProcessor) {
        KingdomsDataCenter dataCenter = checkupProcessor.getDataCenter();
        for (Kingdom kingdom : dataCenter.getKingdomManager().getLoadedData()) { // Everything is already loaded.
            if (something == null) {
                checkupProcessor.addEntry(MSG, settings -> {
                    settings.raw("broken", something);
                });
            }
        }
    }
}
```