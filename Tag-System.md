# Default Tags

The text to be process supports ALL MiniMessage tags. (colors, formats, gradient, etc)

# Smallcaps

Aliases: `<sc>, <smallcaps>`.

This tag parse normal text (latin characters) to smallcaps.
This tag can be closed: `<sc></sc>`.
***


Example:
```yaml
  input: "Hello <sc>world</sc>"
  output: "Hello ᴡᴏʀʟᴅ"
```

# Roman

Aliases: `<rom>, <latin>, <roman>`.

This tag parse numbers to roman/latin .
This tag can be closed: `<latin></latin>`.

Example:
```yaml
  input: "I have Sharpness <latin>4</latin>"
  output: "I have Sharpness IV"
```
**WARNING:** The number to be parsed must be an integer between 0 and 3999.

# PlaceholderAPI

Aliases: `<papi>, <placeholderapi>`

Arguments: `<papi:_placeholder_>`

This tag will be replaced by a PlaceholderAPI placeholder (parsed).

Example:
```yaml
  input: "Hello <papi:player_name>!"
  output: "Hello Krysz_!"
```

# Title

Aliases: `<title>`

Arguments: `<title:'[title]':'[subtitle]':[fadeIn]:[stay]:[fadeOut]>`

This tag sends a title (and subtitle if not empty) to the player with the time of `[fadeIn]:[stay]:[fadeOut]` in ticks (the time must be numbers, if not number, default value for all will be 20).

The title and subtitle supports ALL tags of MiniMessage and MyMessage (custom tags).

Example:
```yaml
  input: "<title:'<red>Welcome':'<sc><blue><papi:player_name>!':10:20:10>"
  output:
    title: <red>Welcome
    subtitle: <blue>ᴋʀʏsᴢ_!
```

# Actionbar

Aliases: `<actionbar>, <acbar>, <bar>`

Arguments: `<actionbar:'[text]'>`

This tag send a actionbar to the player, the [text] support ALL MiniMessage and MyMessage tags.

```yaml
  input: "<actionbar:'<red><sc>Hello world!'>"
  output: "<red>ʜᴇʟʟᴏ ᴡᴏʀʟᴅ!"
```

# Sound

Aliases: `<sound>`

Arguments: `<actionbar:'[namespace:key]':[volume]:[pitch]>`
> Namespace is optional, the default namespace is minecraft:

This tag send a sound to the player, supports custom namespaces and custom resourcepack sounds.

```yaml
  input: "<sound:'minecraft:ambient.caves':0.5:1>"
```

# Repeat

Aliases: `<repeat>`

Arguments: `<repeat:[text]:[amount]:_[ticks]_>`
> Amount is the amount of times to repeat the text.  
> Ticks is every how many ticks the text will be sent, this is optional, for default is 20.  
> The text supports all MiniMessage and MyMessage tags.  

This tag sends a message to the player the number of times and every certain number of ticks indicated in the tag itself.  

## Internal tags:
Tags:
  - `<repeat_amount>`
  - `<repeat_total>`

# EasyPlaceholders

Aliases: `<ap>, <easyph>, <easyplaceholders>`  
Arguments: `<ap:[placeholder]>`

**This tag requires [EasyPlaceholders plugin](https://modrinth.com/plugin/easyplaceholders).**  
This tag will be replaced by placeholder value of placeholder argument of EasyPlaceholders plugin.

# Custom Placeholders

Aliases: `<placeholder>, <p>, <myp>`

Arguments: `<p:placeholder:arguments>`

Example: `<p:color-example:legacy>`

This tag parse the argument to some custom placeholder

See [Placeholders System](https://github.com/Kryz-s/MyMessage/wiki/Placeholders-System)