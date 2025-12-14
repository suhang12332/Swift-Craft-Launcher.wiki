[]{#settings}

<figure class="topicIcon">
<img src="https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher/main/SwiftCraftLauncher/Assets.xcassets/AppIcon.appiconset/mac32pt2x.png" width="30" height="30" />
</figure>

# 啟動器設置

Swift Craft Launcher 提供了多種配置選項，讓您自定義使用體驗。

# 常規設置 {#常規設置 .Name style="margin-top: 0.8em;"}

![常規設置](https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher-HelpBook/main/settings/4-1_1.png)

::: {#settings-language .Task}
## 語言 {#語言 .Name aria-controls="aria-settings-language"}

::: {#aria-settings-language .TaskBody role="region" aria-hidden="false"}
您可以設置啟動器介面語言。更改將在重新啟動啟動器後生效。
:::
:::

::: {#settings-appearance .Task}
## 外觀 {#外觀 .Name aria-controls="aria-settings-appearance"}

::: {#aria-settings-appearance .TaskBody role="region" aria-hidden="false"}
您可以將啟動器外觀設置為淺色、深色或跟隨系統。效果如下所示。

![淺色外觀](https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher-HelpBook/main/settings/4-1-2_1.png)

![深色外觀](https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher-HelpBook/main/settings/4-1-2_2.png)
:::
:::

::: {#settings-workdir .Task}
## 工作目錄 {#工作目錄 .Name aria-controls="aria-settings-workdir"}

::: {#aria-settings-workdir .TaskBody role="region" aria-hidden="false"}
您可以設置啟動器的工作目錄。啟動器管理的所有遊戲檔案都將放在此資料夾中，如下所示。

![工作目錄設置](https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher-HelpBook/main/settings/4-1-3_1.png)

![工作目錄效果](https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher-HelpBook/main/settings/4-1-3_2.png)

::: Alert
*【重要】*更改工作目錄後，原始路徑中的遊戲將不再出現在「遊戲列表」中。建議轉移或重新下載它們。最好在首次打開啟動器時更改工作目錄。
:::
:::
:::

::: {#settings-download .Task}
## 下載設置 {#下載設置 .Name aria-controls="aria-settings-download"}

::: {#aria-settings-download .TaskBody role="region" aria-hidden="false"}
並行下載數量在很大程度上決定了您的下載速度，但更高的並發性也會帶來更大的性能開銷。

如果您不熟悉 Minecraft 版本 URL、Modrinth API URL 和 Git 代理 URL 的含義，請不要修改它們。更改它們可能導致遊戲資源下載失敗。

如果您意外更改了它們，請將它們恢復為預設值：

-   **Minecraft 版本 URL**：`https://launchermeta.mojang.com/mc/game/version_manifest.json`{.CodeLine}

-   **Modrinth API URL**：`https://api.modrinth.com/v2`{.CodeLine}

-   **Git 代理 URL**：`https://ghfast.top`{.CodeLine}
:::
:::

# 標籤頁 {#標籤頁 .Name style="margin-top: 0.8em;"}

::: Alert
*【註】*資料包功能正在開發中。請關注更新。
:::

# 遊戲設置 {#遊戲設置 .Name style="margin-top: 0.8em;"}

![遊戲設置](https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher-HelpBook/main/settings/4-3_1.png)

::: {#settings-dependency .Task}
## 自動依賴處理 {#自動依賴處理 .Name aria-controls="aria-settings-dependency"}

::: {#aria-settings-dependency .TaskBody role="region" aria-hidden="false"}
啟用此選項後，下載資源所需的任何依賴項將自動下載，不會彈出通知。以下頁面將不會出現。

![依賴項彈窗](https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher-HelpBook/main/settings/4-3-1_1.png)
:::
:::

::: {#settings-java .Task}
## Java 路徑 {#java-路徑 .Name aria-controls="aria-settings-java"}

::: {#aria-settings-java .TaskBody role="region" aria-hidden="false"}
您可以更改此選項以選擇不同的 Java 版本來啟動遊戲。

以下是 MC 版本及其最低要求的 Java 版本：

-   **1.12** - Java 8

-   **1.17** - Java 16

-   **1.18** - Java 17

-   **1.20.5** - Java 21 (64-bit)
:::
:::

::: {#settings-memory .Task}
## 全域記憶體分配 {#全域記憶體分配 .Name aria-controls="aria-settings-memory"}

::: {#aria-settings-memory .TaskBody role="region" aria-hidden="false"}
您可以控制分配給遊戲的記憶體量。最小值為 512MB。通常，較大的模組包需要更多記憶體。
:::
:::

::: LinkUniversal
[← 返回目錄](index.html#index){.xRef .AppleTopic}
:::
