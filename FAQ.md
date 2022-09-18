### Table of Contents
* [(Why) Can I get the plugin for free?](#why-can-i-get-the-plugin-for-free)
* [Support for 1.8 and lower versions](#support-for-18-and-lower-versions)
* [How do I change the language](#how-do-i-change-the-language)
* [Why players can't pickup turret and structure items?](#why-players-cant-pickup-turret-and-structure-items)
* [Why aren't my turrets shooting?](#why-arent-my-turrets-shooting)
* [Creating custom turrets](#creating-custom-turrets)
* [Regulator structures don't refill turret ammo automatically](#regulator-structures-dont-refill-turret-ammo-automatically)
* [Extractors aren't producing any resource points](#extractors-arent-producing-any-resource-points)
* [Duplicated Chat](#duplicated-chat)
* [Why is in-game chat not sent to Discord](#why-is-in-game-chat-not-sent-to-discord)
* [When breaking the block underneath turrets, they still work.](#when-breaking-the-block-underneath-turrets-they-still-work)
* [Cannot translate placeholders for null player](#cannot-translate-placeholders-for-null-player)
* [Players are getting kicked because of turrets](#players-are-getting-kicked-because-of-turrets)
* [Bank services are currently unavailable](#bank-services-are-currently-unavailable)
* [What links can I use for Dynmap flag?](#what-links-can-i-use-for-dynmap-flag)
* [Changing relation attributes has no effects](#changing-relation-attributes-has-no-effects)
* [I'm getting warnings about missing config options on server startup?](#im-getting-warnings-about-missing-config-options-on-server-startup)
* [How can I change max claims a kingdom can have?](#how-can-i-change-max-claims-a-kingdom-can-have)
* [Where can I change the items and prices in the Outpost structure?](#where-can-i-change-the-items-and-prices-in-the-outpost-structure)
* [How to disable a command?](#how-to-disable-a-command)
* [How do I set SafeZone/WarZone?](#how-do-i-set-safezonewarzone)
* [MythicMob Champions](#mythicmobs-champions)
* [How do I disable Nations?](#how-do-i-disable-nations)
* [How do I disable turrets?](#how-do-i-disable-turrets)
* [Console is getting spammed with detected file changes messages without me doing anything?](#console-is-getting-spammed-with-detected-file-changes-messages-without-me-doing-anything)
* [I disabled mob spawning in the Regulator but mobs still spawn?](#i-disabled-mob-spawning-in-the-regulator-but-mobs-still-spawn)
* [I removed some Turrets/Structures using WorldEdit but the hologram stayed?](#i-removed-some-turretsstructures-using-worldedit-but-the-hologram-stayed)
* [What are these weird symbols?](https://github.com/CryptoMorin/KingdomsX/wiki/FAQ#what-are-these-weird-symbols)
* [IllegalStateException: zip file closed](https://github.com/CryptoMorin/KingdomsX/wiki/FAQ#illegalstateexception-zip-file-closed)
* [How to disable resource points withdraw/deposit](#how-to-disable-resource-points-withdrawdeposit)
___

## (Why) Can I get the plugin for free?
Please refer to [this](https://github.com/CryptoMorin/KingdomsX/wiki#premium) section.

# Support for 1.8 and lower versions
Please **DO NOT** ask me to support 1.8 ever. This version is extremely outdated, it's [click here](https://cryptomorin.github.io/Minecraft-1.8-Counter/) old.\
Almost 40% of the plugin features will stop working on this version and it's incredibly hard to maintain.\
The only reason 1.9 and versions above are supported is because they're just easier to maintain. I always recommend using the latest Spigot version. The plugin doesn't guarantee that the old versions will always be supported.

If your reason for not using 1.9+ is the PvP mechanics, use [OldCombatMechanics](https://www.spigotmc.org/resources/oldcombatmechanics-disable-1-9-hit-cooldown.19510/).\
Another excuse I usually get is that, "1.8 is more stable". 1.12 is better than 1.8-1.11 in both performance and stability aspects. The only reason it uses a little more resource is because of the newly added features which is completely normal. This little increase in resource usage is extremely insignificant compared to versions above 1.12

## How do I change the language?

1. Stop your server completely.

2. Go to `config.yml` and look for [lang](https://github.com/CryptoMorin/KingdomsX/blob/97116c9793d268d5c90e3fd7abcdbd268c0484ca/src/main/resources/config.yml#L87-L88) option.

3. Read the line above that option. You will see different language names with two letters next to them. For example, Spanish is `es` and German is `de`, find your language and replace `en` with those two letters.

4. Start your server again.

5. If you see any language errors or untranslated messages, that's because these are all provided unofficially by the community and we can't fix them. For more info read [languages](https://github.com/CryptoMorin/KingdomsX/wiki/Config#language-file) section of the wiki.

## Why players can't pickup turret and structure items?
They're probably in creative mode. Players cannot do that because they'll be able to duplicate the item in creative and use it everywhere.
If you like an admin to bypass this, give them `kingdoms.creative.pickup` permission.

## Why aren't my turrets shooting?
Make sure your turrets have enough ammo. You can buy ammo for your turret by right-clicking them and pressing the ammo button.

# Creating custom turrets
Kingdoms comes with several powerful turrets by default, but also allows server owners to create their own custom ones. All the turret configuration files are located in the `Turrets` folder.

**The basic workflow for creating a new turret is as follows:**
1. Begin by creating a new YML file for your turret in the `Turrets` folder.
2. Copy the configuration of one of the existing turrets (from `arrow.yml` for example) and paste it into your new one.
3. Modify the settings to make your new turret unique.
4. Make your turret available for purchase in the Nexus by adding it to the GUI in `guis` -> `<lang>` -> `structures` -> `nexus` -> `turrets.yml`. Simply copy one of the purchase buttons for other turrets and use it for your new one. Make sure that the button is named the same as in step 1 (without the .yml part; see example for [arrow](https://github.com/CryptoMorin/KingdomsX/blob/250e64c359d580e76916aad3a5482c27e8ad7470/core/src/main/resources/guis/en/structures/nexus/turrets.yml#L6) turret), and don't forget to change the `posx` and `posy` so it doesn't overlap existing items.
5. In `guis` -> `<lang>` -> `turrets` create a new YML file that is named exactly the same as in step 1. This will be the GUI shown when you right-click the turret after it's been placed, containing upgrade, ammo and buttons for other options.
6. Copy one of the guis of existing turret (eg. `arrow.yml`) and paste it into your new file. Configure it to your liking.

Please refer [here](https://github.com/CryptoMorin/KingdomsX/wiki/Mechanics#making-custom-turrets) for a much detailed explanation.

### Here's an example of a custom turret we created:
It's going to be called the `Wizard` turret, so in the `Turrets` folder we'll create a fille named `wizard.yml`.\
The name of this file is symbolic, but it makes the most sense to be called the same as the turret. We're also going to be using the name of this file later.

The goal of this turret will be to give buffs to nearby kingdom members and allies, and the only turret type that can do such thing is `healing`. That's why we're going to copy the contents of the `healing.yml` turret into our `wizard.yml` and use it as a template for our new turret.
```yaml
# The name used in chats and when the item is dropped.
name: "&5Wizard"

# A list of turret types: arrow, healing, inferno, soldier, pressure_mine
# "healing" type of turret only works on your kingdom members and allies.
# It wouldn't make sense for the turret to give the boost effects to
# enemies, right?
type: healing 

# Resource points cost when buying this turret from the nexus.
cost: 200
# Resource points gain when selling this turret using /k sell.
sell: 100
# Maximum level this turret can be upgraded to.
max-level: 3

# The turret can only be placed on walls and fences.
placing:
  whitelist: true
  blocks:
    - CONTAINS:FENCE
    - CONTAINS:WALL

# The hologram shown above the turret.
# You can make a different hologram be shown depending on the turret level.
# In this example, the turret hologram is only set for level "1".
# Since "max-level" is set to "3", the turret will automatically use the
# same hologram for levels 2 and 3 too.
hologram:
  1:
    lines:
      - "&8-=[ &5Wizard &8]=-"
    height: 1

# The turret can only be placed on fences and walls.
placing:
  whitelist: true
  blocks:
    - CONTAINS:FENCE
    - CONTAINS:WALL

particles:
  1:
    place:
      particle: CLOUD
      count: 70
      offset: 0.5, 0.5, 0.5
    break:
      particle: CLOUD
      count: 70
      offset: 0.5, 0.5, 0.5

sounds:
  1:
    place: BLOCK_PORTAL_AMBIENT
    break: BLOCK_PORTAL_TRIGGER

# The turret will only target players. Since the turret type is set to
# "healing", it will not target enemy players, but your kingdom members
# and allies.
whitelist: true
entities: [ PLAYER ]

# "lvl" is a special placeholder used for the current level upgrade of
# the turret. It's especially useful for creating equations which allow
# scaling of options as the turret is upgraded.
# Note that the "lvl" starts from 1, since the turrets are already on
# level 1 when they're put down.
range: 5 + lvl
max-targets: lvl # will be 1 on level 1, 2 on level 2 and 3 on level 3
max-ammo: lvl * 600
upgrade-cost: lvl * 100
fire: 100

# This is the turret "shooting" particle in a straight line shown when 
# it's giving the effects to players.
# https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html
particle:
  1:
    particle: TOTEM
    count: 1

# If a shooting particle is set (see above), the projectile can't be set.
# Both particle and projectile can't be set at the same time, and it also
# doesn't make sense for this turret to be shooting any projectile.
projectile: ~
# The velocity of the projectile, unused in this case
speed: 10

# The effects the turret is giving to players for each level it's upgraded to.
# Format is: "<effect>, <duration>, <modifier>"
# https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionEffectType.html
effects:
  1: [ "SPEED, 4, 1"]
  2: [ "SPEED, 7, 1", "WATER_BREATHING, 4, 1" ]
  3: [ "SPEED, 10, 1", "WATER_BREATHING, 7, 1", "FAST_DIGGING, 4, 1" ]

# This is the cooldown between each turret "shot". We don't want it to be
# set to a low number as the particle could get annoying for players.
# Also, it doesn't make sense for it to be shooting any faster in this case,
# as the effects the turret is giving already have some duration.
# Note that the cooldown is in ticks. 20 ticks = 1 second.
cooldown: 75 # 75 ticks = 75/20 = 3.75 seconds

# When the turret type is set to "healing", the "damage" option actually means
# the amount of health the turret will be healing the nearby players.
# Since this turret isn't meant to be healing players, but rather give buffs
# and positive effects to them, we set it to 0
# IMPORANT NOTICE:
# Note that due to the limitations of the "healing" turret type, this turret
# will only work (be activated) when the player is missing some health.
# This is because the turret is actually trying to heal the player, and will
# continuously do so because it's set to 0.
# It's currently not possible to have the turret always give effects unless
# you want to do it yourself using the developer API.
damage: 0

# This is the turret "head".
block:
  1: PLAYER_HEAD

# The skin/texture for the turret head if the block is set to "PLAYER_HEAD".
# Here we have a different texture for each level the turret is upgraded to.
# If you, for example, want to have the same texture on every level, you
# would just remove the different texture for levels "2" and "3".
skull:
  1: "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNzViMDk2YjFlMjJlMTFmMGRhMDIwNGNjZmJiZWE1MTYyYzQ3NDI4MTM4ZjhkN2M5YTBkZmJkODVkNzc1Mzk3YSJ9fX0="
  2: "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNGVhYjQwZjQzODUzYTc1YzUwOWY4NmU0NTFkYTM2OTljNGIzMDhkOTYzMDY4N2QxMDhhNzYzYjQyNTkzYzQ2ZCJ9fX0="
  3: "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvN2JmYzE3ZWQ5MjhhZGZhZmZmYmY5ZjkxNTg5ZjBkNWI3YWIyMTZmNzRjMGQ3MjE0ZjI5ZTY5NDM4ZTYwOTdiMCJ9fX0="

# The turret item which will be shown in GUIs and when holding it in hand.
item:
  1:
    name: "&5Wizard Turret"
    material: BREWING_STAND
    flags: [ HIDE_POTION_EFFECTS ]
    lore:
      - "&6Gives useful buffs to nearby kingdom"
      - "members and allies. More new buffs are"
      - "unlocked on higher levels."
      - ""
      - "&9Attributes&8:"
      - "&7⚫ &2Level&8: &6%level_roman%"
      - "&7⚫ &2Ammo&8: &6%ammo%"
      - "&7⚫ &2Range&8: &6%range%"
      - "&7⚫ &2Max Targets&8: &6%max_targets%"
      - "&7⚫ &2Max Ammo&8: &6%max_ammo%"
      - "&7⚫ &2Cooldown&8: &6%cooldown%"
      - "&7⚫ &2Speed&8: &6%speed%"
```

After modifying the options to how we imagined the turret to be, we'll need to add the turret to the Nexus GUI so that players can buy it.\
To do so, we'll go to `guis` -> `<lang>` -> `structures` -> `nexus` -> `turrets.yml`. Here we'll find a suitable spot for our turret and copy and modify one of the buttons from existing turrets under the `options` line.
```yaml
  wizard: # <--- This line needs to match the name of your turret file (wizard.yml), without the .yml part
    name: "&5Wizard"
    material: BREWING_STAND
    sound: ENTITY_PARROT_IMITATE_WITCH
    lore:
      - "&6Gives useful buffs to nearby kingdom"
      - "members and allies."
      - ""
      - "&2Cost&8: &6%cost%"
    posx: 5
    posy: 1
```
![The end result in-game](https://i.imgur.com/9T7wE1y.png)

Lastly, we need to add the GUI that will show up when we right click the turret to buy ammo for it, upgrade it, etc.\
To do so, go to `guis` -> `<lang>` -> `turrets` and create a file that's also named `wizard.yml`. Here we'll copy the options from the `healing.yml` file into our file and change the GUI `title`. Most of the other things don't need to be changed.
```yaml
title: "&5Wizard Turret"
type: HOPPER
sound: ITEM_ARMOR_EQUIP_DIAMOND

options:
  ammo:
    name: "&9Ammo&8: &2%ammo%"
    material: ARROW
    ammo: 100
    cost: 10
    # Set to 0 to disable.
    fill-cost: 'neededAmmo / 8'
    lore: |
      &2Buy &6%ammo-buy-amount% &2ammo for &6%cost% &2resource points.
      &2Fully fill ammo by &6shift clicking
      &2for &6%fill-cost% &2resource points.
    slot: 0
  upgrade:
    upgrade:
      condition: "level < max_level"
      name: "&9Upgrade&8: &6%level_roman% &7➛ &6%next_level_roman%"
      material: NETHER_STAR
      lore:
        - "&7⚫ &2Range&8: &6%range% &7➔ &6%next_range%"
        - "&7⚫ &2Max Ammo&8: &6%max_ammo% &7➔ &6%next_max_ammo%"
        - "&7⚫ &2Cooldown&8: &6%cooldown% &7➔ &6%next_cooldown%"
        - "&7⚫ &2Max Targets&8: &6%max_targets% &7➔ &6%next_max_targets%"
        - "&7⚫ &2Speed&8: &6%speed% &7➔ &6%next_speed%"
        - "&7⚫ &2Damage&8: &6%damage% &7➔ &6%next_damage%"
        - ""
        - "&7⚫ &2Max Level&8: &6III"
        - "&7⚫ &2Cost&8: &6%upgrade_cost%"
    maxxed:
      name: "&9Level&8: &6%level_roman%"
      material: NETHER_STAR
      lore:
        - "&7⚫ &2Range&8: &6%range%"
        - "&7⚫ &2Max Ammo&8: &6%max_ammo%"
        - "&7⚫ &2Cooldown&8: &6%cooldown%"
        - "&7⚫ &2Max Targets&8: &6%max_targets%"
        - "&7⚫ &2Speed&8: &6%speed%"
        - "&7⚫ &2Damage&8: &6%damage%"
    slot: 1
  break:
    name: "&cBreak"
    material: REDSTONE_BLOCK
    lore:
      - "&4Breaks this turret."
    slot: 3
  close:
    name: "&cClose"
    material: BARRIER
    lore:
      - "&6Close the GUI"
    slot: 4
```

**That's it! You've successfully created your first custom turret.**

# Regulator structures don't refill turret ammo automatically
In order for a turret to be refilled, there are a few conditions:
* If turrets reached **0 ammo**.
* Turrets must be in the **same land** as the regulator structure.
* The kingdom can afford the full price (resource points) for the max ammo.

# Extractors aren't producing any resource points
Check if they have enough fuel.

# Duplicated Chat
If you want to use another chat plugin other than kingdom's built-in system, you have to go to `chat.yml` -> `global-channel` -> `format` -> `false`\
Another thing you can do is to parse kingdom chat formats as placeholders to use in other chat plugins (if they support the use of normal chat channel `AsyncPlayerChatEvent`) by going to `chat.yml` -> `parse-as-placeholder` -> `true`\
Most people use another plugin because the support hovering on messages. Kingdoms also support that too if you want to use it.

# Why is in-game chat not sent to Discord

Kingdoms will automatically send messages to DiscordSRV since the default chat handler cannot handle complex features such as hover messages and it hides private kingdom chats.\
But for some unknown reasons, this feature doesn't work for some people. We still don't know why.

There are many ways to fix this, each have their own disadvantages.\
The easiest is to [disable Kingdoms handling the global chat](https://github.com/CryptoMorin/KingdomsX/blob/877cdcc6b5bfc040025ee412936f85ae441d6332/src/main/resources/chat.yml#L95). You cannot use advanced chat features like hover messages if you disable this. Another way is to [make Kingdoms ignore DiscordSRV](https://github.com/CryptoMorin/KingdomsX/blob/877cdcc6b5bfc040025ee412936f85ae441d6332/src/main/resources/config.yml#L177), this will keep complex chat features but DiscordSRV will keep sending private kingdoms chat.

# When breaking the block underneath turrets, they still work.
This is not a bug. The block is not required for the turret to continue working. It's just a practice to encourage players to put their turrets on specific blocks. You cannot force the turrets to stop working after the block is broken, because it can lead to server lag when used excessively. This is a planned feature for future updates.

# Cannot translate placeholders for null player
Related errors: /k disband and clicking on a turret\
This is a 1.15/1.16 Spigot bug and I can't fix it, Spigot is supposed to do it which they already did. This happens to any GUI that has a hopper (and a few other special types) inventory. You'll have to update your server either by running [BuildTools (Spigot)](https://www.spigotmc.org/wiki/buildtools/) or getting a direct download from [Paper](https://papermc.io/downloads). Please avoid any other websites (even your host's provided Jars) or forks. They're mostly outdated as well and won't fix the issue.

# Players are getting kicked because of turrets
Only Inferno turrets can cause this. Unfortunately, due to these turrets using a beam, BungeeCord networks can't handle this, so this only happens if you're using BungeeCord. To fix this, simply go to the inferno turret's config and change the turret mechanic type to something else. You can delete the turret entirely, however if you do, all the placed inferno turrets will be bugged.\
This issue currently has no proper fix yet as it's something between a BungeeCord bug and an advanced code that isn't used directly from the Spigot API.

# Bank services are currently unavailable
This means you either don't have [Vault](https://www.spigotmc.org/resources/34315/) or an economy plugin installed.\
You can use any plugin if it supports Vault. Plugins like [EssentialsX](https://www.spigotmc.org/resources/9089/) or [CMI](https://www.spigotmc.org/resources/3742/) (CMI provides their own Vault version) support Vault.

If you have another economy plugin installed with Essentials, it should usually take priority and enable, but if that didn't happen and your server is still using Vault as your economy plugin (this can happen in a plugin such as [Ultra Economy](https://www.spigotmc.org/resources/83374/)), you'll have to look for an option in the other economy plugin to fix that as there is no option to change the economy plugin in Essentials or Vault.

# What links can I use for Dynmap flag?
You need to use a link that points **directly** to an image file. This can be a **png**, **jpg** and etc.
By a direct link, it means that when you open the link in your browser, it must only open an image and nothing else. Almost 90% of them end with the image's file extension.
Here are some examples:\
**Direct Links**
  * https://i.imgur.com/Mz7cbAV.png
  * https://www.google.com/images/branding/googlelogo/2x/googlelogo_color_160x56dp.png
  * https://static.wikia.nocookie.net/minecraft_gamepedia/images/1/19/Block_overview.png

**Invalid**
  * https://imgur.com/a/ABiBvPj
  * https://static.wikia.nocookie.net/minecraft_gamepedia/images/1/19/Block_overview.png/revision/latest?cb=20200821110146

Also, the link must not come from a blacklisted domain. Typically popular porn websites by default, but it's pretty easy to bypass this.

# Changing relation attributes has no effects
If you've changed the default relation attributes in `relations.yml`, the previously created kingdoms will not inherit the new settings by default. They'll keep their old settings. To prevent this, you could disable `custom-attributes` option in `relations.yml` config, and maybe even remove the relation attributes from nexus settings GUI entirely.

If you've changed the settings for your own kingdom in nexus settings, it'll only take effect once **both** kingdoms have the **same attribute** enabled for the **same relation**. You can change this by disabling `agreements` option in `relations.yml`, but it's definitely not recommended.
For example, if kingdom A has _ceasefire_ attribute enabled, but kingdom B doesn't have that enabled, then both kingdom A and B will be able to fight each other, however this is not the case when you change the `agreements` option.

# I'm getting warnings about missing config options on server startup?
This is nothing to worry about, as those warnings just inform you that there have been new config additions in the Kingdoms version you're currently using.\
Config files don't get updated automatically with new features due to loss of comments above options. The reason for this is because the way Bukkit handles the configuration, doesn't allow for comments.\
Kingdoms will always use the default values for these missing options, but if you want to get access and control over them, you need to update your files.

The easiest and most convenient way is always deleting the file and letting Kingdoms regenerate it, containing the new features. This, however, becomes an issue if you made changes to the file and don't want to lose them. In this case only a manual update is a viable solution.

Kingdoms' default configuration files are kept up to date with latest changes and can be found [here](https://github.com/CryptoMorin/KingdomsX/tree/master/src/main/resources). You can either update your files using [GitHub's commit history](https://github.com/CryptoMorin/KingdomsX/commits/master) or by using a tool such as [Diffchecker](https://www.diffchecker.com/) and comparing your files with the default ones. Simply add the missing values under correct sections and configure them to your preferences.

### 🔶 **As of Kingdoms v1.13.2, the plugin features an automatic config updater! Please refer [here](https://github.com/CryptoMorin/KingdomsX/wiki/Features#auto-config-updater) for more info.**

# How can I change max claims a kingdom can have?
This can be done by going to `claims.yml` and modifying the `max-claims` option. By default it uses an equation and is set to scale depending on various factors, such as kingdoms' members. You can use [kingdom](https://github.com/CryptoMorin/KingdomsX/wiki/Placeholders#kingdoms) and [nation](https://github.com/CryptoMorin/KingdomsX/wiki/Placeholders#nations) placeholders here, as well as math operations and functions.

Here's a quick rundown of how the calculation is done, using a kingdom with two players in it and the default equation as an example:
```yaml
max-claims:
  # Worlds can have different limits, "default" is used for any world name that is not specified here.
  default: "((kingdoms_members + kingdoms_nation_kingdoms) * 5) + kingdoms_max_lands_modifier + max_claims"
```
* `kingdoms_members` = `2`, since we only have two members in the kingdom.
* `kingdoms_nation_kingdoms` = `0`, as we're not in a nation.
* `kingdoms_max_land_modifier` = `0`, as we don't have any extra lands given by admins from the [/k admin maxLandModifier](https://github.com/CryptoMorin/KingdomsX/wiki/Commands#k-admin-maxlandmodifier-kingdom-amount) command.
* `max_claims` = `0`. This is a special placeholder for the `max-claims` misc upgrade which can be found in `misc-upgrades.yml`. Since we didn't purchase any additional lands in `Nexus` -> `Misc Upgrades` -> `Max Claims`, it's `0`. Another simpler way to increase max claims would be to change the `scaling` for this upgrade as it uses a simpler equation.

In conclusion, our claiming limit would be: `((2 + 0) * 5) + 0 + 0` = `2 * 5` = `10`.

# Where can I change the items and prices in the Outpost structure?
Go to `guis` -> `<lang>` -> `structures` -> `outpost.yml`. Here you'll find some predefined items, along with their prices and other standard [GUI options](https://github.com/CryptoMorin/KingdomsX/wiki/GUIs).\
If you want to keep the default items and just modify their prices, simply change the `cost` option for each of them.\
Items being sold here must have the item key beginning with the `sell` prefix, otherwise it will not work. Remove (or modify) the existing items and configure your own ones and you're ready to go.

# How to disable a command?
All the commands can be disabled and managed in `commands.yml`.\
You can disable a command by simply adding `disabled: true` option to the command yourself.\
Let's say you want to disable `fly` command. Find it in the config and replace it with the following:
```yml
fly:
  disabled: true
  name: fly
  aliases: [ flight ]
```
It's important to put the spaces before `disabled: true` or it won't work.\
This will cause doing `/k fly` to show the default _unknown command_ error message.

# How do I set SafeZone/WarZone?
SafeZones and WarZones are an old Factions concept that provide basic protection for regions around the map.

* **SafeZone:** Players cannot PvP or build in these regions. Usually the spawn it self.
* **WarZone:** Players can PvP, but can't build in these regions. Usually set _around_ the spawn. (Some plugins also had the option to enable PvP even between friendly players in these zones, but it was rarely used)

Nowadays these features are replaced by a much more advanced and specialized plugin called [WorldGuard](https://dev.bukkit.org/projects/worldguard) and therefore there is no reason for Kingdoms to support such features.

If you want the basic SafeZone/WarZone system you can do that with a feature called [template regions](https://worldguard.enginehub.org/en/latest/regions/priorities/#template-regions) and [inheritance](https://worldguard.enginehub.org/en/latest/regions/priorities/#inheritance).

```yml
# Two template regions without any physical size. They're just abstract regions.
/rg define -g safezone
/rg define -g warzone

# we don't want to redefine common flags.
/rg setparent warzone safezone

/rg flag safezone pvp deny
/rg flag safezone build deny
/rg flag warzone pvp allow   # override flag
# You may want to add more flags, but add it to the safezone.
```

Now using [WorldEdit](https://dev.bukkit.org/projects/worldedit) **//wand** command [select an area](https://worldedit.enginehub.org/en/latest/quickstart/#making-selections). Almost in all cases, you'd want to protect all blocks from underground up to sky when selecting WorldGuard regions. Instead of actually finding the corners of both ends manually which is almost impossible, you can use [//exapnd vert](https://worldedit.enginehub.org/en/latest/commands/#command-//expand) command to expand your current selection from the lowest y in the world to the highest y. After completing your selection, you can make a new region with `/rg create <name>` and `/rg setparent <name> warzone|safezone` to make that region inherit flags from our defined region templates.\
Check the [quick start](https://worldguard.enginehub.org/en/latest/regions/quick-start/) for more information.

# MythicMobs Champions
To use [MythicMobs](https://www.spigotmc.org/resources/5702/) plugin as the champion, you can go to `champion-upgrades.yml` config. Under each champion there's an option called `base`, under that option, you can add an option named `mythicmob` with the MythicMob's name as the value (you can get a list of your MythicMob names with [/mm mobs list](https://git.mythiccraft.io/mythiccraft/MythicMobs/-/wikis/Commands%20and%20Permissions#mob-commands) command.)

For example, it should look something like
```yml
champions:
  zombie:
    name: 'Equipment'
    cost: "(lvl + 1) * 100"
    max-level: 5
    base:
      mythicmob: SkeletonKing # <---------------------
      #type: ZOMBIE this should be managed by MythicMobs
      baby: false
      name: "&c%kingdoms_name% &6Champion"
    levels: ~
```

All other upgrades will work correctly as long as the MythicMob settings don't conflict with them. The usual `equipment` champion upgrade (that is used to upgrade the champion's armor and weapon) will be replaced with the MythicMob level. The level of equipment upgrade _is_ the MythicMob level. You can use different settings for different MythicMob levels to make the champion stronger.

# How do I disable Nations?
Generally speaking, nations are the most useful if your server has a lot of active players and/or kingdoms. Since they allow two or more kingdoms to be "grouped" into a nation, that can make the game boring on low player counts.\
The general logic in those situations is that you want more smaller kingdoms, rather than a few big ones, as that would result in most action between players.

**The easiest way to disable nations** is to disable the main `/k nation` command. That way players won't be able to use any nation commands, and will never be able to create, join or use nations.\
Go to `commands.yml` and find the ["Nation" section](https://github.com/CryptoMorin/KingdomsX/blob/97116c9793d268d5c90e3fd7abcdbd268c0484ca/src/main/resources/commands.yml#L287-L295). Simply add the `disabled: true` option to the command and you're done!

The final result is something looking like this:
```yaml
nation:
  disabled: true
  name: nation
  aliases: [ community, civilization, civil ]
```

# How do I disable turrets?
On rare occasions, some people want to use Kingdoms for its mechanics without turrets.

To disable them, go to `turrets.yml` and set `enabled: false`. Now that the turret functionalities are disabled, you still need to remove them from the Nexus GUI, so that people can't pointlessly buy them.\
Go to `guis` -> `<lang>` -> `structures` -> `nexus` -> `nexus.yml` and remove the whole `turrets` section (as highlighted [here](https://github.com/CryptoMorin/KingdomsX/blob/250e64c359d580e76916aad3a5482c27e8ad7470/core/src/main/resources/guis/en/structures/nexus/nexus.yml#L46-L55)). By doing so, you are actually removing the button that opens the menu for buying turrets, so that there's no way for players to obtain them.

# Console is getting spammed with detected file changes messages without me doing anything?

This issue mostly affects only Linux environments and should work properly on Windows.\
Automatic file reloads are generally unreliable on Linux machines due to how Java implemented it. While this can't be fixed, it can be disabled if you're experiencing abnormal behaviors.\
The behavior is mainly affected by your text editor. It can range from double reloads, no reloads or even infinite reloads.\
For example, Vim and Sublime are known to cause duplicate saves, but the plugin tries to ignore these duplicates.

To disable automatic file reloads, open your `config.yml`, find the `automatic-config-reloads` option and set it to `false`.\
Note that a server restart is required in order to make the option work.

# I disabled mob spawning in the Regulator but mobs still spawn?

This is a common misunderstanding and is related to the way how Regulators work.

Regulators do not give a kingdom-wide effect and instead they **only affect the current land they're placed in**. What this basically means is that if you disable mob spawning in a Regulator, it's only disabled for that claim (chunk) where the Regulator is located. Mobs can still spawn in surrounding lands and come to the Regulator land. Disabling mob spawning in multiple lands is only possible if you place a Regulator in every of those lands and disable it for each.

Regulators that provide a bigger area of effect (affect multiple lands) is a planned feature for some future update.

# I removed some Turrets/Structures using WorldEdit but the hologram stayed?

Removing any Kingdoms structures or turrets using WorldEdit is not recommended as it doesn't actually remove their data - even though they get physically removed from the map. Kingdoms, however, has an automatic system on server startup that fixes such data inconsistencies, but what it can't fix is the leftover holograms.

You need to remove those manually by standing near a hologram and using the command `/k admin hologram <radius>`, for example: `/k admin hologram 5`. This will remove any holograms in a 5-block radius from your location.

For more information about safe uninstallation, visit [this](https://github.com/CryptoMorin/KingdomsX/wiki/Installation#uninstallation) section.

# What are these weird symbols?

You might notice some weird looking symbols such as `{$p}` or `{$s}` or stuff similar to that. These are called [macros](https://github.com/CryptoMorin/KingdomsX/wiki/Placeholders#macros) and they are basically custom variables defined to be used in kingdoms plugin.

`{$p}` and `{$s}` specifically are color scheme macros which are defined by default in [config.yml](https://github.com/CryptoMorin/KingdomsX/blob/3af3cac6b7faaa6e3d033610966a736a75949b5d/core/src/main/resources/config.yml#L276-L305).\
Why not just use `&2` and `&6` color codes? They're certainly easier to use, but imagine you want to change your entire color scheme. Find&Replace is your best option, but certain colors are not meant to be replaced by another color and you still have to replace them in the GUI files and other configs. By using **macros** you're [namespacing](https://en.wikipedia.org/wiki/Namespace) your color scheme which you can change any time reliably without worrying about what you're replacing.

That's just one advantage of using macros. Another advantage is simply you don't have to repeat the same thing over and over again in configs.

# IllegalStateException: zip file closed

If you get this error that means the JAR file you've downloaded is corrupted. You simply need to redownload the JAR file in order for it to work. If redownloading doesn't help, it's likely that your browser or another software is preventing the file from being downloaded correctly.

This rarely happens when you download JAR file, specially when your download is interrupted (for example by losing connection temporarily) and it has a higher risk when the file size is bigger. This could also happen if you try to run or open the plugin's JAR file itself using a ZIP program.

# How to disable resource points withdraw/deposit

First you need to disable the [/k resourcepoints withdraw/deposit](https://github.com/CryptoMorin/KingdomsX/wiki/Commands#k-resourcepoints). Refer to this [this section](https://github.com/CryptoMorin/KingdomsX/wiki/FAQ#how-to-disable-a-command) on how to disable commands. So go to [commands.yml](https://github.com/CryptoMorin/KingdomsX/blob/250e64c359d580e76916aad3a5482c27e8ad7470/core/src/main/resources/commands.yml#L204-L211) and change it to:
```yml
resourcepoints:
  aliases: [ rp, resourcepoint ]
  commands:
    transfer:
      disabled: true
    transit: ~ # This is between nations and kingdoms, we don't need to disable it.
    withdraw:
      disabled: true
    converter:
      aliases: [ convert ]
```

Secondly, we also need to remove it from the resource points converter GUI. Go to the [GUI config](https://github.com/CryptoMorin/KingdomsX/blob/250e64c359d580e76916aad3a5482c27e8ad7470/core/src/main/resources/guis/en/structures/nexus/resource-points-converter.yml#L10-L34) and delete that text (note don't remove the `info` option between the two options) and that should remove it from the GUI.