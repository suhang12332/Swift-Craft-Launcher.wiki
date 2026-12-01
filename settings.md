<span id="settings"></span>

<figure class="topicIcon">
<img width="48" height="48" src="https://swift-craft-launcher-api.pages.dev/api/assets/SwiftCraftLauncher/Assets.xcassets/AppIcon.appiconset/mac128pt1x.png" alt="">
</figure>

# Launcher Settings

Swift Craft Launcher provides various configuration options to customize your experience.

# General Settings

<figure>
<img src="https://swift-craft-launcher-imagebed.pages.dev/help/settings/4-1_1.png" alt="General settings">
</figure>

<div id="settings-language" class="Task">

## Language Selection

<div id="aria-settings-language" class="TaskBody" role="region" aria-hidden="false">

Select the application language. Changes require restarting the application to take effect. (You will be directed to System Settings, where the system manages the language preference.)

Supported languages: Arabic (ar), Danish (da), German (de), English (en), Spanish (es), Finnish (fi), French (fr), Hindi (hi), Italian (it), Japanese (ja), Korean (ko), Norwegian Bokmål (nb), Dutch (nl), Polish (pl), Portuguese (pt), Russian (ru), Swedish (sv), Thai (th), Turkish (tr), Vietnamese (vi), Simplified Chinese (zh-Hans), Traditional Chinese (zh-Hant).

</div>

</div>

<div id="settings-appearance" class="Task">

## Theme Selection

<div id="aria-settings-appearance" class="TaskBody" role="region" aria-hidden="false">

Select theme mode: System, Light, or Dark.

</div>

</div>

<div id="settings-layout-style" class="Task">

## Interface Layout Style

<div id="aria-settings-layout-style" class="TaskBody" role="region" aria-hidden="false">

Set the launcher's interface layout style. Available options: **classic** and **focused**.

**classic** fits a more traditional multi-panel layout, while **focused** emphasizes a cleaner and more content-focused experience.

</div>

</div>

<div id="settings-workdir" class="Task">

## Launcher Working Directory

<div id="aria-settings-workdir" class="TaskBody" role="region" aria-hidden="false">

Set the launcher's working directory. All game files managed by the launcher will be placed in this folder. Can be reset to default value.

<div class="Alert">

*Important:* After changing the working directory, games in the original path will no longer appear in the "Game List". It is recommended to transfer or re-download them. It's best to change the working directory when first opening the launcher.

</div>

</div>

</div>

<div id="settings-download" class="Task">

## Concurrent Download Count

<div id="aria-settings-download" class="TaskBody" role="region" aria-hidden="false">

Set the number of concurrent downloads, range: 1-64. Higher concurrency can improve download speed but also brings greater performance overhead.

</div>

</div>

<div id="settings-sheet-height-limit" class="Task">

## Global Sheet Height Limit

<div id="aria-settings-sheet-height-limit" class="TaskBody" role="region" aria-hidden="false">

Set the maximum height limit for common Sheet panels in the launcher.

This helps control how tall modal panels appear on different screen sizes. Increase it to show more content, or lower it for a more compact layout.

</div>

</div>

# Game Settings

<figure>
<img src="https://swift-craft-launcher-imagebed.pages.dev/help/settings/4-3_1.png" alt="Game settings">
</figure>

<div id="settings-api-source" class="Task">

## Default API Source

<div id="aria-settings-api-source" class="TaskBody" role="region" aria-hidden="false">

Select the default game resource platform data source. Available options: **Modrinth** and **CurseForge**.

</div>

</div>

<div id="settings-version-snapshot" class="Task">

## Show Snapshot Versions

<div id="aria-settings-version-snapshot" class="TaskBody" role="region" aria-hidden="false">

Control whether snapshot versions are included in the game version list.

When enabled, experimental snapshot builds are shown while creating a game or choosing a version. When disabled, only regular release versions are shown.

</div>

</div>

<div id="settings-modpack-export-format" class="Task">

## Modpack Export Format

<div id="aria-settings-modpack-export-format" class="TaskBody" role="region" aria-hidden="false">

Set the default format used when exporting modpacks. Available options: **CurseForge** and **Modrinth**.

If you plan to publish the modpack on CurseForge, choose **CurseForge** format. If you plan to publish it on Modrinth, choose **Modrinth** format.

</div>

</div>

<div id="settings-default-memory" class="Task">

## Default Memory Allocation

<div id="aria-settings-default-memory" class="TaskBody" role="region" aria-hidden="false">

Set the global default memory range (Xms-Xmx).

</div>

</div>

<div id="settings-java-runtime-reinstall" class="Task">

## Java Runtimes and Reinstall

<div id="aria-settings-java-runtime-reinstall" class="TaskBody" role="region" aria-hidden="false">

When the launcher detects usable Java runtime components under your working directory, a **Java runtimes** section appears in Game Settings. Use the pop-up menu to choose which component to work with (for example, the runtime required by a specific Minecraft version line).

The **Help** button next to it shows the selected runtime’s executable path and a summary of the `java --version` output.

**Reinstall:** For the selected component, the launcher **deletes the entire folder** for that component under the runtimes directory, then **downloads and installs it again**. A download progress window opens during the process; after it finishes and the window closes, the list refreshes automatically. Reinstall is disabled while a download is already in progress.

<div class="Alert">

*Note:* When the launcher first downloads a missing component automatically, it uses the same approach—clear that component’s directory first—so the install is consistent.

</div>

</div>

</div>

<div id="settings-sync-language" class="Task">

## Sync Language to options.txt

<div id="aria-settings-sync-language" class="TaskBody" role="region" aria-hidden="false">

Control whether the launcher's current language is automatically written into the game's `options.txt` when creating a new game.

When enabled, newly created game instances will try to use the same language as the launcher by default.

</div>

</div>

<div id="settings-resource-info" class="Task">

## Game Resource Information

<div id="aria-settings-resource-info" class="TaskBody" role="region" aria-hidden="false">

Display cache file count and total size (read-only).

</div>

</div>

<div id="settings-clear-cache" class="Task">

## Clear Cache

<div id="aria-settings-clear-cache" class="TaskBody" role="region" aria-hidden="false">

Clear cached game resource files managed by the launcher.

This can free disk space, but the launcher may need to download the same resources again later when they are needed.

</div>

</div>

# Game Advanced Settings

Game Advanced Settings are per-game-instance settings. This tab is only available after a specific game has been selected.

<figure>
<img src="https://swift-craft-launcher-imagebed.pages.dev/help/settings/4-4_1.png" alt="Game advanced settings">
</figure>

<div id="settings-java-path" class="Task">

## Java Path

<div id="aria-settings-java-path" class="TaskBody" role="region" aria-hidden="false">

Customize the Java executable file path. Can be reset to default value.

Below are MC versions and their minimum required Java versions:

- **1.12** - Java 8

- **1.17** - Java 16

- **1.18** - Java 17

- **1.20.5** - Java 21 (64-bit)

</div>

</div>

<div id="settings-gc" class="Task">

## Garbage Collector

<div id="aria-settings-gc" class="TaskBody" role="region" aria-hidden="false">

Select garbage collector type. Available options are automatically filtered based on Java version.

Available garbage collector options:

- **G1GC** - Java 7+

- **ZGC** - Java 11+

- **Shenandoah** - Java 12+

- **Parallel** - Java 1.0+

- **Serial** - Java 1.0+

</div>

</div>

<div id="settings-performance" class="Task">

## Performance Optimization Preset

<div id="aria-settings-performance" class="TaskBody" role="region" aria-hidden="false">

Select performance optimization level:

- **Disabled** - No optimizations enabled

- **Basic** - Enable basic optimizations

- **Balanced** - Enable memory and thread optimizations (Recommended)

- **Maximum** - Enable all optimizations including Aikar Flags (G1GC only)

</div>

</div>

<div id="settings-memory-range" class="Task">

## Memory Range

<div id="aria-settings-memory-range" class="TaskBody" role="region" aria-hidden="false">

Set a dedicated Xms / Xmx memory range for the current game (512 MB - Maximum memory).

This setting overrides the global default memory allocation and only applies to the currently selected game.

</div>

</div>

<div id="settings-custom-jvm" class="Task">

## Custom JVM Arguments

<div id="aria-settings-custom-jvm" class="TaskBody" role="region" aria-hidden="false">

Manually enter JVM arguments (mutually exclusive with garbage collector and performance optimization).

</div>

</div>

<div id="settings-env-vars" class="Task">

## Environment Variables

<div id="aria-settings-env-vars" class="TaskBody" role="region" aria-hidden="false">

Set environment variables for game runtime.

</div>

</div>

# Player Settings

<figure>
<img src="https://swift-craft-launcher-imagebed.pages.dev/help/settings/4-6_1.png" alt="Player settings">
</figure>

Player Settings are used to manage login behavior, skin site defaults, and authentication-related services.

<div id="settings-ephemeral-login" class="Task">

## Incognito Login

<div id="aria-settings-ephemeral-login" class="TaskBody" role="region" aria-hidden="false">

Controls whether sign-in uses a **private browser session** when authentication happens in the browser.

When enabled, both Microsoft premium login and third-party skin site (Yggdrasil) login use a separate incognito browser window and **do not share cookies with your default system browser**. This helps avoid accidentally using an already signed-in browser account on the same Mac, but you will usually need to **enter your account and password again on each login**.

When disabled, the sign-in flow may reuse an existing browser session, which is more convenient but offers less privacy isolation.

<div class="Alert">

*\[Note\]* This option only affects browser behavior during login. It does not change how saved player profiles or tokens are stored.

</div>

</div>

</div>

<div id="settings-offline-login" class="Task">

## Offline Login

<div id="aria-settings-offline-login" class="TaskBody" role="region" aria-hidden="false">

Control whether offline login is enabled.

When enabled, you can create and use offline player profiles without signing in with a premium account.

</div>

</div>

<div id="settings-history-skin-library" class="Task">

## History Skin Library

<div id="aria-settings-history-skin-library" class="TaskBody" role="region" aria-hidden="false">

Controls whether the History Skin Library entry is shown in the Skin Tool page, and whether successfully uploaded skins are written to the history library.

When disabled, the history library entry is hidden in the Skin Tool page, and newly successful uploads are not saved to the history library.

This toggle does not automatically delete existing history data. To clean it up, remove entries manually in the history library pop-up.

</div>

</div>

<div id="settings-yggdrasil-server" class="Task">

## Default Skin Site / Yggdrasil Server

<div id="aria-settings-yggdrasil-server" class="TaskBody" role="region" aria-hidden="false">

Set the default skin site or Yggdrasil authentication server address.

This is useful when you use third-party authentication systems and want a unified default login source for player profiles.

</div>

</div>

<div id="settings-authlib-injector" class="Task">

## authlib-injector

<div id="aria-settings-authlib-injector" class="TaskBody" role="region" aria-hidden="false">

The Player Settings page displays authlib-injector download and status information.

When using Yggdrasil or other third-party authentication services, the launcher can rely on authlib-injector for compatibility support.

</div>

</div>

<div class="LinkUniversal">

<a href="home" class="xRef AppleTopic">← Back to Index</a>

</div>
