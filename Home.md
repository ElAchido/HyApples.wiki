# HyApples WIKI

Welcome to the HyApples plugin's page. Here it will be listed all the functions this plugin has, and how to use them. 

## Commands

**/apples reload** - Reloads plugin config.

**/apples gui** - Opens a gui where you can change basic values of apples.

**/apples give (Apple ID) (Amount) (Player)** - Give apples to a player.

## Permissions

`apples.admin` - Permission for using all the commands.

`hyplugins.apples.(Apple's ID)` - Permission per apple if **use_perm** is set to **true** on apple's config.

## Apple's Format

    name: '&fApple &e#1'
    material: GOLDEN_APPLE
    data: 1
    thunder: true
    use_perm: false
    lore:
    - '&fThis is a &cpowerfull'
    - '&6apple&f, be careful!'
    default_apple_effects: false
    broadcast:
    - ''
    - '&fPlayer &6%player_apples% &fhas &aused &fan apple!'
    - '&4¡He is in this world!'
    - ''
    only_origin_world_broadcast: true
    effects:
    - INCREASE_DAMAGE:1:15
    - FIRE_RESISTANCE:1:15
    fireworks:
    - CREEPER:WHITE
    - BALL_LARGE:NAVY
    commands:
    - eco give %player_apples% 1000
    - say hello %player_apples%!

**name:** The name of the apple that will be displayed.

**data:** Use this only if you are below _1.13_ server version.

* STAINED_GLASS_PANE:14 

```
    material: STAINED_GLASS_PANE 

    data: 14
```

**thunder:** If the value is set to true, a thunder will spawn on player's location.

**use_perm:** If the value is set to true, player will need to have permission **hyplugins.apples.(Apple's ID)** to use it.

**default_apple_effects:** If this value is set to false, default apple effects will be removed. (For example, regeneration effect gived in golden apples will be removed)

**broadcast:** - You can use the next placeholder provided by the plugin: **%player_apples%**, you can also use PlaceholderApi placeholders.

* List PlaceholderApi placeholders: [https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Placeholders](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Placeholders) 

**effects:** You need to use the following format: `"POTION_EFFECT_TYPE:AMPLIFIER:DURATION (IN SECONDS)"`.

* Potion Effect Types list: [https://helpch.at/docs/1.8.8/index.html?org/bukkit/potion/PotionEffectType.html](https://helpch.at/docs/1.8.8/index.html?org/bukkit/potion/PotionEffectType.html)

**fireworks:** You need to use the following format: `FIREWORK_TYPE:COLOR`.

* Firework Types list: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/FireworkEffect.Type.html
* Colors list: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Color.html

**commands:** Put text command here. Commands will be executed in console. Player placeholder: **%player_apples%**. (Remember to not put the `/` symbol)

## Basic GUI Editor

You can edit all Boolean values in this interactive menu. `(/apples gui)`

![Apple's Menu](https://cdn.discordapp.com/attachments/953490942462152744/1008086266681757786/2022-08-13_13.53.19.png)

![Apple's Config](https://cdn.discordapp.com/attachments/953490942462152744/1008086550745206835/2022-08-13_13.55.28.png)
