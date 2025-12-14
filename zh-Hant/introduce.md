[]{#introduce}

<figure class="topicIcon">
<img src="https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher/main/SwiftCraftLauncher/Assets.xcassets/AppIcon.appiconset/mac32pt2x.png" width="30" height="30" />
</figure>

# 專案概覽

Swift Craft Launcher 是一款使用 SwiftUI 構建的原生 macOS Minecraft 啟動器，提供流暢高效的遊戲體驗。專為現代 macOS 系統設計，具有全面的模組載入器支援、Microsoft 帳戶認證和直觀的遊戲管理功能。

::: {#core-features .Task}
## 基礎功能 {#基礎功能 .Name aria-controls="aria-core-features"}

::: {#aria-core-features .TaskBody role="region" aria-hidden="false"}
-   **多版本 Minecraft 支援** - ARM：1.13+，Intel：未測試

-   **Microsoft 帳戶認證** - 安全的 OAuth 整合，支援設備代碼流程

-   **模組載入器支援** - Fabric、Quilt、Forge 和 NeoForge，支援自動安裝

-   **資源管理** - 一鍵安裝模組、資料包、著色器和資源包
:::
:::

::: {#user-experience .Task}
## 用戶體驗 {#用戶體驗 .Name aria-controls="aria-user-experience"}

::: {#aria-user-experience .TaskBody role="region" aria-hidden="false"}
-   **原生 macOS 設計** - 使用 SwiftUI 構建，遵循 Apple 人機介面指南

-   **多語言支援** - 本地化介面，帶國旗指示器

-   **智能路徑管理** - Finder 風格的面包屑導航，自動截斷長路徑

-   **性能優化** - 高效的快取和記憶體管理
:::
:::

::: {#advanced-config .Task}
## 高級配置 {#高級配置 .Name aria-controls="aria-advanced-config"}

::: {#aria-advanced-config .TaskBody role="region" aria-hidden="false"}
-   **Java 管理** - 每個配置檔案獨立的 Java 路徑配置，支援自動版本檢測

-   **記憶體分配** - 可視化滑塊設置 Xms/Xmx 參數

-   **自定義啟動參數** - 自定義 JVM 和遊戲參數 *（即將推出）*
:::
:::

::: {#system-requirements .Task}
## 系統要求 {#系統要求 .Name aria-controls="aria-system-requirements"}

::: {#aria-system-requirements .TaskBody role="region" aria-hidden="false"}
-   **macOS**：14.0 或更高版本

-   **Java**：8 或更高版本（用於 Minecraft 運行時）
:::
:::

# 安裝 {#安裝 .Name style="margin-top: 0.8em;"}

::: {#install-homebrew .Task}
## 使用 Homebrew Tap（推薦） {#使用-homebrew-tap推薦 .Name aria-controls="aria-install-homebrew"}

::: {#aria-install-homebrew .TaskBody role="region" aria-hidden="false"}
`brew install --cask suhang12332/swiftcraftlauncher/swift-craft-launcher`{.CodeLine} `brew tap suhang12332/swiftcraftlauncher`{.CodeLine} `brew install --cask swift-craft-launcher`{.CodeLine}\

**提示：**我們為 SwiftCraft Launcher 創建了專門的 [Homebrew Tap](https://github.com/suhang12332/homebrew-swiftcraftlauncher){.URL}。
:::
:::

::: {#install-release .Task}
## 預編譯版本 {#預編譯版本 .Name aria-controls="aria-install-release"}

::: {#aria-install-release .TaskBody role="region" aria-hidden="false"}
從 [GitHub Releases](https://github.com/suhang12332/Swift-Craft-Launcher/releases/latest){.URL} 下載最新版本。

::: Alert
*【註】*所有當前可用版本均為測試版本；穩定版本即將推出。
:::
:::
:::

::: {#install-source .Task}
## 從源碼構建 {#從源碼構建 .Name aria-controls="aria-install-source"}

::: {#aria-install-source .TaskBody role="region" aria-hidden="false"}
1.  **克隆倉庫**

    `git clone https://github.com/suhang12332/Swift-Craft-Launcher.git`{.CodeLine} `cd Swift-Craft-Launcher`{.CodeLine}

2.  **在 Xcode 中打開**

    `open SwiftCraftLauncher.xcodeproj`{.CodeLine}

3.  **構建並運行** 使用 Xcode (⌘R)

**構建要求：**

-   Xcode 13.0+

-   Swift 5.5+
:::
:::

# 技術架構 {#技術架構 .Name style="margin-top: 0.8em;"}

::: table-wrapper
  組件             技術
  ---------------- -------------
  UI 框架          SwiftUI
  程式語言         Swift
  響應式程式設計   Combine
  目標平台         macOS 14.0+
:::

# 許可和致謝 {#許可和致謝 .Name style="margin-top: 0.8em;"}

::: {#info .Task}
## 開源許可 {#開源許可 .Name aria-controls="aria-info"}

::: {#aria-info .TaskBody role="region" aria-hidden="false"}
本專案採用 GNU Affero 通用公共許可證 v3.0 許可。詳情請參閱 LICENSE 檔案。

**社群與支援**

-   **官方 QQ 群**：[1057517524](https://qm.qq.com/cgi-bin/qm/qr?k=1057517524){.URL}

-   **問題報告**：[GitHub Issues](https://github.com/suhang12332/Swift-Craft-Launcher/issues){.URL}

-   **功能建議**：[GitHub Discussions](https://github.com/suhang12332/Swift-Craft-Launcher/discussions){.URL}

**致謝**

特別感謝以下專案對本啟動器的貢獻：

-   [Archify - macOS 應用程式通用二進位優化工具](https://github.com/Oct4Pie/archify){.URL}
:::
:::

::: LinkUniversal
[← 返回目錄](index.html#index){.xRef .AppleTopic}
:::
