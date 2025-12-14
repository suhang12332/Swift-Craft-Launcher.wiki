[]{#settings}

<figure class="topicIcon">
<img src="https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher/main/SwiftCraftLauncher/Assets.xcassets/AppIcon.appiconset/mac32pt2x.png" width="30" height="30" />
</figure>

# Launcher Settings

Swift Craft Launcher provides various configuration options to customize your experience.

# General Settings {#general-settings .Name style="margin-top: 0.8em;"}

![General settings](https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher-HelpBook/main/settings/4-1_1.png)

::: {#settings-language .Task}
## Language {#language .Name aria-controls="aria-settings-language"}

::: {#aria-settings-language .TaskBody role="region" aria-hidden="false"}
You can set the launcher interface language. Changes will take effect after restarting the launcher.
:::
:::

::: {#settings-appearance .Task}
## Appearance {#appearance .Name aria-controls="aria-settings-appearance"}

::: {#aria-settings-appearance .TaskBody role="region" aria-hidden="false"}
You can set the launcher appearance to light, dark, or follow system. The effects are shown below.

![Light appearance](https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher-HelpBook/main/settings/4-1-2_1.png)

![Dark appearance](https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher-HelpBook/main/settings/4-1-2_2.png)
:::
:::

::: {#settings-workdir .Task}
## Working Directory {#working-directory .Name aria-controls="aria-settings-workdir"}

::: {#aria-settings-workdir .TaskBody role="region" aria-hidden="false"}
You can set the launcher\'s working directory. All game files managed by the launcher will be placed in this folder, as shown below.

![Working directory settings](https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher-HelpBook/main/settings/4-1-3_1.png)

![Working directory effect](https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher-HelpBook/main/settings/4-1-3_2.png)

::: Alert
*Important:* After changing the working directory, games in the original path will no longer appear in the \"Game List\". It is recommended to transfer or re-download them. It\'s best to change the working directory when first opening the launcher.
:::
:::
:::

::: {#settings-download .Task}
## Download Settings {#download-settings .Name aria-controls="aria-settings-download"}

::: {#aria-settings-download .TaskBody role="region" aria-hidden="false"}
The number of parallel downloads largely determines your download speed, but higher concurrency also brings greater performance overhead.

If you are not familiar with the meanings of Minecraft Version URL, Modrinth API URL, and Git Proxy URL, please do not modify them. Changing them may cause game resource download failures.

If you accidentally change them, restore them to their default values:

-   **Minecraft Version URL**: `https://launchermeta.mojang.com/mc/game/version_manifest.json`{.CodeLine}

-   **Modrinth API URL**: `https://api.modrinth.com/v2`{.CodeLine}

-   **Git Proxy URL**: `https://ghfast.top`{.CodeLine}
:::
:::

# Tabs {#tabs .Name style="margin-top: 0.8em;"}

::: Alert
*Note:* The data pack feature is under development. Please stay tuned for updates.
:::

# Game Settings {#game-settings .Name style="margin-top: 0.8em;"}

![Game settings](https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher-HelpBook/main/settings/4-3_1.png)

::: {#settings-dependency .Task}
## Automatic Dependency Handling {#automatic-dependency-handling .Name aria-controls="aria-settings-dependency"}

::: {#aria-settings-dependency .TaskBody role="region" aria-hidden="false"}
When this option is enabled, any dependencies required for downloading resources will be automatically downloaded without showing notifications. The following page will not appear.

![Dependency popup](https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher-HelpBook/main/settings/4-3-1_1.png)
:::
:::

::: {#settings-java .Task}
## Java Path {#java-path .Name aria-controls="aria-settings-java"}

::: {#aria-settings-java .TaskBody role="region" aria-hidden="false"}
You can change this option to select different Java versions to launch the game.

Below are MC versions and their minimum required Java versions:

-   **1.12** - Java 8

-   **1.17** - Java 16

-   **1.18** - Java 17

-   **1.20.5** - Java 21 (64-bit)
:::
:::

::: {#settings-memory .Task}
## Global Memory Allocation {#global-memory-allocation .Name aria-controls="aria-settings-memory"}

::: {#aria-settings-memory .TaskBody role="region" aria-hidden="false"}
You can control the amount of memory allocated to the game. The minimum value is 512MB. Generally, larger modpacks require more memory.
:::
:::

::: LinkUniversal
[← Back to Index](index.html#index){.xRef .AppleTopic}
:::
