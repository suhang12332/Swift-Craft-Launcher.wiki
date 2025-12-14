[]{#addresources}

<figure class="topicIcon">
<img src="https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher/main/SwiftCraftLauncher/Assets.xcassets/AppIcon.appiconset/mac32pt2x.png" width="30" height="30" />
</figure>

# 添加资源

Swift Craft Launcher 支持从 CurseForge 和 Modrinth 自动下载模组、资源包（或纹理包）、着色器和数据包，并将它们添加到游戏中。

# 添加模组 {#添加模组 .Name style="margin-top: 0.8em;"}

::: Alert
*【重要】*Vanilla Minecraft 不支持模组。如果您想安装模组，请确保您已正确安装了模组加载器。
:::

::: {#mod-step1 .Task}
## 步骤 1：进入资源库 {#步骤-1进入资源库 .Name aria-controls="aria-mod-step1"}

::: {#aria-mod-step1 .TaskBody role="region" aria-hidden="false"}
在左侧的\"游戏列表\"中，选择您要为其安装模组的游戏，然后点击顶部按钮进入\"资源库\"。

![资源库](https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher-HelpBook/main/addresources/3-1_1.png)
:::
:::

::: {#mod-step2 .Task}
## 步骤 2：搜索并安装模组 {#步骤-2搜索并安装模组 .Name aria-controls="aria-mod-step2"}

::: {#aria-mod-step2 .TaskBody role="region" aria-hidden="false"}
选择顶部的\"模组\"选项，使用右侧的搜索栏查找您要添加的模组。找到模组后，点击\"安装\"。

![模组搜索](https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher-HelpBook/main/addresources/3-1_2.png)
:::
:::

::: {#mod-step3 .Task}
## 步骤 3：处理依赖项 {#步骤-3处理依赖项 .Name aria-controls="aria-mod-step3"}

::: {#aria-mod-step3 .TaskBody role="region" aria-hidden="false"}
某些模组可能会显示如图所示的界面。这是因为模组需要其他模组作为依赖项才能运行。不用担心，点击\"下载所有依赖项并继续\"后，启动器会自动为您安装它们。模组安装完成后，点击顶部按钮返回\"已安装\"。

![依赖项安装](https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher-HelpBook/main/addresources/3-1_3.png)

如果您不想使用自动依赖项安装功能，可以在启动器设置中将其关闭。
:::
:::

::: {#mod-step4 .Task}
## 步骤 4：确认安装 {#步骤-4确认安装 .Name aria-controls="aria-mod-step4"}

::: {#aria-mod-step4 .TaskBody role="region" aria-hidden="false"}
当您刚刚下载的模组出现在\"已安装\"页面上时，表示模组已安装。

![已安装的模组](https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher-HelpBook/main/addresources/3-1_4.png)
:::
:::

::: {#mod-step5 .Task}
## 步骤 5：验证模组加载 {#步骤-5验证模组加载 .Name aria-controls="aria-mod-step5"}

::: {#aria-mod-step5 .TaskBody role="region" aria-hidden="false"}
此时，启动游戏将显示模组已成功加载。

![模组加载成功](https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher-HelpBook/main/addresources/3-1_5.png)
:::
:::

# 添加资源包 {#添加资源包 .Name style="margin-top: 0.8em;"}

::: {#resourcepack-step1 .Task}
## 步骤 1：进入资源库 {#步骤-1进入资源库-1 .Name aria-controls="aria-resourcepack-step1"}

::: {#aria-resourcepack-step1 .TaskBody role="region" aria-hidden="false"}
在左侧的\"游戏列表\"中，选择您要为其安装资源包的游戏，然后点击顶部按钮进入\"资源库\"。

![资源库](https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher-HelpBook/main/addresources/3-1_1.png)
:::
:::

::: {#resourcepack-step2 .Task}
## 步骤 2：搜索并安装资源包 {#步骤-2搜索并安装资源包 .Name aria-controls="aria-resourcepack-step2"}

::: {#aria-resourcepack-step2 .TaskBody role="region" aria-hidden="false"}
选择顶部的\"资源包\"选项，使用右侧的搜索栏查找您要添加的资源包。找到合适的资源包后，点击\"安装\"。完成后，点击顶部按钮返回\"已安装\"。

![资源包搜索](https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher-HelpBook/main/addresources/3-2_2.png)
:::
:::

::: {#resourcepack-step3 .Task}
## 步骤 3：确认安装 {#步骤-3确认安装 .Name aria-controls="aria-resourcepack-step3"}

::: {#aria-resourcepack-step3 .TaskBody role="region" aria-hidden="false"}
当\"已安装\"页面显示您刚刚下载的资源包时，表示资源包已安装。

![已安装的资源包](https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher-HelpBook/main/addresources/3-2_3.png)
:::
:::

::: {#resourcepack-step4 .Task}
## 步骤 4：在游戏中加载 {#步骤-4在游戏中加载 .Name aria-controls="aria-resourcepack-step4"}

::: {#aria-resourcepack-step4 .TaskBody role="region" aria-hidden="false"}
启动游戏，您将看到资源包已被成功识别。点击小三角形以加载资源包。

![资源包已识别](https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher-HelpBook/main/addresources/3-2_4.png)
:::
:::

# 添加着色器 {#添加着色器 .Name style="margin-top: 0.8em;"}

**前提条件：**如果您想安装着色器，请确保您已正确安装了以下之一：Optifine、Iris Shader 或 Oculus。

::: {#shader-step1 .Task}
## 步骤 1：进入资源库 {#步骤-1进入资源库-2 .Name aria-controls="aria-shader-step1"}

::: {#aria-shader-step1 .TaskBody role="region" aria-hidden="false"}
在左侧的\"游戏列表\"中，选择您要为其安装着色器的游戏，然后点击顶部按钮进入\"资源库\"。

![资源库](https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher-HelpBook/main/addresources/3-1_1.png)
:::
:::

::: {#shader-step2 .Task}
## 步骤 2：搜索并安装着色器 {#步骤-2搜索并安装着色器 .Name aria-controls="aria-shader-step2"}

::: {#aria-shader-step2 .TaskBody role="region" aria-hidden="false"}
选择顶部的\"着色器\"选项，使用右侧的搜索栏查找您要添加的着色器。找到着色器后，点击\"安装\"。完成后，点击顶部按钮返回\"已安装\"。

![着色器搜索](https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher-HelpBook/main/addresources/3-3_2.png)
:::
:::

::: {#shader-step3 .Task}
## 步骤 3：确认安装 {#步骤-3确认安装-1 .Name aria-controls="aria-shader-step3"}

::: {#aria-shader-step3 .TaskBody role="region" aria-hidden="false"}
当\"已安装\"页面显示您刚刚下载的着色器时，表示着色器已安装。

![已安装的着色器](https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher-HelpBook/main/addresources/3-3_3.png)
:::
:::

::: {#shader-step4 .Task}
## 步骤 4：在游戏中加载 {#步骤-4在游戏中加载-1 .Name aria-controls="aria-shader-step4"}

::: {#aria-shader-step4 .TaskBody role="region" aria-hidden="false"}
启动游戏，您将看到着色器已被成功识别。点击您下载的着色器以加载着色器包。

![着色器已识别](https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher-HelpBook/main/addresources/3-3_4.png)
:::
:::

# 添加数据包 {#添加数据包 .Name style="margin-top: 0.8em;"}

数据包为玩家提供了更多自定义 Minecraft 游戏内容的方式，包括但不限于进度、配方、战利品表、附魔、伤害类型、生物变体和世界生成等。

::: Alert
*【注】*添加数据包功能仍在开发中。请关注更新。
:::

# 手动添加资源 {#手动添加资源 .Name style="margin-top: 0.8em;"}

如果您在资源库中找不到所需的资源，可以手动将资源添加到游戏中。

请先准备您的资源文件：模组 (.jar)、资源包 (.zip)、数据包 (.zip)、着色器包 (.zip)、配置文件 (.toml, .json, .yaml 等) 和存档文件（文件夹）。

::: {#manual-step1 .Task}
## 步骤 1：打开游戏目录 {#步骤-1打开游戏目录 .Name aria-controls="aria-manual-step1"}

::: {#aria-manual-step1 .TaskBody role="region" aria-hidden="false"}
在左侧的\"游戏列表\"中，选择您要添加资源的游戏，然后点击顶部的\"路径\"按钮。

![路径按钮](https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher-HelpBook/main/addresources/3-5_1.png)
:::
:::

::: {#manual-step2 .Task}
## 步骤 2：查看游戏目录 {#步骤-2查看游戏目录 .Name aria-controls="aria-manual-step2"}

::: {#aria-manual-step2 .TaskBody role="region" aria-hidden="false"}
启动器将打开\"访达\"并自动跳转到游戏的目录，如下所示。

![游戏目录](https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher-HelpBook/main/addresources/3-5_2.png)
:::
:::

::: {#manual-step3 .Task}
## 步骤 3：放置资源文件 {#步骤-3放置资源文件 .Name aria-controls="aria-manual-step3"}

::: {#aria-manual-step3 .TaskBody role="region" aria-hidden="false"}
将资源文件放入相应的文件夹：

-   **config**：配置文件

-   **mods**：模组文件

-   **resourcespack**：资源包文件

-   **saves**：存档文件

-   **shaderpacks**：着色器包文件
:::
:::

如果您添加配置文件或模组，需要重启游戏才能生效；其他资源无需重启。

# 添加模组包 {#添加模组包 .Name style="margin-top: 0.8em;"}

::: {#modpack-step1 .Task}
## 步骤 1：搜索模组包 {#步骤-1搜索模组包 .Name aria-controls="aria-modpack-step1"}

::: {#aria-modpack-step1 .TaskBody role="region" aria-hidden="false"}
在左侧的\"资源列表\"中，选择\"模组包\"。在顶部搜索栏中，搜索您要添加的模组包，然后点击\"安装\"。

![模组包搜索](https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher-HelpBook/main/addresources/3-6_1.png)
:::
:::

::: {#modpack-step2 .Task}
## 步骤 2：配置模组包 {#步骤-2配置模组包 .Name aria-controls="aria-modpack-step2"}

::: {#aria-modpack-step2 .TaskBody role="region" aria-hidden="false"}
选择\"游戏版本\"和\"模组包版本\"，命名版本，然后点击\"下载\"。

![模组包配置](https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher-HelpBook/main/addresources/3-6_2.png)
:::
:::

::: {#modpack-step3 .Task}
## 步骤 3：等待安装完成 {#步骤-3等待安装完成 .Name aria-controls="aria-modpack-step3"}

::: {#aria-modpack-step3 .TaskBody role="region" aria-hidden="false"}
启动器将自动为您安装 Java 和模组包。

![模组包安装](https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher-HelpBook/main/addresources/3-6_3.png)
:::
:::

::: {#modpack-step4 .Task}
## 步骤 4：完成安装 {#步骤-4完成安装 .Name aria-controls="aria-modpack-step4"}

::: {#aria-modpack-step4 .TaskBody role="region" aria-hidden="false"}
已安装的模组包将出现在左侧的\"游戏列表\"中。

![模组包完成](https://raw.githubusercontent.com/suhang12332/Swift-Craft-Launcher-HelpBook/main/addresources/3-6_4.png)
:::
:::

::: LinkUniversal
[← 返回目录](index.html#index){.xRef .AppleTopic}
:::
