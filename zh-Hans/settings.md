[]{#settings}

<figure class="topicIcon">
<img src="https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher/main/SwiftCraftLauncher/Assets.xcassets/AppIcon.appiconset/mac32pt2x.png" width="30" height="30" />
</figure>

# 启动器设置

Swift Craft Launcher 提供了多种配置选项，让您自定义使用体验。

# 常规设置 {#常规设置 .Name style="margin-top: 0.8em;"}

![常规设置](https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher-HelpBook/main/settings/4-1_1.png)

::: {#settings-language .Task}
## 语言 {#语言 .Name aria-controls="aria-settings-language"}

::: {#aria-settings-language .TaskBody role="region" aria-hidden="false"}
您可以设置启动器界面语言。更改将在重启启动器后生效。
:::
:::

::: {#settings-appearance .Task}
## 外观 {#外观 .Name aria-controls="aria-settings-appearance"}

::: {#aria-settings-appearance .TaskBody role="region" aria-hidden="false"}
您可以将启动器外观设置为浅色、深色或跟随系统。效果如下所示。

![浅色外观](https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher-HelpBook/main/settings/4-1-2_1.png)

![深色外观](https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher-HelpBook/main/settings/4-1-2_2.png)
:::
:::

::: {#settings-workdir .Task}
## 工作目录 {#工作目录 .Name aria-controls="aria-settings-workdir"}

::: {#aria-settings-workdir .TaskBody role="region" aria-hidden="false"}
您可以设置启动器的工作目录。启动器管理的所有游戏文件都将放在此文件夹中，如下所示。

![工作目录设置](https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher-HelpBook/main/settings/4-1-3_1.png)

![工作目录效果](https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher-HelpBook/main/settings/4-1-3_2.png)

::: Alert
*【重要】*更改工作目录后，原始路径中的游戏将不再出现在\"游戏列表\"中。建议转移或重新下载它们。最好在首次打开启动器时更改工作目录。
:::
:::
:::

::: {#settings-download .Task}
## 下载设置 {#下载设置 .Name aria-controls="aria-settings-download"}

::: {#aria-settings-download .TaskBody role="region" aria-hidden="false"}
并行下载数量在很大程度上决定了您的下载速度，但更高的并发性也会带来更大的性能开销。

如果您不熟悉 Minecraft 版本 URL、Modrinth API URL 和 Git 代理 URL 的含义，请不要修改它们。更改它们可能导致游戏资源下载失败。

如果您意外更改了它们，请将它们恢复为默认值：

-   **Minecraft 版本 URL**：`https://launchermeta.mojang.com/mc/game/version_manifest.json`{.CodeLine}

-   **Modrinth API URL**：`https://api.modrinth.com/v2`{.CodeLine}

-   **Git 代理 URL**：`https://ghfast.top`{.CodeLine}
:::
:::

# 标签页 {#标签页 .Name style="margin-top: 0.8em;"}

::: Alert
*【注】*数据包功能正在开发中。请关注更新。
:::

# 游戏设置 {#游戏设置 .Name style="margin-top: 0.8em;"}

![游戏设置](https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher-HelpBook/main/settings/4-3_1.png)

::: {#settings-dependency .Task}
## 自动依赖处理 {#自动依赖处理 .Name aria-controls="aria-settings-dependency"}

::: {#aria-settings-dependency .TaskBody role="region" aria-hidden="false"}
启用此选项后，下载资源所需的任何依赖项将自动下载，不会弹出通知。以下页面将不会出现。

![依赖项弹窗](https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher-HelpBook/main/settings/4-3-1_1.png)
:::
:::

::: {#settings-java .Task}
## Java 路径 {#java-路径 .Name aria-controls="aria-settings-java"}

::: {#aria-settings-java .TaskBody role="region" aria-hidden="false"}
您可以更改此选项以选择不同的 Java 版本来启动游戏。

以下是 MC 版本及其最低要求的 Java 版本：

-   **1.12** - Java 8

-   **1.17** - Java 16

-   **1.18** - Java 17

-   **1.20.5** - Java 21 (64-bit)
:::
:::

::: {#settings-memory .Task}
## 全局内存分配 {#全局内存分配 .Name aria-controls="aria-settings-memory"}

::: {#aria-settings-memory .TaskBody role="region" aria-hidden="false"}
您可以控制分配给游戏的内存量。最小值为 512MB。通常，较大的模组包需要更多内存。
:::
:::

::: LinkUniversal
[← 返回目录](index.html#index){.xRef .AppleTopic}
:::
