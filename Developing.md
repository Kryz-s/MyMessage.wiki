You want create and add your custom tags? You can make it with my Register System Tag!

# 1. Compile the plugin

> If you have the jar from Spigot, skip this step.

Open the project in IntellIJ, VSCode or your favorite code editor.

Compile the project with `./gradle build` or use the jar on spigot

Choose MyMessage-REALEASE-all.jar

# 2. Add the jar to your project

Open your project and setup the jar.

Reload your project.

# 3. Create your Custom Tag

You have 2 options of a Tag, NormalTags (replace a text) and PlayerTags (involves a player)

## 1. NormalTags
For example, a tag to use legacy colors with the MiniMessage format

```java

public class LegacyTag implements NormalTags {

    public static final LegacyTag LEGACY_TAG = new LegacyTag();
    private static final Map<Character, String> MAP = new HashMap<>();
    
    static {
        MAP.put('a', "yellow");
        MAP.put('b', "bold");
        // More legacy - minimessage format
    }

    @Override
    public @NotNull BiFunction<ArgumentQueue, Context, Tag> getFunction(TagImpl tag) {
        return ((argumentQueue, context) -> {
            final String value = argumentQueue.popOr("Put an argument").value();
            final String result = MAP.getOrDefault(value.charAt(0), "white");
            final String legacy = "<" + result + ">";
            return Tag.preProcessParsed(legacy);
        });
    }

    @Override
    public @NotNull Component process(@NotNull Component component) {
        return component;
    }

    @Override
    public @NotNull Set<String> getNames() {
        return Set.of("l", "legacy");
    }
}


public final class MyTags extends JavaPlugin {

    @Override
    public void onEnable(){

        BaseTag.addNormal(LegacyTag.LEGACY_TAG);
    }
}
```

## 2. PlayerTags

For example, a tag to send a message to the player.

```java
public class SendMessageTag implements PlayerTags {

    public static final SendMessageTag MESSAGE_TAG = new SendMessageTag();

    @Override
    public @NotNull TagResolver getTagResolver(OfflinePlayer offlinePlayer) {
        return TagResolver.resolver(
                getNames(),
                ((argumentQueue, context) -> {
                    final String value = argumentQueue.popOr("Put the message").value();
                    final var component = ComponentProcessor.asMiniMessage(value, offlinePlayer);
                    MyAdventureUtils.player(offlinePlayer.getUniqueId()).sendMessage(component);
                   return Tag.preProcessParsed(""); 
                })
        );
    }

    @Override
    public @NotNull Component process(@NotNull Component component) {
        return component;
    }

    @Override
    public @NotNull Set<String> getNames() {
        return Set.of("send", "message");
    }
}

public final class MyTags extends JavaPlugin {

    @Override
    public void onEnable(){

        BaseTag.addPlayer(SendMessageTag.MESSAGE_TAG);
    }
}
```