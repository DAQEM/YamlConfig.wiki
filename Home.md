## YAML Config: A Minecraft Configuration Mod

### Overview

YAML Config is a powerful Minecraft configuration mod that enables mod developers to create and manage configuration settings using the YAML file format. It offers a user-friendly GUI, extensive support for data types, and robust networking for client-server synchronization.  

### Features

* **YAML File Format:**  YAML Config utilizes the YAML file format, known for its readability and ease of use. 
* **GUI Interface:**  A well-designed GUI allows players to easily navigate and edit their configuration settings. 
* **Extensive Data Type Support:**  The mod supports a wide range of data types, including:
    * **Primitive Types:**  `boolean`, `int`, `float`, `double`, `String`, `ResourceLocation`, `Registry`
    * **Collections:** `List`, `Map` 
    * **Date and Time:**  `LocalDateTime`

* **Server-Client Synchronization:**  Changes made to configurations on the server are automatically synchronized to clients, ensuring consistency across the gameplay experience.
* **Modpack Support:**  The mod is designed to work seamlessly with existing modpacks, offering a flexible and expandable configuration system.
* **Validation and Error Handling:**  The mod includes robust validation and error handling, ensuring that configurations meet the expected requirements.

### Installation and Usage

#### Installation

1.  **Download the mod:**  Download the latest version of YAML Config from the mod's official website, CurseForge, or Modrinth.
2.  **Place the mod file:**  Move the downloaded JAR file into the "mods" folder within your Minecraft directory.
3.  **Launch Minecraft:**  Start Minecraft and join a world.

#### Usage

1. **Open the Configs Screen:**
    * **Client-Side:**  Press the "Esc" key to open the main menu, and then click on the "Mods" button. Select YAML Config from the list of mods. 
    * **Server-Side:**  As a server administrator, you will need to provide access to the Configs Screen to players. This can be done through server permissions or by providing a command to grant access. 

2.  **Navigate to the Config:**  The Configs Screen displays a list of available configurations. Select the mod whose configuration you want to modify. 

3.  **Edit Config Entries:**  The Config Screen displays the available settings.  Each entry includes:
    * **Key:** The name of the setting. 
    * **Value:** The current value of the setting.
    * **Input Field:** A field for editing the value.
    * **Reset Button:**  A button for resetting the value back to its default.

4. **Save Changes:**  Click the "Save Changes" button to save your modifications.  The mod will automatically save the changes to the configuration file and synchronize them with other players on the server (if applicable).

### Development

#### Creating Configurations

**1.  Define a Config Class:**

*   Create a new Java class within your mod's codebase that represents your mod's configuration.
*   Use the `IConfig` interface from the YAML Config library. 

```java
import com.daqem.yamlconfig.api.config.ConfigType;
import com.daqem.yamlconfig.api.config.IConfig;
import com.daqem.yamlconfig.api.config.entry.IConfigEntry;
import com.daqem.yamlconfig.impl.config.ConfigBuilder;

public class MyModConfig implements IConfig {

    public IConfigEntry<Boolean> debug;

    public MyModConfig() {
        ConfigBuilder builder = new ConfigBuilder("mymod", "mymod-config", ConfigExtension.YAML, ConfigType.CLIENT);
        debug = builder.defineBoolean("debug", false)
                .withComments("Whether debug mode is enabled for the mod.")
                .dontSync();
        // Add more config entries using the builder
    }

    @Override
    public String getModId() {
        return "mymod";
    }

    @Override
    public String getName() {
        return "mymod-config";
    }

    @Override
    public ConfigType getType() {
        return ConfigType.CLIENT;
    }

}
```

**2.  Define Config Entries:**

*   Use the `ConfigBuilder` class to define the settings for your configuration. 
*   Choose the appropriate data type for each entry using the `define*` methods.

```java
// Example of defining a boolean entry:
debug = builder.defineBoolean("debug", false); 

// Example of defining an integer entry with range:
intEntry = builder.defineInteger("intEntry", 10, 0, 100); // Min 0, Max 100

// Example of defining a string entry with pattern:
stringEntry = builder.defineString("stringEntry", "test", "test\\d+"); 

// Example of defining a registry entry:
registryEntry = builder.defineRegistry("registryEntry", Blocks.GRASS_BLOCK, BuiltInRegistries.BLOCK);

// Example of defining a list:
stringListEntry = builder.defineStringList("stringListEntry", List.of("test1", "test2", "test3"), 3, 10); // Min 3, Max 10

// Example of defining a map:
integerMapEntry = builder.defineIntegerMap("integerMapEntry", Map.of("test1", 1, "test2", 2, "test3", 3), 3, 10); // Min 3, Max 10
```

**3.  Build the Configuration:**

*   Call the `build()` method on the `ConfigBuilder` to create your configuration. 
*   Store the configuration in a static field for easy access within your mod's code.

```java
public MyModConfig() {
    ConfigBuilder builder = new ConfigBuilder("mymod", "mymod-config", ConfigExtension.YAML, ConfigType.CLIENT);
    // ... define config entries 
    config = builder.build(); 
}
```

**4.  Access Config Values in Your Code:**

*   Use the `get()` method to retrieve the current value of a config entry.
*   Use the `set()` method to modify the value of a config entry.

```java
// Example:
boolean debugEnabled = config.debug.get(); // Retrieve the current value of the "debug" setting

if (debugEnabled) {
    // Perform debug-related actions 
}

config.intEntry.set(25); // Set the value of the "intEntry" to 25
```

#### Config Type

*   **`ConfigType.CLIENT`:**  Client-side configurations are specific to the client who has installed the mod. They are not shared with other players on the server.
*   **`ConfigType.SERVER`:**  Server-side configurations are shared between all players on the server.  Changes made to a server-side configuration by one player will be reflected for all players.
*   **`ConfigType.COMMON`:**  Common configurations are shared between both clients and the server. They can be edited on either side, and the changes will be synchronized.

#### Server-Side Configuration

*   Create a separate config class for your server-side configurations.
*   Mark the config type as `ConfigType.SERVER` for server-specific configurations.

#### Using Custom Data Types

*   Use the `IConfigEntryType` interface to register custom data types with the YAML Config mod. 
*   Implement a custom serializer for handling the serialization and deserialization of your custom data type.

#### Modpack Configuration

*   If you are creating a modpack, you can use YAML Config to define the configuration settings for your modpack. 
*   Place the configuration file for your modpack in the "config" folder within your modpack's directory.

#### Examples

```java
// Example: Basic client-side configuration

public class MyModConfig implements IConfig {

    public IConfigEntry<Boolean> debug;
    public IConfigEntry<Integer> testInt;

    public MyModConfig() {
        ConfigBuilder builder = new ConfigBuilder("mymod", "mymod-config", ConfigExtension.YAML, ConfigType.CLIENT);

        debug = builder.defineBoolean("debug", false)
                .withComments("Whether debug mode is enabled for the mod.");

        testInt = builder.defineInteger("testInt", 10, 0, 100);

        config = builder.build();
    }

    @Override
    public String getModId() {
        return "mymod";
    }

    @Override
    public String getName() {
        return "mymod-config";
    }

    @Override
    public ConfigType getType() {
        return ConfigType.CLIENT;
    }
}
```

```java
// Example: Custom data type for a Block

public class BlockConfigEntry implements IConfigEntry<Block> {

    private final String key;
    private Block value;
    private Block defaultValue;

    public BlockConfigEntry(String key, Block defaultValue) {
        this.key = key;
        this.defaultValue = defaultValue;
    }

    @Override
    public String getKey() {
        return key;
    }

    @Override
    public Block get() {
        return value;
    }

    @Override
    public void set(Block value) {
        this.value = value;
    }

    @Override
    public Block getDefaultValue() {
        return defaultValue;
    }

    public static class Serializer implements IConfigEntrySerializer<BlockConfigEntry, Block> {

        @Override
        public void encodeNode(BlockConfigEntry configEntry, NodeTuple nodeTuple) {
            if (nodeTuple.getValueNode() instanceof ScalarNode scalarNode && scalarNode.getTag().equals(Tag.STR)) {
                String blockId = scalarNode.getValue();
                configEntry.setValue(Registry.BLOCK.get(ResourceLocation.parse(blockId)));
            }
        }

        @Override
        public NodeTuple decodeNode(BlockConfigEntry configEntry) {
            ScalarNode keyNode = configEntry.createKeyNode();
            ResourceLocation blockKey = Registry.BLOCK.getKey(configEntry.get());
            ScalarNode valueNode = new ScalarNode(Tag.STR, blockKey.toString(), ScalarStyle.SINGLE_QUOTED);
            return new NodeTuple(keyNode, valueNode);
        }

        @Override
        public void valueToNetwork(RegistryFriendlyByteBuf buf, BlockConfigEntry configEntry, Block value) {
            buf.writeResourceLocation(Registry.BLOCK.getKey(value));
        }

        @Override
        public Block valueFromNetwork(RegistryFriendlyByteBuf buf) {
            return Registry.BLOCK.get(buf.readResourceLocation());
        }

        @Override
        public void toNetwork(RegistryFriendlyByteBuf buf, BlockConfigEntry configEntry) {
            buf.writeUtf(configEntry.getKey());
            buf.writeResourceLocation(Registry.BLOCK.getKey(configEntry.get()));
        }

        @Override
        public BlockConfigEntry fromNetwork(RegistryFriendlyByteBuf buf) {
            String key = buf.readUtf();
            ResourceLocation blockKey = buf.readResourceLocation();
            return new BlockConfigEntry(key, Registry.BLOCK.get(blockKey));
        }
    }
}

// Example: Usage of custom BlockConfigEntry

public class MyModConfig implements IConfig {

    public BlockConfigEntry testBlock;

    public MyModConfig() {
        ConfigBuilder builder = new ConfigBuilder("mymod", "mymod-config", ConfigExtension.YAML, ConfigType.CLIENT);

        testBlock = builder.defineRegistry("testBlock", Blocks.GRASS_BLOCK, BuiltInRegistries.BLOCK);

        config = builder.build();
    }

    @Override
    public String getModId() {
        return "mymod";
    }

    @Override
    public String getName() {
        return "mymod-config";
    }

    @Override
    public ConfigType getType() {
        return ConfigType.CLIENT;
    }
}
```

### Advanced Topics

####  GUI Customization

*   Explore using custom GUI components for specific data types. 
*   Create themes or styles for your configuration GUI, providing more visual options to users.

####  Dynamic Configuration

*   Create dynamic configuration settings that change based on gameplay events or the state of the game.
*   Implement listeners or observers to trigger changes to the GUI or config values.

####  Mod Integration

*   Create APIs that allow other mods to interact with your configuration system, sharing or using config values.

####  Performance Optimization

*   Implement caching strategies for loading and saving configuration data.
*   Use efficient data structures and algorithms. 

### Conclusion

YAML Config is a powerful tool for mod developers seeking to create flexible and user-friendly configuration systems in Minecraft.  It offers a modern approach to managing configuration settings, leveraging the YAML file format and a robust set of features. By following the development guidelines and exploring advanced techniques, you can build sophisticated and engaging configuration experiences for your mods and players.