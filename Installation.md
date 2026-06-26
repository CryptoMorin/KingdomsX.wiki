Installing the plugin is quite easy. It's the same as any other plugin. Simply just put the downloaded file inside your `plugins` folder. Your plugins folder should be in the same folder where your server JAR file and other files like `eula.txt`, `ops.json`, `bukkit.yml`, `logs` and etc are. If you don't see the folder or any of those files, run the server once and it should generate the files.

> [!NOTE]
> If you put the plugin's file while the server is running, you need to restart the server for it to become enabled. Force enabling the plugin with PlugMan or any other plugin loader will cause issues.

### System Requirements

While the plugin doesn't have any dependencies that you need to download manually, it does need internet connection for the first time you run the plugin. It also needs internet connection for additional optional content.
- **Java** - 1.8 or above.
- **Minecraft Edition:** This plugin is only compatible with [Minecraft Java Edition](https://www.minecraft.net/en-us/store/minecraft-java-edition) the plugin will/can't make no attempt to support other editions that are linked by other softwares.
- **Server Version** - The plugin is compatible with 1.9+ up to the latest version that is supported is on the Spigot page, but only for the latest server version of that minor update. For example, the plugin doesn't support `1.14`, `1.14.1`, `1.14.2` or `1.14.3`. It only supports `1.14.4`, which is the latest (patch) version of **1.14** minor version. You'll get **all** the plugin features only on the **latest Minecraft version** that the plugin supports.
- **Software** - Your server must be a **Spigot or Paper** server. The plugin will not work on Bukkit, however it *should* work on [Paper](https://papermc.io/) or any other Spigot forks. If it doesn't, it's a bug with that fork, not the plugin. Note that it might not function properly (or most likely not function at all) on **Forge+Bukkit**, **Java+Bedrock** server softwares or any other kind of software that adds cross-platform support like these (specially [Magma](https://github.com/magmafoundation/Magma), [Mohist](https://mohistmc.com/) and [GeyserMC](https://geysermc.org/) which are extremely incompatible.)
- **Hardware:**
  - **Memory:** Kingdoms tend to sacrifice memory for performance, in a modern practical small-sized server, you need at least __3GB__ to have a smooth experience.
  - **CPU:** The only resource-intense system that kingdoms has is turrets. The plugin tries its best to make turrets as fast as possible, however due to the single-threaded nature of Minecraft Java edition, it has its own limitations for old/low-budget CPUs. In a modern small-sized server, you should be fine with AMD Ryzen 5 or Intel 5.
  - **Network:** The plugin requires internet to download external libraries. This only happens once when you start the server with kingdoms for the first time. However, if you delete kingdoms folders or enable features that require additional libraries, the plugin will require internet connection again. Other than that, the plugin rarely uses the network. It might use it for update checks and for external content such as `/k admin addons` and `/k admin languagepacks` However, unlike other plugins, Kingdoms establishes direct communication with Mojang servers to properly fetch skin textures that can make this work both on offline and online mode servers. You don't need a particularly high speed internet for this, but latency matters for the best UX. So kingdoms will also use internet whenever a skull in a GUI is required to have external data fetched.
    * [**Libraries**](https://github.com/CryptoMorin/KingdomsX/wiki/Installation#libraries)
    * [**Language Packs**](https://github.com/CryptoMorin/KingdomsX/wiki/Languages)
    * [**Addons**](https://github.com/CryptoMorin/KingdomsX/wiki/Addons)
    * [**bStats Metrics**](https://bstats.org/plugin/bukkit/KingdomsX/7903)
    * [**Skull Textures**](https://github.com/CryptoMorin/KingdomsX/wiki/Config#skin-textures)
- **Clients:** The plugin is supposed to work with all modded clients, but if for some reason, somehow, the plugin didn't work on modded clients, but it did work on the official non-modded client, you'll have to report this issue to the client devs.

> [!NOTE]
> The hardware requirements are estimates of a raw modern Paper server with only kingdoms installed. Your needs might vary heavily based on the specific plugins and Minecraft versions you use. And obviously the biggest factor, your player count.

___

### Setup
Kingdoms default settings are designed in a way that most owners would prefer. All the needed permissions are given by default that you can [remove](https://github.com/CryptoMorin/KingdomsX/wiki/Permissions#removing-default-permissions) as well.\
The plugin is pretty much just Plug and Play for the latest Minecraft version. It might need a few tweaks for older versions as not all features are available in older versions. Not doing so can even result in errors.\
Each config option is explained in its file, join the discord server if you have any questions.

Note that Kingdoms does not have any dependencies. All core features of the plugin are included in the main JAR. It does support a few other plugins, but these are merely for compatibility and don't directly make any new features available for Kingdoms plugin itself.\
The plugin, however, has a few official addons which add extra features to it. Refer to the [Addons page](https://github.com/CryptoMorin/KingdomsX/wiki/Addons) for more info.

It is important to disable certain features that you want to disable before publishing your server since disabling them after the plugin started to save players data can cause errors or even data corruptions.\
One example is that you can't disable a structure/turret type (or more technically referred to as a "style") since they're already placed and removing them doesn't remove the block or hologram from the world and the plugin will start yelling at you because it doesn't know how to handle them.

### Libraries

The files in the plugin's `libs` folder, some of these libraries are required for the plugin to function and others are optional.
To avoid Spigot's file upload limit, they're not included with the plugin. Also, it helps by not downloading 
useless content that are not required by certain configurations

You can delete the files, but if you're going to do that, delete all of them. The plugin will download them all back again.

You can move these files when you're moving kingdoms folder, they'll continue to work correctly.

### Reloading

> [!CAUTION]
> <ins>**NEVER use /reload command or PlugMan**</ins> with KingdomsX installed.

For 90% of the changes in the configs, you do not need to do anything. Yes, you heard that right. The plugin will automatically reload the specific file that you made changes too.\
However some complicated changes might need a plugin reload ([/k reload](https://github.com/CryptoMorin/KingdomsX/wiki/Commands#k-reload)) or even a server restart.\
Almost 99% of the features can be reloaded properly using **/k reload** command.\
Please note that the automatic reload performance is much better than the command as the command reloads everything. There is no reason to use the command unless the changes aren't applied.\
These automatic reloads can take up to **5 seconds** until it detects the changes.\
If an option requires a restart to change, it's commented above them.

> [!IMPORTANT]
> For the reasons above, kingdoms will disable **/reload** and any **PlugMan** command that tries to interfere with kingdoms plugin permanently and you cannot disable this restriction.

> [!NOTE]
> Note that automatic updates are generally unreliable on Linux machines due to how Java implemented it. I cannot fix this, but you can disable this feature in the config if you're experiencing abnormal behaviors, but it should work properly on Windows. 
On Linux its behavior can range from double reloads, no reloads or even infinite reloads.\
Also, this behavior is affected by your text editor, whether you're on Windows or Linux. For example, Vim and Sublime are known to cause duplicate, saves, but the plugin tries to ignore these duplicates.

### Updating
If you're upgrading Minecraft versions, that's totally fine, however you can't downgrade Minecraft versions, it'll corrupt your world.
Updating plugin versions should be fine as well. If anything breaks, you can still use the backups provided.\
New language options will be added automatically to your language file, for other configs, you can also use the [auto config updater](https://github.com/CryptoMorin/KingdomsX/wiki/Features#auto-config-updater) feature or you update your config manually by checking the [version history of configs](https://github.com/CryptoMorin/KingdomsX/tree/master/src/main/resources) or you could also use a file difference checker tool such as [diffchecker](https://www.diffchecker.com/) to compare your config to the latest version. There are plans to automate this process.

Updating isn't always easy if you changed a lot of settings in your configs. It can be as simple as just swapping the JAR files or an annoying nightmare. One of this plugin's main principles is that it doesn't sacrifice performance and improvements (even very simple ones that can have breaking changes) for the backwards compatibility of configs. Even with the auto config update system, the format of some options might change and there's no way for the auto config updater to "update" these settings because it might override your own preferences.\
However, the second main principle of this plugin is to never have breaking changes that requires data resets, unless you're using a [BETA](https://github.com/CryptoMorin/KingdomsX/wiki/Installation#stability) version.\
These breaking config changes don't happen often. They happen mostly after major updates after [feature cycles](https://github.com/CryptoMorin/KingdomsX/wiki/Features#feature-cycles).

If you're updating to an unstable version, you should read [stability](https://github.com/CryptoMorin/KingdomsX/wiki/Installation#stability) section for more information before updating.

### Uninstallation
Kingdoms plugin can't be removed from your server safely if structures or turrets are used. The turret and structure blocks and items will stay in the world and in players' inventories.\
So if you're planning to remove Kingdoms, be prepared to reset your world and player inventories.

<br>

### Compatibility

> [!CAUTION]
> The plugin is not compatible with ANY *mods* at all.

Only compatible with the <ins>latest version</ins> of the plugins mentioned below (except WorldGuard that supports v6 and v7+):

* **[WorldGuard](https://dev.bukkit.org/projects/worldguard) / [WorldEdit](https://dev.bukkit.org/projects/worldedit):** [EngineHub Addon](https://github.com/CryptoMorin/KingdomsX/wiki/EngineHub-Addon)
* **[DiscordSRV](https://www.spigotmc.org/resources/18494/):** Sends private chat channels messages (such as kingdoms and allies chat) to a specific channel and sends global chat to another channel. Also used for announcements such as invasions.
* **[Citizens](https://www.spigotmc.org/resources/13811/):** Stops turrets from shooting NPCs. No manual setup is necessary.
* **[MyPet](https://www.spigotmc.org/resources/12725/):** Stops turrets from shooting friendly pets (ones who their owner's kingdom has `turret ceasefire` relationship attribute with the kingdom that the turret belongs to.)
* **[MCPet](https://www.spigotmc.org/resources/97628/):** Same purpose as the pet plugin above.
* **[Vault](https://www.spigotmc.org/resources/34315/):** For taxes and economy like Kingdoms and Nations bank. It's also used for some prices like claiming a land. Don't forget that you need to have an economy plugin (like Essentials) for this to work.
* **[Essentials](https://essentialsx.net/) & [CMI](https://www.zrips.net/cmi/):** Prevents turrets from attacking vanished or God Mode users and uses a different tag format (without sound) for Kingdoms `@` name tagging system for ignored players. Vanished players will also be marked as **offline** in some places like `/k show` and excluded from command tab-completion.
* **[AuthMe](https://www.spigotmc.org/resources/6269/):** Checking for online kingdom members limit before invading. (The enemy members can join as one of the invaded kingdom members without logging in)
* **[LuckPerms](https://www.spigotmc.org/resources/28140/):** Adds custom [context](https://luckperms.net/wiki/Context) for permissions.
  * `territory`: Permissions only apply when players are in a certain territory. It can either be `wilderness` or one of the relationship names (`ally`, `enemy`, `truce`, `neutral` and `self`)
  * `hasKingdom`: Permissions only apply if the player has a kingdom.
  * **Note:** Most people don't know this, but if you want to use Kingdoms placeholders or any placeholders, you could use the official [ExtraContexts](https://github.com/LuckPerms/ExtraContexts) LuckPerms addon. A comprehensive example of how it can be used in advanced situations is found [here for custom misc upgrades](https://github.com/CryptoMorin/KingdomsX/wiki/NFAQ#making-custom-misc-upgrades).
* **[BlueMap](https://www.spigotmc.org/resources/83557/)** - **[Dynmap](https://www.spigotmc.org/resources/274/) - [squaremap](https://github.com/jpenilla/squaremap) - [Pl3xMap](https://github.com/NeumimTo/Pl3xMap):** [Map Viewers Addon](https://github.com/CryptoMorin/KingdomsX/wiki/Map-Viewers-Addon)
* **[MythicMobs v4 & v5](https://www.spigotmc.org/resources/5702/):** Used for kingdom champions, guards, and soldiers. Here's a [FAQ](https://github.com/CryptoMorin/KingdomsX/wiki/FAQ#mythicmobs-champions) how to do it.
* **[PlaceholderAPI](https://www.spigotmc.org/resources/6245/) & [MVdWPlaceholderAPI](https://www.spigotmc.org/resources/11182/):** For plugin placeholders, they also support **short**, **fancy** and relational placeholders.
* **[Slimefun](https://github.com/Slimefun/Slimefun4):** Prevents the plugin items such as _Explosive Pickaxes_ from breaking turret and structure items. Due to how their system is designed, not all kingdoms options are compatible with them.
* **[ProjectKorra](https://www.spigotmc.org/resources/2734/):** This is meant to be and was originally something that ProjectKorra devs had to add, but they couldn't maintain the plugin due to "constant changes to the API", so I accepted to make a built-in support. It prevents players from using _bendings_ in unfriendly lands.

#### Plugins that support Kingdoms
* **[BetterRTP](https://www.spigotmc.org/resources/36081/) | [Random Teleport](https://www.spigotmc.org/resources/76021/):** Prevents people from getting teleported in middle of another kingdom.
* **[FactionsTop](https://www.spigotmc.org/resources/20661/):** Provides different ways to represent top kingdoms.
* **[SubSide's KoTH](https://www.spigotmc.org/resources/63842/) or [Benzimmer's KoTH](https://www.spigotmc.org/resources/6832/):** Kingdoms already has a built-in KoTH system called [Outposts](https://github.com/CryptoMorin/KingdomsX/wiki/Outposts) and is quite advanced, but if you for some reasons want this plugin, they're also compatible.
* **[EcoEnchants](https://www.spigotmc.org/resources/79573/):** Prevents enchantments that can destroy blocks from destroying kingdom related blocks when used by an enemy player.
* **[DeadlyDisasters](https://www.spigotmc.org/resources/100918/):** A plugin that simulates realistic disasters, specially if you live in London, but kingdom lands are an exception to these disasters because the government taxes the inhabitants, including the animals.
* **[Plan](https://www.spigotmc.org/resources/32536/):** A multi-platform player analytics plugin which tracks resource point donations, power, the amount of players who have kingdoms/nations/flags, etc.
* **[ComplexTurrets](https://www.spigotmc.org/threads/515168/) | [LaserTurrets](https://www.spigotmc.org/resources/105494/):** Kingdoms already has a quite advanced built-in turret system, but if you still prefer this plugin, it prevents players from placing/breaking turrets in other kingdoms' lands.
* **[JetMinions](https://www.spigotmc.org/resources/59972/):** A way for players to place minions that perform different tasks, such as mining ores. These resources can be automatically put into a linked chest nearby. It prevents players from placing these minions in unfriendly lands.
* **[CombatLogX](https://www.spigotmc.org/resources/31689/):** Prevents friendly-fire based on relation attributes.
* **[DeluxeCombat](https://www.spigotmc.org/resources/63970/):** Prevents friendly-fire based on relation attributes.
* **[ApiaEnvoy](https://www.spigotmc.org/resources/58795/):** Scheduled envoys, and flare envoys with cosmetics (fireworks, holograms, etc). I'm not sure what it has to do with Kingdoms tho. Probably prevents deploying envoy flares on claimed lands?
* **[SurvivalTop](https://www.spigotmc.org/resources/96737/):** A wealth calculation plugin which considers player, lands and kingdom information.
* **[SlimeGlue](https://github.com/Xzavier0722/SlimeGlue):** SlimeGlue is a [Slimefun](https://github.com/Slimefun/Slimefun4) addon which target to improve the compatibility with other plugins. This was the old compatibility addon, newer versions of Kingdoms already have built-in Slimefun support.
* **[BossShopPro](https://www.spigotmc.org/resources/104824/):** Adds support for purchasing items with resource points.
* **[Dungeons](https://modrinth.com/plugin/dungeons):** Doesn't generate dungeons in kingdom claims.
* **[NotBounties](https://www.spigotmc.org/resources/104484/):** Prevents claiming bounties placed on kingdom/nation members or allied kingdom/nation members.
* **[GroupTopper](https://www.spigotmc.org/resources/124971/):** A [Topper](https://www.spigotmc.org/resources/101325/) addon for creating kingdom/nation leaderboards.

#### Incompatibility

I'm not responsible for any kind of bugs caused by incompatibility with other plugins. I might fix some of them.\
Known incompatibilities:

* **[ExploitFixer](https://builtbybit.com/resources/exploitfixer-anti-crash-dupe-plugin.26463/):** Some GUIs such as turrets or structure GUIs will only stay open for a second before being closed automatically by this plugin. If you enable the debug message for this plugin, you may receive a message such as "\<player> tried to interact while inventory was open. (\<inventory title>)"
* **[ValhallaRaces](https://www.spigotmc.org/resources/valhallaraces-valhallammo-add-on-fantasy-roleplay-create-your-own-races-and-classes.103321/):** Causes Siege Cannon's barrel to stay above the players head after dismounting the cannon. Can cause other armorstand-related issues.
* **[Entity-Ai-Optimizer / Entity & Mob Performance Booster (Last Check: v1.4.2)](https://www.spigotmc.org/resources/%E2%9A%A1%EF%B8%8F-entity-ai-optimizer-entity-mob-performance-booster-%E2%9A%A1%EF%B8%8F-1-21-x.122226/):** Kingdoms will often tag certain entities ("entity" means alive things like zombies, players, animals, etc) as owned by the plugin. These performance booster plugins will often cause certain changes to how standard mob loading works for the server which causes the plugin to "forget" about these entities while they still exist. (For technical users, these plugins will cause the underlying object instance of mobs to change which is registered as a key for kingdom's mob manager WeakHashMap.)
* **[LagFixer (Last Check: v1.4.23)](https://www.spigotmc.org/resources/lagfixer-1-16-1-21-7-%E2%9A%A1%EF%B8%8Fbest-performance-solution-%EF%B8%8F-2000-servers-%E2%9C%85-lightweight-and-asynchronous.111684/):** Causes arrows shot from turrets to not hurt mobs randomly (but works on players.) I have no idea how this plugin even causes this issue. It's likely that it originates from its **MobAiReducer** module.
* **[AuraSkills (Last Check: v2.3.5)](https://www.spigotmc.org/resources/auraskills.81069/):** In general some plugins that change your health might not do it in a standard way that causes other plugins to think that the current player health is not full (even though the UI shows its full.) This causes issues primarily for **healing turrets** because they only heal players if their health is not full. So they just keep healing you forever until they run out of ammo.

> [!IMPORTANT] 
> Certain world management plugins load worlds in an inconsistent order. If the worlds are somehow loaded *after* the plugin loads, the plugin can't do anything about that and it'll start throwing errors. I cannot do anything about this, and you'd have to contact your world management plugin authors.


# Stability
Some parts of this section applies to all kingdom versions, but most of them apply to beta versions only.

When kingdoms releases a [beta version](https://en.wikipedia.org/wiki/Software_release_life_cycle#Beta) it means that the plugin is in an unstable state. They should not be used in production servers. They can contain small to severe bugs such as exploits, dupes or even data losses.

However, there's one major drawback to using Kingdom's stable version. You might not receive support for specific errors since kingdom's internal structure usually goes through a major change during its beta stages and I won't be able to pinpoint certain issues due to their outdated errors/bugs. It's possible that some bugs that you've reported have already been fixed in the latest version. I cannot maintain two separate stable and unstable versions of the plugin because I'm simply not a company, I cannot do something that needs too much time and resources like this, therefore I prefer to focus on the latest version rather than stable versions.

> [!CAUTION]
> If you decided to use a beta version, you should do so in a test server, in a server where you're okay with <ins>resetting</ins> things. If not, make sure to always take backups during beta stage yourself. Although the plugin already takes backups, you should **take backup** of other things in the server, such as your world since Kingdoms affects that. If you're using this in a production server, you should check [bug reports](https://github.com/CryptoMorin/KingdomsX/wiki/Troubleshooting) regularly to see if there are any exploits.

I do my best to test new changes during beta stages, but I cannot test every possible situation. This is simply not possible for a single human being to do this. Kingdoms relies on server owners who are willing to take the risk of testing beta versions. That means if no one uses the new versions = no bugs reported = the plugin will remain unstable, but this situation never happened until now.

About new features, please refer to [feature cycles](https://github.com/CryptoMorin/KingdomsX/wiki/Features#feature-cycles) section.

Again anything can happen when you're using beta versions, so be careful. I'll do my best to help.