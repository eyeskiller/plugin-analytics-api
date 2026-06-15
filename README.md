# Plugin Analytics API

This is a lightweight, asynchronous usage tracking API for your Spigot/Paper Minecraft plugins. It allows you to safely track plugin usage without collecting sensitive server information (like IP addresses), using anonymous UUIDs.

It also automatically checks your central analytics server for updates and notifies server admins in the console if a newer version of the plugin is available!

## How to Integrate

### 1. Add the Repository
In your plugin's `build.gradle` (or `build.gradle.kts`), add the JitPack repository:

```gradle
repositories {
    mavenCentral()
    maven { url = "https://jitpack.io" }
}
```

### 2. Add the Dependency
Add the dependency to your project. Replace `v1.1.0` with the latest version tag.

```gradle
dependencies {
    implementation 'com.github.eyeskiller:plugin-analytics-api:v1.1.0'
}
```

### 3. Setup ShadowJar
Because this is not a library included in the Spigot API, you **must** package it into your plugin's `.jar` using the Gradle Shadow plugin:

```gradle
plugins {
    id 'java'
    id 'com.github.johnrengelman.shadow' version '8.1.1'
}

build {
    dependsOn shadowJar
}
```

### 4. Initialize in Your Plugin

In your main `JavaPlugin` class, initialize the tracker in the `onEnable()` method:

```java
import online.bechatbot.analytics.AnalyticsTracker;
import org.bukkit.plugin.java.JavaPlugin;

public class MyAwesomePlugin extends JavaPlugin {

    @Override
    public void onEnable() {
        // Initialize with your plugin instance and your tracking API URL
        AnalyticsTracker analytics = new AnalyticsTracker(this, "https://analytics.bechatbot.online/api/track");
        
        // Send the STARTUP event!
        analytics.sendEvent("STARTUP");
    }
}
```

That's it! The API will automatically gather server software, Java versions, and player counts asynchronously without lagging the main server thread.

---

### Support
If you like our work, feel free to support us at [Ko-fi](https://ko-fi.com/eyeskiller)! ❤️
