## Definition

First let's answer what is a `placeholder` exactly since the official [PlaceholderAPI](https://www.spigotmc.org/resources/6245/) plugin doesn't even have a technical definition for it. What does it mean?

The word `placeholder` is a simple English word, however I'll try to explain it in Minecraft context specifically. A placeholder is simply a text that gets replaced by another text in a message.

For example, in this message $${\color{Gray}\text{My kingdom's name is }}{\color{OrangeRed}\text{\\%kingdoms\\_kingdom\\_name\\%}}$$. the placeholder `%kingdoms_kingdom_name%` gets replaced by the name of the player's kingdom. It's like variable `x` in math that gets replaced by a number. Now you might ask whose kingdom exactly? Well, it really depends, but generally it'd be the kingdom of the person who the message belongs to, and the message usually (**but not always**) _belongs to_ the person who receives that message.

## Context

Placeholders work based on the **context** that they're used in. This is what determines what the value of the placeholder should be. PlaceholderAPI plugin generally works on player-based context, that means it shows values of placeholders based on which player that placeholder should be evaluated from. In most cases, like mentioned above, the context of the placeholder is the player who views the message, but not always. It can be any player.

For example a simple `%kingdoms_kingdom_name%` placeholder can be different if used for different players (if they're in different kingdoms). You can test this using the [/papi parse \<player\> \<message\>](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Commands#papi-parse) command.

> [!TIP]
> Using the special keyword `me` for `<player>` argument is an easy way to evaluate the placeholder as yourself when using the command. This of course means that this won't work in the console. `/papi parse me <message>`

E.g.
* `/papi parse me My kingdom's name is %kingdoms_kingdom_name%.` -> "My kingdom's name is Apothicas."
* `/papi parse pog_fucker69 pog_fucker69 kingdom's name is %kingdoms_kingdom_name%.` -> "pog_fucker69 kingdom's name is Ballers."

More advanced plugins such as Kingdoms offer different types of contexts within the plugin itself (not via PlaceholderAPI because it only supports player context) such as a kingdom or a nation as a context. Depending on the type of context used, it can give you information about more placeholders.

In Kingdoms plugin specifically, the context of the placeholder can be changed by what's called a **pointer**. The format of the placeholder would be `%pointer*placeholder%`. The most common pointer/context is the `other` pointer which works when a certain event depends on the relationship between two things. Not all events/messages have two contexts, and messages almost never have more than 2 context. For example, lets say you want to configure a message that announces the death of a player by another player, you can write (using the player PAPI package):

> ```math
> {\color{OrangeRed}\text{\%player\_name\%}} \text{ from kingdom } {\color{OrangeRed}\text{\%kingdoms\_kingdom\_name\%}} \text{ has killed } {\color{ForestGreen}\text{\%other*player\_name\%}} \text{ from kingdom } {\color{ForestGreen}\text{\%other*kingdoms\_kingdom\_name\%}}\text{.}
> ```

> [!NOTE]
> In older versions of KingdomsX (pre-1.17) this format was `%pointer_placeholder%`, and you'll be seeing
> a lot of `%other_placeholder%` in outdated language packs.

## Technical Information

If we wanted a more technical definition of a placeholder, in its core placeholders are made out of at least 3 main components.\
**Format:** `%<identifier>_<name>%`
* A placeholder is always surrounded by two [percent signs](https://en.wikipedia.org/wiki/Percent_sign). Anything between these percent signs including the percent signs themselves will be replaced by something else.
* The `identifier` which is a name to group a list of placeholders together to prevent conflicts. The identifier is always similar to the plugin name. For this plugin, KingdomsX, it's `kingdoms`
* The `name` of the placeholder which is separated by an underscore from the identifier. In our previous example, it was `name` 
  * Sometimes placeholder names are longer than just one word, like `%kingdoms_nation_name%` which are separated by underscores. Almost all plugins that you use separate names with an underscore too.
  * The only thing all placeholders have in common are these 3 things. Plugins can do whatever they want with the `name` part. For example, kingdoms has a lot of syntactic features such as placeholder formats, modifiers, functions, etc which I explained further into the wiki.

> [!NOTE]
> Certain placeholders don't have underscored separated namespacing (e.g. `%mycustomplaceholder%`), these placeholders are technically valid by **PlaceholderAPI** technical definitions but are pretty much discouraged, and there are only a few of them (4 or 5 of them published). Kingdoms currently doesn't support these kinds of placeholders.

**What do placeholders do?**\
Almost 99% percent of the time placeholders only replace text with no side effects, but rarely they'll also have side effects.\
Technically placeholders can do things ranging from replacing a simple text to crashing your system.

**Who defines placeholders?**\
Placeholders are defined by plugins, their behavior is also defined by plugins.

**What is PlaceholderAPI?**\
[PlaceholderAPI](https://www.spigotmc.org/resources/6245/) is a Minecraft plugin that allows people to register and use placeholders.\
One of the main benefits of this plugin is that it allows you to use placeholders from other plugins in other plugins. This is where the `identifier` part is important, to avoid placeholder conflicts since there are just so many plugins out there with their own placeholders.

Here's a list of [placeholders](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Placeholders) that you can use.

There are two ways you can use placeholders defined by other plugins with this plugin. Some plugins like Kingdoms don't require any additional setup while other plugins have a separate package that PlaceholderAPI will download for you to use. For more information about downloading packages refer to [Expansion Cloud](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Expansion-cloud) guide.

PlaceholderAPI and most plugins will not yell at you if it finds a placeholder that doesn't know how to translate, it instead leaves it be without replacing it at all. Kingdoms however, will yell at you if it doesn't recognize a placeholder of its own (not the placeholder of other plugins)

**I've seen a lot of placeholders with one word before.**\
If you've seen placeholders like `%player%`, `%amount%` `%max_amount%` before, these are standalone placeholders provided by plugins themselves. PlaceholderAPI doesn't handle these placeholders. For example, KingdomsX has two universal standalone placeholders `%player%` and `%displaynane%`. The former just shows the player name and the later shows the player name including any rank (permission plugin) prefix/suffix.

<br>

> [!IMPORTANT] 
> Always remember that if a placeholder is displayed correctly when used in [/papi parse me <placeholder>](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Commands#papi-parse) command (e.g. `/papi parse me My kingdom is %kingdoms_kingdom_name%`) then that means the plugin that you're trying to use the placeholder in has issues, not the plugin that owns the placeholder (unless you're using it within KingdomsX itself). This usually means that you didn't install the placeholder package for the placeholder you're trying to use, or the plugin that you're using placeholders in doesn't support PlaceholderAPI plugin, or the plugin doesn't properly handle placeholders with advanced syntax.\
> The only exception is the badly formatted placeholders mentioned above.

> [!TIP]
> Useful commands for debugging placeholders:
> * [/papi parse me \<message\>](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Commands#papi-parse)
> * [/papi parserel \<player1\> \<player2\> \<message\>](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Commands#papi-parserel)
> * [/k admin test \<message\>](https://github.com/CryptoMorin/KingdomsX/wiki/Commands#k-admin-test)

<br>

___

Kingdoms supports its own placeholders without needing a placeholder plugin. It supports [PlaceholderAPI](https://www.spigotmc.org/resources/6245/) & [MVdWPlaceholderAPI](https://www.spigotmc.org/resources/11182/). You don't need to download the expansion from Papi ecloud, they're internally implemented into the plugin. The plugin's internal placeholder system is much more optimized than any other placeholder plugin, so it's technically better if you don't install these plugins when you don't need to use them, however the core syntax still remains the same.

Before you get started, as a reminder, you can test all the chat features using the [/k admin test](https://github.com/CryptoMorin/KingdomsX/wiki/Commands#k-admin-test) command.

## Placeholder Modifiers
Kingdoms has a very unique feature for showing numeric placeholders. These features can also be used via PlaceholderAPI.\
Placeholder modifiers are a single word used before the placeholder id.\
**Format:** `%<modifier1>@<modifier2>@...kingdoms_<placeholder>%`
Multiple modifiers are rarely used. Only single ones, for example `%fancy@kingdoms_kingdom_resource_points%`

> [!NOTE]
> Older kingdom versions used `%kingdoms_<modifier>_<placeholder>%` format which is no longer supported
> but you might see it in some outdated language packs (pre-1.17 Kingdoms).

> [!NOTE]
> Due to how **PlaceholderAPI** works, you need to use a different format when working with
> placeholder modifiers in other plugins. `%kingdoms_<modifier>@<placeholder>%`
> E.g. `%kingdoms_fancy@kingdom_resource_points%`

#### Short Modifier
`short` A placeholder that is shortened with number suffixes for big numbers to fit in small messages.

#### Fancy Modifier
`fancy` A placeholder that is formatted with the currency format `###.00`.

#### Roman Modifier
`roman` A placeholder that is formatted as [roman numerals](https://en.wikipedia.org/wiki/Roman_numerals).
These are only useful for very small numbers (1 to 4000) if they're used for lower or higher numbers the plugin will error.

#### Boolean Modifier
`bool` Works on placeholders that return either `true` or `false` such as `%kingdoms_pacifist%`. While seeing those words are sufficient to convey the
meaning, it's still a little too format, and it's not international. One special language entry is `enabled` and `disabled` which is used instead of these values. When the value is `true`, it uses the `enabled` language entry and when `false`, it uses the `disabled` language entry. By default, `enabled` is a green ✔ and `disabled` is a red ❌

#### Time Modifier
`time` Can be used on any number placeholder to turn it into the time formatter as specified inside each language file's `time-formatter` entry.

#### Date Modifier
`date` Can be used on any number placeholder to turn it into the date formatter as specified inside each language file's `date-formatter` entry.

#### Custom Modifiers
Also custom modifiers can be defined which works by determining what text to use depending on if the placeholder
cannot be evaluated in the given context or can be evaluated. These are defined in [config.yml](https://github.com/CryptoMorin/KingdomsX/blob/668795b8bb785cf938413b103a4b421a683f0fef/core/src/main/resources/config.yml#L627-L653)

Normally when you use a placeholder like `%kingdoms_kingdom_name%` you get the kingdom's name or an empty text if the player doesn't have a kingdom.
Now let's say you wanted to decorate this text and do something like `[%kingdoms_kingdom_name%]` this looks great when the player has a kingdom, but it'll show `[]` for players with no kingdom.

To solve this issue placeholder formats are defined in config:
```yml
formats:
  brackets:
    normal: '[%]'
    default: ''
  parens:
    normal: "(%)"
    default: ''
```

In order to use these you write `%brackets@kingdoms_kingdom_name%`, the same format used for any other modifier.
In above `%` is a shorthand for the current placeholder.

#### Examples:

`%short@kingdoms_members%` - `%fancy@kingdoms_bank%` - `%roman@kingdoms_rank_priority%`

The table below is unrelated to the placeholders above, it shows how different modifiers change how a value is shown.

Value | Short | Fancy | Roman
--- | --- | --- | ---
100 | 100 | 100 | C
12330.34 | 12.3K | 12,330.34 | Error
42345234 | 42.3M | 42,345,234 | Error

Using these numbers on a time, date or a boolean modifier will give you back nonsensical results because those numbers weren't designed for these modifiers.

> [!NOTE]
> You might as, why aren't dates, times or numbers automatically formatted with their appropriate placeholder modifiers by default?
> This is because this way, they can be used in mathematical and conditional equations inside kingdoms or potentially other plugins.
> * Numbers are kept to the last digit for precision. E.g. `3246.344352984623864`
> * Times/duration are in milliseconds. E.g. `5000` (means 5 seconds)
> * Dates give you the [Unix time](https://en.wikipedia.org/wiki/Unix_time). E.g. `1770394348`
> * Booleans are `true` or `false` literal words.

___
## Default Placeholders
Most placeholders will depend on a certain context to get their information from. For example `%kingdoms_kingdom_name%` or `%kingdoms_lore%` will need you to be in a kingdom to get its name and lore, otherwise there is no kingdom to get its name or lore. For this reason, instead of having the plugin yell at you with a big error, the concept of default placeholders come into play.

If you don't have a kingdom, all the text (string) placeholder will output an empty text (no spaces) and all the number placeholders will give 0 with a few exceptions. These can be changed in `config.yml` placeholder section.

___
## Macros

Macros are basically just custom defined placeholders that work only in Kingdoms plugin. They're defined by [variables](https://github.com/CryptoMorin/KingdomsX/blob/97116c9793d268d5c90e3fd7abcdbd268c0484ca/src/main/resources/config.yml#L256) option in config.yml (for historical reasons) and can be used with `{$<name>}` format, where `<name>` is the name of the macro which is case-insensitive. 

These messages are also translated like normal messages, you can use colors and placeholders in them. This is mostly useful to stop repeating the same thing over and over again and allows you to change its text for multiple places faster by just changing a single option which helps by allowing you to easily follow primary/secondary [color theory](https://elementor.com/blog/color-theory-web-design/) for your messages.

Another set of macros can be defined per language. Which is under their `variables` section. Unlike the config.yml macros, these macros do not support conditional options, however both of these macro types can have other macros defined in them. So if you want a conditional macro for each language, define the condition in your config.yml then define the translatable message as separate macros in each language file and use the macro name in the the config.yml macro.

```yml
# config.yml
variables:
  enabled:
    enabled: '&8[&2{$enabled_lang}&8]'
  # ^^^^^^^ Note that the condition here used is a variable named "enabled" this is usually the variable defined inside GUIs
  # per option when they're toggled or not. Another way to better demonstrate this would be to define the condition like this instead:
  # 'enabled == true': '&8[&2{$enabled_lang}&8]'
    else: '&8[&4{$disabled_lang}&8]'
  # ^^^^^ this is a keyword that can be used for all conditions in the plugin, which basically
  # means "do this if other conditions failed" Note that the order of conditions are important.
```
```yml
# languages/en.yml
variables:
  enabled_lang: 'Enabled'
  disabled_lang: 'Disabled'
```

> [!NOTE]
> You should give macros defined in config.yml and language files different names as they will override each other.
> You could define a language-level macro in `config.yml` as a default value and replace it in just a few languages
> if you want, but if it's something that must be defined as a language-level macro, it means it's translatable and
> should be replaced in all languages.

### Language Entry Macros

There is another syntax for language-level macros, instead of just accessing the values under the `variables` section, you can access any value
within the language file. This allows for better organizing of your language file instead of listing them all under `variables`.

The syntax for these types of macros are: $${\color{Gray}\text{\\{}}{\color{Red}\text{\\$\\$}}{\color{Orange}\text{language entry name}}{\color{Gray}\text{\\}}}$$ where the language entry sections are separated by dots.

You can see these by default in [buildings.yml declaration file](https://github.com/CryptoMorin/KingdomsX/blob/8271a7a26788ee9a2a5607b9500d8c75d558a263/core/src/main/resources/declarations/building.yml#L116-L118). So for example, here, `{$$building.holograms.main}` refers to [this message in en.yml]():
```yml
buildings:
  # ...
  holograms:
    # ...
    main: "..."
```

> [!TIP]
> In this example in particular, you see there are other weird symbols used around that line such as `&progress1` those are called [YAML anchors](https://support.atlassian.com/bitbucket-cloud/docs/yaml-anchors/)
> which are another useful tool similar to macros, but they work in all .yml config files. 

Why do we define these variables as macros if we could simply just copy paste the text right there to be accessible? Because by using language-level macros, you're allowing the hologram text to be translatable. Since kingdoms spawns individual holograms for each player separately, it allows them to see translated holograms different from other players.

___
## Color Back Reference

Imagine you have a message like this
```haskell
&2Added %rank% &2to player &6%player%
```

And let's assume that the possible values for **%rank%** are `[&6Admin] &c` and `[&eModerator] &e`.

What if you wanted to change `%player%` color according to the __last__ color captured by `%rank%`?
In this case, it'd be either `&c` or `&e`. You can't simply do `%rank%%player%` because `%rank%` would be replaced by the entire rank text, however we only want the last color.

That's where color backreferences will be useful.
```haskell
&2Added %rank% &2to player {%rank% & -1}%player%
```

`{%rank% & -1}` will be translated to the last color captured by the `%rank%` placeholder.\
E.g. if `%rank%` is `&8[&cAdmin&8] &6` using this special format gives you `&6`

The syntax for a color backreference declaration is `{%placeholder% [& index]}`
  **-** Where `%placeholder%` is simply the placeholder name, you should not put any space between `{` and the placeholder.
  **-** Where `index` is an optional position that the color should be retrieved from. Omitting this option (e.g. `{%rank%}`) is the equivalent of `{%rank% & -1}` which gives you the last color.\
  The position can be either positive or negative. Positive positions means that the search should start from the beginning of the placeholder while negative positions mean that the color search should start from the end of the string.

> [!NOTE] 
> `color` in this case is considered a group of color codes that when used together can change how the message is displayed. `color` here also includes `formatting` codes (`&l`, `&n`, `&k` and etc)\
So for example in a message like if `%msg%` placeholder value is `&2&lHello &c&3world` doing `{%msg% & 1}` will give you `&2&l` not `&l`\
This is because when `&2` is mixed with `&l` it preserves the previous code (`&2`) and make a new format out of it. In this case a **bold** green text, but doing `{%msg% & 2}` on the same message gives you `&c` and not `&c&3` this is because `&3` does not preserve `&c` and it completely changes the color of the text, thus making the previous code unnecessary, although it's questionable why someone would format their messages in this way...

___
## Placeholder Functions

If you wanted to get the count of a specific type of structures in a land, normally you'd think that the placeholder would look something like `%kingdoms_structures_powercell_count%`, well that looks like a good guess, but the problem is that placeholders are predefined by the plugin itself. You can't _make_ a new placeholder yourself and since you can make new structure styles yourself, it'd be very inefficient for the plugin to automatically create placeholders for each of these structures.

To solve this issue placeholder functions take some parameters and operate on that parameter instead.\
Following our previous example `%kingdoms_structures_powercell_count%` is actually pretty close to the actual placeholder which is `%kingdoms_structures:count style=powercell%`

This format might look very weird at first, but it's really easy to understand, so let's take a look at each part.
* `structures` is simply the placeholder name, just like all the other placeholders.
* `:count` is saying that perform the `count` function (indicated by the colon `:`) for this placeholder. Note that the `count` function is unique to this placeholder and you can't use it with all other placeholders. For example you can't say `%kingdoms_members:count%` because there's nothing to calculate. `%kingdoms_members%` placeholder itself returns the calculated result.
* `style=powercell` Here `style` is a parameter of `count` function and its value is `powercell` (indicated by the equals sign `=`)

So the general format for placeholder functions is: `%kingdoms_<placeholder>:<function> [parameters]%`\
Where parameters are zero or more `<parameter name>=<parameter value>` separated by commas.

Additionally instead of explicitly writing the parameter name, you can separate their values in the position they appear without commas. You can also omit the function name only if the placeholder has one function.\
**Format:** `%kingdoms_<placeholder> <parameters>%`
**<parameter>** = zero or more `<parameter value>` separated by commas.
E.g. `%kingdoms_structures powercell%` - `%kingdoms_top 1 max_members%`

How do I know the position these arguments appear in? Check the parameters in this guide!

<br>

___
# Placeholders
 
### Players
                             Placeholder                             | Description
--- | ---
`%kingdoms_lang%` | Gives back the native name of the language that the player is using.
`%kingdoms_joined%` | The time that you joined your kingdom.
`%kingdoms_last_donation_time%` | Last time you donated resource points to your kingdom. This is changed by the option in `config.yml` -> `resource-points` -> `last-donation-duration`
`%kingdoms_last_donation_amount%` | The total donations you made during your last donation time.
`%kingdoms_total_donations%` | Your total resource points donations to your kingdom.
`%kingdoms_tax%` | The amount of money you have to pay to your kingdom.
`%kingdoms_land:info name=<placeholder>%` | Gets the kingdom's information of the current land that the player is standing on. For example to get the resource points of the kingdom which owns the current land, `%kingdoms_land:info name=resource_points%`. If you wanted to get their name, it would be `%kingdoms_land:info name=kingdom_name%`, etc. 
`%kingdoms_claims%` | Amount of claims the kingdom has. This number can be higher than `%kingdoms_max_claims%` in various situations.
`%kingdoms_max_claims%` | Maximum amount of claims a kingdom can have.
`%kingdoms_power%` | Player's [power](https://github.com/CryptoMorin/KingdomsX/wiki/Mechanics#power) amount.
`%kingdoms_has_kingdom%` | A boolean placeholder if the player is in a kingdom or not.
`%kingdoms_is_spy%` | A boolean placeholder if the player is [/k admin spy](https://github.com/CryptoMorin/KingdomsX/wiki/Commands#k-admin-spy)
`%kingdoms_is_sneak_mode%`| A boolean placeholder if the player is [/k sneak](https://github.com/CryptoMorin/KingdomsX/wiki/Commands#k-sneak)
`%kingdoms_is_admin%` | A boolean placeholder if the player is in [admin mode](https://github.com/CryptoMorin/KingdomsX/wiki/Permissions#admin-mode).
`%kingdoms_is_flying%` | A boolean placeholder if the player is using [/k admin fly](https://github.com/CryptoMorin/KingdomsX/wiki/Commands#k-fly)
`%kingdoms_is_pvp%` | A boolean placeholder if the player has [/k pvp](https://github.com/CryptoMorin/KingdomsX/wiki/Commands#k-pvp) enabled.
`%kingdoms_is_invading%` | A boolean placeholder if the player is [/k invade](https://github.com/CryptoMorin/KingdomsX/wiki/Commands#k-invade)
`%kingdoms_rank_node%` | Your kingdom's rank node.
`%kingdoms_rank_name%` | Your kingdom's rank name.
`%kingdoms_rank_color%` | Your kingdom's rank color.
`%kingdoms_rank_symbol%` | Your kingdom's rank symbol.
`%kingdoms_rank_priority%` | Your kingdom's rank priority. 0 is king and the maximum number is the member rank.
`%kingdoms_rank_max_claims%` | Maximum amount of lands your rank can claim in your kingdom.
`%kingdoms_nation_rank_node%` | Your nation's rank node.
`%kingdoms_nation_rank_name%` | Your nation's rank name.
`%kingdoms_nation_rank_color%` | Your nation's rank color.
`%kingdoms_nation_rank_symbol%` | Your nation's rank symbol.
`%kingdoms_nation_rank_priority%` | Your nation's rank priority. 0 is king and the maximum number is the member rank.
`%kingdoms_map_width%` | Your [/k map](https://github.com/CryptoMorin/KingdomsX/wiki/Commands#k-map) width which is customizable.
`%kingdoms_map_height%` | Your [/k map](https://github.com/CryptoMorin/KingdomsX/wiki/Commands#k-map) height which is customizable.
`%kingdoms_chat_channel%` | Your chat channel's node. The chat channel node are the key entry names inside `chat.yml`
`%kingdoms_chat_channel_name%` | Your chat channel's displayname.
`%kingdoms_chat_channel_short%` | Your chat channel's short (usually a one-lettered) name.
`%kingdoms_chat_channel_color%` | Your chat channel's color.
`%kingdoms_distance_from_core%` | The player's distance (in blocks) from their kingdom's `core`. The core is either nexus if set, or home otherwise (or the default value if none is set) If the player is in another world, [distance-from-core-other-world](https://github.com/CryptoMorin/KingdomsX/blob/d55c27dbeaedaf9a4fa5d87524d9551e785d1508/core/src/main/resources/config.yml#L310) equation is used instead. This is mostly useful for regulating claiming costs while allowing disconnected claims.
`%kingdoms_land_relation%` | The relationship between the land's owner kingdom and the player's kingdom. `WILDERNESS` if unclaimed, or `SELF`, `NEUTRAL`, `TRUCE`, `ALLY` or `ENEMY` otherwise. This is not intended to be directly shown to players, but to be used inside conditions.
`%kingdoms_taxes:evaluate name=<tax>%` | The evaluated equation of a certain kingdom tax for this player. See `%kingdoms_taxes:eqn%` for more info.
| `%kingdoms_var: name=<variable>%` | Getting value of a macro based on this player. For example, for getting `{$note}` you can use `%kingdoms_var: name=note%` This variable is only useful when you need macros in other plugins.

___
### Kingdoms
                               Placeholder                               | Description
--- | ---
`%kingdoms_kingdom_name%` | Your kingdom name.
`%kingdoms_lore%` | Your kingdom lore that can be set and removed using [/k lore](https://github.com/CryptoMorin/KingdomsX/wiki/Commands#k-lore)
`%kingdoms_kingdom_tag%` | Your kingdom tag that can be set and removed using [/k tag](https://github.com/CryptoMorin/KingdomsX/wiki/Commands#k-tag)
`%kingdoms_top_position%` | Your kingdom's position in [/k top](https://github.com/CryptoMorin/KingdomsX/wiki/Commands#k-top) leaderboard.
`%kingdoms_members%` | Your kingdom members count.
`%kingdoms_max_members%` | Your kingdom max members count.
`%kingdoms_online_members%` | Your kingdom online members count.
`%kingdoms_offline_members%` | Your kingdom offline members count.
`%kingdoms_member:sum of=math%` | Gives back the sum of the **math** operation which supports placeholders applied to each member in the kingdom. (functions aren't supported here)
`%kingdoms_kingdom_flag%` | Kingdom flag URL for Dynmap.
`%kingdoms_kingdom_color%` | Kingdom HTML hex color code.
`%kingdoms_king%` | Your kingdom king name.
`%kingdoms_might%` | Your kingdom might count.
`%kingdoms_since%` | The date your kingdom was created in `year-month-day` format.
`%kingdoms_home%` | Your kingdom home location.
`%kingdoms_nexus%` | Your kingdom nexus location.
`%kingdoms_lands%` | Your kingdom land count.
`%kingdoms_avg_lands_distance%` | The average distance of your lands from your nexus or home (in order or 0 if none is set) This placeholder is measured in chunk distance (not block distance) and is mostly useful for taxes.
`%kingdoms_kingdom_power%` | Your kingdom's total [power](https://github.com/CryptoMorin/KingdomsX/wiki/Mechanics#power) amount.
`%kingdoms_max_lands%` | Kingdom max land count.
`%kingdoms_shield_since%` | Time that you activated your kingdom shield.
`%kingdoms_shield_time%` | Your kingdom shield duration.
`%kingdoms_shield_time_left%`| Kingdom shield time left.
`%kingdoms_kingdom_resource_points%` | Your kingdom's resource points.
`%kingdoms_bank%` | Kingdom bank money.
`%kingdoms_ranks%` | Kingdom rank count.
`%kingdoms_kingdom_is_pacifist%` | A boolean placeholder, `true` if [pacifism mode](https://github.com/CryptoMorin/KingdomsX/wiki/Introduction#pacifism--shields) is enabled for this kingdom, otherwise `false`.
`%kingdoms_kingdom_is_permanent%` | A boolean placeholder if the kingdom is [permanent](https://github.com/CryptoMorin/KingdomsX/wiki/Introduction#terminology).
`%kingdoms_kingdom_is_hidden%` | A boolean placeholder if the kingdom is [hidden](https://github.com/CryptoMorin/KingdomsX/wiki/Introduction#terminology).
`%kingdoms_kingdom_is_under_attack%` | A boolean placeholder if any of the kingdom's lands is under invasion.
`%kingdoms_kingdom_is_invading%` | A boolean placeholder if the kingdom is invading any other kingdom. (Not to be confused with `%kingdoms_is_invading%` which is for if the player themselves is invading a kingdom.
`%kingdoms_kingdom_home_is_public%` | A boolean placeholder if the kingdom's home is publicly available to everyone.
`%kingdoms_kingdom_requires_invite%` | A boolean placeholder if the kingdom requires an invitation from the players in order to join.
`%kingdoms_mails_total%` | The total number of [mails](https://github.com/CryptoMorin/KingdomsX/wiki/Mails) that your kingdom has received and sent.
`%kingdoms_max_lands_modifier%` | Extra lands that are given to the kingdom by admins from the [/k admin maxLandModifier](https://github.com/CryptoMorin/KingdomsX/wiki/Commands#k-admin-maxlandmodifier-kingdom-amount) command.
`%kingdoms_server_kingdom_tax%` | The amount of money your kingdom has to pay to server for taxes.
`%kingdoms_nation_tax%` | The amount of money your kingdom has to pay to your nation for taxes.
`%kingdoms_kingdom_tax%` | The amount of money your kingdom has to pay for taxes. This is the same as `%kingdoms_server_kingdom_tax%` if the kingdom is not in a nation, or `%kingdoms_nation_tax%` if the kingdom is in a nation.
`%kingdoms_structures_total%` | Total number of structures in kingdom.
`%kingdoms_turrets_total%` | Total number of turrets in kingdom.
`%kingdoms_structures:count style=<name>%` | Total number of of a specific structure in the kingdom. **E.g.** `%kingdoms_structures powercell%`
`%kingdoms_turrets:count style=<name>%` | Total number of of a specific structure in the kingdom. **E.g.** `%kingdoms_turrets arrow%`
`%kingdoms_total_war_points%` | [**Peace Treaties Addon**](https://github.com/CryptoMorin/KingdomsX/wiki/Peace-Treaties) The sum of all the war points a kingdom has for other kingdoms.
`%kingdoms_kingdom_upgrade:level type=name, of=name%` | Gets the upgrade level of one of the kingdom's upgrade. The **type** parameter can be `misc`, `powerup` or `champion` and the **of** parameter is the name of the upgrade such as `DAMAGE_BOOST` or `ANTI_EXPLOSION`. A general rule of thumb is that whatever name you see in the config, uppercase all the characters and use `_` instead of `-`.
`%kingdoms_kingdom_bankruptcy%` | A number that shows the kingdom bankruptcy factor according to [config.yml](https://github.com/CryptoMorin/KingdomsX/blob/668795b8bb785cf938413b103a4b421a683f0fef/core/src/main/resources/config.yml#L1220-L1234) rules.
`%kingdoms_kingdom_stat:of name=<statpath>, default=<value>%` | Kingdom stats.
`%kingdoms_taxes:eqn name=<tax>%` | The equation used for a specific tax of the kingdom. `<name>` can be either `main` (for membership) and `public_home` for using `/k home`

___
### Nations
                               Placeholder                               | Description
--- | ---
`%kingdoms_nation_name%` | Your kingdom's nation name.
`%kingdoms_nation_kingdoms%` | The amount of kingdoms that are in your nation.
`%kingdoms_nation_spawn%` | Your kingdom's nation spawn location.
`%kingdoms_nation_bank%` | Kingdom bank money balance.
`%kingdoms_nation_since%` | The date your nation was created in `year-month-day` format.
`%kingdoms_nation_resource_points%` | Nation resource points.
`%kingdoms_nation_might%` | Nation might rank.
`%kingdoms_nation:capital get=<placeholder>%` | Gets information about the capital kingdom of the nation. E.g. to get the capital kingdom's name `%kingdoms_nation:capital get=name%`
`%kingdoms_nation_tax%` | Nation's tax for kingdoms.
`%kingdoms_server_nation_tax%` | The amount of money your nation has to pay to server for taxes.
`%kingdoms_nation_shield_since%` | Time that you activated your nation shield.
`%kingdoms_nation_shield_time%` | Your nation shield duration.
`%kingdoms_nation_shield_time_left%`| Nation shield time left.
`%kingdoms_nation:sum of=<placeholder>%` | Used to sum any number property of the nation's kingdom members. For example to sum all the resource points that are in this nation, (not including the resource points of the nation itself) `%kingdoms_nation:sum of=kingdom_resource_points%`
`%kingdoms_nation_zone:info name=ph%` | Gets information about the nation zone that the player is standing on. E.g. `%kingdoms_nation_zone:info name=kingdom_name%` This information is sometimes ambiguous, because multiple nation zones can overlap.

___
### Relational Placeholders
Not many plugins support relational placeholders. They can only be used in other plugins if you have [PlaceholderAPI](https://www.spigotmc.org/resources/6245/) plugin installed, however like normal placeholders, they'll work internally in Kingdoms plugin without PAPI installed. Relational placeholders are placeholders that require two players. This will check the kingdom relation between them to make new special placeholders.\
If you're using these placeholders from PlaceholderAPI you need to add `rel_` at the beginning, so the format would be `%rel_<placeholder>%`

Placeholder | Description
--- | ---
`%kingdoms_relation%` | The relationship between two players/kingdoms. `SELF`, `NEUTRAL`, `ALLY`, `TRUCE` or `ENEMY`
`%kingdoms_relation_name%` | The relation name defined in your language file (`relations -> <name> -> name` path).
`%kingdoms_relation_color%` | The relation color defined in `relations.yml` between your kingdoms.
`%kingdoms_war_points%` | [**Peace Treaties Addon**](https://github.com/CryptoMorin/KingdomsX/wiki/Peace-Treaties) The War Points a kingdom has against the other kingdom.

___
### Land Placeholders
Since land information in general cannot be inferred from players alone, these placeholders are rarely used for special contexts only.
You can also use these placeholders for `%kingdoms_lands:info name=<placeholder>%` which works based on the land that the player is currently in.

| Placeholder                              | Description                                  |
|------------------------------------------|----------------------------------------------|
| `%kingdoms_land_total_turrets%`          | Number of turrets inside this land.          |
| `%kingdoms_land_total_structures%`       | Number of structures inside this land.       |
| `%kingdoms_land_total_protected_blocks%` | Number of protection signs inside this land. |
| `%kingdoms_land_since%`                  | The epoch time when this land was claimed.   |
| `%kingdoms_land_by%`                     | Name of the player that claimed this land.   |

___
### Server-wide Placeholders
These placeholders can be used with no context. They don't require a player, kingdom, nation and etc.

|                                      Placeholder                                      | Description |
|------|---|
| `%kingdoms_masswar_is_running%` | This is a boolean placeholder
| `%kingdoms_masswar_time%` | If [Mass War](https://github.com/CryptoMorin/KingdomsX/wiki/Mechanics#mass-wars) is running, this gives the time left until the event ends and if it's not running, it gives the time before the event begins.
| `%kingdoms_stats_kingdoms_count%` | Total number of kingdoms that exist in the server.
| `%kingdoms_stats_nations_count%` | Total number of nations that exist in the server.
| `%kingdoms_stats_lands_count%` | Total number of chunks with data (whether claimed or unclaimed) that exist in the server.
| `%kingdoms_stats_lands_claimed%` | Total number of claimed lands that exist in the server.
| `%kingdoms_stats_players_with_kingdom%` | Total number of players that are a member of a kingdom in the server.


### Top Placeholders

You can have multiple types of leaderboards `/k top` and `/k nation top`.
There are also placeholders to use in other places.

All top placeholders are within `%kingdoms_kingdom_top%` and `%kingdoms_nation_top%` placeholders that allow multiple functional placeholders. I will list the following for kingdom top leaderboards, but it works for the nation placeholder too.

All placeholders have a `type` parameter that determines the leaderboard type to search in. Currently there are [4 predefined types](https://github.com/CryptoMorin/KingdomsX/blob/668795b8bb785cf938413b103a4b421a683f0fef/core/src/main/resources/config.yml#L755-L778):
* **default** The legacy "might"
* **resource-points**
* **lands**
* **members**

> [!NOTE] 
> The legacy placeholders, `%kingdoms_might%` and `%kingdoms_nation_might%` are kept for backwards compatibility.
> They're equivalent to `%kingdoms_kingdom_top:value type=default%`

<table>
  <tr>
    <td> Placeholder </td> <td> Description </td>
  </tr>
  <tr>
  <td>

  ```ruby
  %kingdoms_kingdom_top:value [pos=<position>] type=topName%
  ```

  </td>
  <td>

  Gets the orange text you see in the gif below which shows the evaluated equation used for this leaderboard type and determines the position of the kingdom in the leaderboard. (`pos` is optional)

  </td>
  </tr>
  <tr>
  <td>

  ```ruby
  %kingdoms_kingdom_top:position type=topName%
  ```

  </td>
  <td>

Gets the gray number shown in the gif below. This number starts from 1 which points to the kingdom with the highest "top value" (read the above placeholder) and increases as the top value decreases.

  </td>
  </tr>
  <tr>
  <td>

  ```ruby
  %kingdoms_kingdom_top:isIncluded type=topName%
  ```

  </td>
  <td>

Simply returns `true` or `false` whether this kingdom is qualified to be included in the leaderboard or not. For example, the default (legacy might) leaderboard doesn't include pacifist kingdoms.

  </td>
  </tr>
  <tr>
  <td>

  ```ruby
  %kingdoms_kingdom_top:at pos=targetPosition, type=topName, of=placeholder%
  ```

  </td>
  <td>

Gets a placeholder value of the kingdom positioned at a specific position in the leaderboard of a given type.

  </td>
  </tr>
</table>

![Animation](https://github.com/user-attachments/assets/e265fd4a-4045-4c1a-9004-3b67907023cd)

**Examples**
```ruby
%kingdoms_kingdom_top:at pos=1, type=members, of=kingdom_name% -> Gives The Kingdom Name That Has The Most Members
```

**Related FAQ:** [Top kingdoms placeholders](https://github.com/CryptoMorin/KingdomsX/wiki/FAQ#top-kingdoms-placeholders)