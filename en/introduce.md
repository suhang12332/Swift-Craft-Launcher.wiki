[]{#introduce}

<figure class="topicIcon">
<img src="https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher/main/SwiftCraftLauncher/Assets.xcassets/AppIcon.appiconset/mac32pt2x.png" width="30" height="30" />
</figure>

# Project Overview

Swift Craft Launcher is a native macOS Minecraft launcher built with SwiftUI, providing a smooth and efficient gaming experience. Designed for modern macOS systems, it features comprehensive mod loader support, Microsoft account authentication, and intuitive game management.

::: {#core-features .Task}
## Core Features {#core-features .Name aria-controls="aria-core-features"}

::: {#aria-core-features .TaskBody role="region" aria-hidden="false"}
-   **Multi-version Minecraft Support** - ARM: 1.13+, Intel: Untested

-   **Microsoft Account Authentication** - Secure OAuth integration with device code flow support

-   **Mod Loader Support** - Fabric, Quilt, Forge, and NeoForge with automatic installation

-   **Resource Management** - One-click installation of mods, data packs, shaders, and resource packs
:::
:::

::: {#user-experience .Task}
## User Experience {#user-experience .Name aria-controls="aria-user-experience"}

::: {#aria-user-experience .TaskBody role="region" aria-hidden="false"}
-   **Native macOS Design** - Built with SwiftUI, following Apple Human Interface Guidelines

-   **Multi-language Support** - Localized interface with flag indicators

-   **Smart Path Management** - Finder-style breadcrumb navigation with automatic path truncation

-   **Performance Optimization** - Efficient caching and memory management
:::
:::

::: {#advanced-config .Task}
## Advanced Configuration {#advanced-configuration .Name aria-controls="aria-advanced-config"}

::: {#aria-advanced-config .TaskBody role="region" aria-hidden="false"}
-   **Java Management** - Independent Java path configuration for each profile with automatic version detection

-   **Memory Allocation** - Visual slider for setting Xms/Xmx parameters

-   **Custom Launch Arguments** - Custom JVM and game parameters *(Coming Soon)*
:::
:::

::: {#system-requirements .Task}
## System Requirements {#system-requirements .Name aria-controls="aria-system-requirements"}

::: {#aria-system-requirements .TaskBody role="region" aria-hidden="false"}
-   **macOS**: 14.0 or later

-   **Java**: 8 or later (for Minecraft runtime)
:::
:::

# Installation {#installation .Name style="margin-top: 0.8em;"}

::: {#install-homebrew .Task}
## Using Homebrew Tap (Recommended) {#using-homebrew-tap-recommended .Name aria-controls="aria-install-homebrew"}

::: {#aria-install-homebrew .TaskBody role="region" aria-hidden="false"}
`brew install --cask suhang12332/swiftcraftlauncher/swift-craft-launcher`{.CodeLine} `brew tap suhang12332/swiftcraftlauncher`{.CodeLine} `brew install --cask swift-craft-launcher`{.CodeLine}\

**Tip:** We\'ve created a dedicated [Homebrew Tap](https://github.com/suhang12332/homebrew-swiftcraftlauncher){.URL} for SwiftCraft Launcher.
:::
:::

::: {#install-release .Task}
## Pre-built Releases {#pre-built-releases .Name aria-controls="aria-install-release"}

::: {#aria-install-release .TaskBody role="region" aria-hidden="false"}
Download the latest version from [GitHub Releases](https://github.com/suhang12332/Swift-Craft-Launcher/releases/latest){.URL}.

::: Alert
*Note:* All currently available versions are beta releases; stable versions are coming soon.
:::
:::
:::

::: {#install-source .Task}
## Build from Source {#build-from-source .Name aria-controls="aria-install-source"}

::: {#aria-install-source .TaskBody role="region" aria-hidden="false"}
1.  **Clone the repository**

    `git clone https://github.com/suhang12332/Swift-Craft-Launcher.git`{.CodeLine} `cd Swift-Craft-Launcher`{.CodeLine}

2.  **Open in Xcode**

    `open SwiftCraftLauncher.xcodeproj`{.CodeLine}

3.  **Build and Run** using Xcode (⌘R)

**Build Requirements:**

-   Xcode 13.0+

-   Swift 5.5+
:::
:::

# Technical Architecture {#technical-architecture .Name style="margin-top: 0.8em;"}

::: table-wrapper
  Component              Technology
  ---------------------- -------------
  UI Framework           SwiftUI
  Programming Language   Swift
  Reactive Programming   Combine
  Target Platform        macOS 14.0+
:::

# License and Acknowledgments {#license-and-acknowledgments .Name style="margin-top: 0.8em;"}

::: {#info .Task}
## Open Source License {#open-source-license .Name aria-controls="aria-info"}

::: {#aria-info .TaskBody role="region" aria-hidden="false"}
This project is licensed under the GNU Affero General Public License v3.0. See the LICENSE file for details.

**Community and Support**

-   **Official QQ Group**: [1057517524](https://qm.qq.com/cgi-bin/qm/qr?k=1057517524){.URL}

-   **Issue Reports**: [GitHub Issues](https://github.com/suhang12332/Swift-Craft-Launcher/issues){.URL}

-   **Feature Suggestions**: [GitHub Discussions](https://github.com/suhang12332/Swift-Craft-Launcher/discussions){.URL}

**Acknowledgments**

Special thanks to the following projects for their contributions to this launcher:

-   [Archify - macOS Application Universal Binary Optimization Tool](https://github.com/Oct4Pie/archify){.URL}
:::
:::

::: LinkUniversal
[← Back to Index](index.html#index){.xRef .AppleTopic}
:::
