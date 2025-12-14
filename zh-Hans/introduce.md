[]{#introduce}

<figure class="topicIcon">
<img src="https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher/main/SwiftCraftLauncher/Assets.xcassets/AppIcon.appiconset/mac32pt2x.png" width="30" height="30" />
</figure>

# 项目概览

Swift Craft Launcher 是一款使用 SwiftUI 构建的原生 macOS Minecraft 启动器，提供流畅高效的游戏体验。专为现代 macOS 系统设计，具有全面的模组加载器支持、Microsoft 账户认证和直观的游戏管理功能。

::: {#core-features .Task}
## 基础功能 {#基础功能 .Name aria-controls="aria-core-features"}

::: {#aria-core-features .TaskBody role="region" aria-hidden="false"}
-   **多版本 Minecraft 支持** - ARM：1.13+，Intel：未测试

-   **Microsoft 账户认证** - 安全的 OAuth 集成，支持设备代码流程

-   **模组加载器支持** - Fabric、Quilt、Forge 和 NeoForge，支持自动安装

-   **资源管理** - 一键安装模组、数据包、着色器和资源包
:::
:::

::: {#user-experience .Task}
## 用户体验 {#用户体验 .Name aria-controls="aria-user-experience"}

::: {#aria-user-experience .TaskBody role="region" aria-hidden="false"}
-   **原生 macOS 设计** - 使用 SwiftUI 构建，遵循 Apple 人机界面指南

-   **多语言支持** - 本地化界面，带国旗指示器

-   **智能路径管理** - Finder 风格的面包屑导航，自动截断长路径

-   **性能优化** - 高效的缓存和内存管理
:::
:::

::: {#advanced-config .Task}
## 高级配置 {#高级配置 .Name aria-controls="aria-advanced-config"}

::: {#aria-advanced-config .TaskBody role="region" aria-hidden="false"}
-   **Java 管理** - 每个配置文件独立的 Java 路径配置，支持自动版本检测

-   **内存分配** - 可视化滑块设置 Xms/Xmx 参数

-   **自定义启动参数** - 自定义 JVM 和游戏参数 *（即将推出）*
:::
:::

::: {#system-requirements .Task}
## 系统要求 {#系统要求 .Name aria-controls="aria-system-requirements"}

::: {#aria-system-requirements .TaskBody role="region" aria-hidden="false"}
-   **macOS**：14.0 或更高版本

-   **Java**：8 或更高版本（用于 Minecraft 运行时）
:::
:::

# 安装 {#安装 .Name style="margin-top: 0.8em;"}

::: {#install-homebrew .Task}
## 使用 Homebrew Tap（推荐） {#使用-homebrew-tap推荐 .Name aria-controls="aria-install-homebrew"}

::: {#aria-install-homebrew .TaskBody role="region" aria-hidden="false"}
`brew install --cask suhang12332/swiftcraftlauncher/swift-craft-launcher`{.CodeLine} `brew tap suhang12332/swiftcraftlauncher`{.CodeLine} `brew install --cask swift-craft-launcher`{.CodeLine}\

**提示：**我们为 SwiftCraft Launcher 创建了专门的 [Homebrew Tap](https://github.com/suhang12332/homebrew-swiftcraftlauncher){.URL}。
:::
:::

::: {#install-release .Task}
## 预编译版本 {#预编译版本 .Name aria-controls="aria-install-release"}

::: {#aria-install-release .TaskBody role="region" aria-hidden="false"}
从 [GitHub Releases](https://github.com/suhang12332/Swift-Craft-Launcher/releases/latest){.URL} 下载最新版本。

::: Alert
*【注】*所有当前可用版本均为测试版本；稳定版本即将推出。
:::
:::
:::

::: {#install-source .Task}
## 从源码构建 {#从源码构建 .Name aria-controls="aria-install-source"}

::: {#aria-install-source .TaskBody role="region" aria-hidden="false"}
1.  **克隆仓库**

    `git clone https://github.com/suhang12332/Swift-Craft-Launcher.git`{.CodeLine} `cd Swift-Craft-Launcher`{.CodeLine}

2.  **在 Xcode 中打开**

    `open SwiftCraftLauncher.xcodeproj`{.CodeLine}

3.  **构建并运行** 使用 Xcode (⌘R)

**构建要求：**

-   Xcode 13.0+

-   Swift 5.5+
:::
:::

# 技术架构 {#技术架构 .Name style="margin-top: 0.8em;"}

::: table-wrapper
  组件         技术
  ------------ -------------
  UI 框架      SwiftUI
  编程语言     Swift
  响应式编程   Combine
  目标平台     macOS 14.0+
:::

# 许可和致谢 {#许可和致谢 .Name style="margin-top: 0.8em;"}

::: {#info .Task}
## 开源许可 {#开源许可 .Name aria-controls="aria-info"}

::: {#aria-info .TaskBody role="region" aria-hidden="false"}
本项目采用 GNU Affero 通用公共许可证 v3.0 许可。详情请参阅 LICENSE 文件。

**社区与支持**

-   **官方 QQ 群**：[1057517524](https://qm.qq.com/cgi-bin/qm/qr?k=1057517524){.URL}

-   **问题报告**：[GitHub Issues](https://github.com/suhang12332/Swift-Craft-Launcher/issues){.URL}

-   **功能建议**：[GitHub Discussions](https://github.com/suhang12332/Swift-Craft-Launcher/discussions){.URL}

**致谢**

特别感谢以下项目对本启动器的贡献：

-   [Archify - macOS 应用程序通用二进制优化工具](https://github.com/Oct4Pie/archify){.URL}
:::
:::

::: LinkUniversal
[← 返回目录](index.html#index){.xRef .AppleTopic}
:::
