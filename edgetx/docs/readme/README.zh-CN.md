<details>
<summary>🌐 语言 · <strong>简体中文</strong></summary>

<p>
  <a href="../../README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.it.md">Italiano</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.ru.md">Русский</a> · <a href="README.uk.md">Українська</a> · <strong>简体中文</strong> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a>
</p>

</details>

# 设置 EdgeTX 遥控器来玩游戏

在 EdgeTX 中，**模型**是一套保存好的遥控器设置。为游戏单独建一个模型，回去飞行时就能照常使用原来的飞行器设置。关掉内外两个射频模块后，遥控器仍能控制游戏，同时不会向飞行器发送指令。

**为什么要设置开关映射？** 通过 USB 连接时，Windows 识别的是带编号的按钮。游戏的遥控器预设会用特定的按钮编号来开始一局或返回。拨动开关时，模型会告诉遥控器该发送哪个编号。如果编号对不上，开关可能触发别的操作，也可能没有反应。 [了解 EdgeTX 如何通过 USB 传送控制信号](https://manual.edgetx.org/color-radios/model-settings/model-setup/usb-joystick)

![一台 FPV 遥控器、一副飞行眼镜和一架小型四轴飞行器放在工作台上，远处是霓虹闪烁的 LiPo City](../../media/edgetx-arcade-workbench.jpg)

[设置遥控器](#set-up-your-radio) · [在 Windows 上通过 USB 游玩](#play-over-usb-on-windows)

<a name="set-up-your-radio"></a>
## 设置遥控器

已经有用于模拟器的模型？如果内外两个射频模块都已关闭，而且开关在你的游戏中已经能正常使用，就可以沿用这个模型。

**使用 EdgeTX 2.12 和 Mode 2 的 TX-15。** 如果油门在左摇杆，请下载 [EdgeTX Games 模板 ZIP](https://raw.githubusercontent.com/DefyGravityFPV/game-portfolio/main/edgetx/EdgeTX-Games-Template.zip)。解压 ZIP，把 `TEMPLATES` 和 `IMAGES` 复制到遥控器 SD 卡的根目录，与已有的同名文件夹合并。模型文件位于 `TEMPLATES/EdgeTX Games/EdgeTX Games.yml`，模型图片位于 `IMAGES/GamePad.png`。

在遥控器上打开 **管理模型（Manage Models）→ 新建（New）→ 新建模型（New Model）**。打开 **EdgeTX Games** 文件夹，选中其中的 **EdgeTX Games**。遥控器会新建并选中模型，摇杆和开关都已设好。复制或替换模板文件时，之前创建的模型会保留原有设置。要应用这个模板的开关设置，请用它新建一个模型。 [EdgeTX 模型模板](https://manual.edgetx.org/color-radios/select-model#creating-a-new-model)

**其他遥控器。** 打开 **管理模型（Manage Models）→ 新建（New）→ 新建模型（New Model）→ 空白模型（Blank Model）**，将模型命名为 **EdgeTX Games**。如果要通过 USB 使用这个模型，请展开下方的 **手动设置 USB 控制**。

**开始游戏前**，先选中游戏模型。在 **模型设置（Model Setup）** 中，确认 **内部射频（Internal RF）** 和 **外部射频（External RF）** 都显示 **关闭（Off）**。要在遥控器上游玩，请从 **工具（Tools）** 或 **应用（Apps）** 中打开游戏。

<a name="play-over-usb-on-windows"></a>
## 在 Windows 上通过 USB 游玩

![霓虹灯下的工作台上，一台 FPV 遥控器通过 USB 连接到笔记本电脑](../../media/edgetx-usb-desk.jpg)

1. 先拔掉 USB 线，选中游戏模型，确认 **模型设置（Model Setup）→ USB Joystick** 已设为 **Classic**。再把 USB 数据线插入遥控器的 **数据接口**。如果出现提示，选择 **USB Joystick**。
2. 按 **Windows + R**，输入 `joy.cpl`，再按 **Enter**。选中遥控器，打开 **属性（Properties）→ 测试（Test）**。移动两个摇杆，再拨动开关。使用 TX-15 模板时，开关对应编号 **1–12** 的按钮指示灯。
3. 按游戏的 USB 控制器说明完成设置。如果游戏提供遥控器预设，请使用它。

**摇杆有反应，开关没反应？** 在遥控器上打开 **通道监视器（Channel Monitor）**，然后拨动开关。使用 TX-15 模板时，请查看 **CH9–CH20**。如果这些通道的数值没有变化，请用模板新建一个模型并选中它。如果通道数值有变化，但 Windows 的按钮指示灯不亮，请确认已选择 **Classic**，再拔掉并重新插上 USB 线。 [EdgeTX 通道监视器](https://manual.edgetx.org/color-radios/channel-monitor)

<details>
<summary>手动设置 USB 控制</summary>

如果你在 Mode 2 遥控器上新建了空白模型，请在 **混控（Mixes）** 中为下列每个通道添加一条权重为 100% 的混控。

| 通道 | 输入源 | 对应操作 |
| --- | --- | --- |
| CH1 | `Ail` | 右摇杆左右移动 |
| CH2 | `Ele` | 右摇杆上下移动 |
| CH3 | `Thr` | 左摇杆上下移动 |
| CH4 | `Rud` | 左摇杆左右移动 |

如果要在 USB 模式下使用开关，请让它发送游戏能识别的按钮。在 Classic 模式下，CH9 对应按钮 1，CH10 对应按钮 2，依此类推。先在 Windows 测试界面确认编号，再在游戏的控制设置中绑定该按钮（如果游戏支持自定义）。你也可以用键盘执行操作，用摇杆控制方向。 [EdgeTX USB 通道映射](https://manual.edgetx.org/color-radios/model-settings/model-setup/usb-joystick)

</details>

[浏览游戏](../../../docs/readme/README.zh-CN.md) · [模板文件](../../TEMPLATES/EdgeTX%20Games/EdgeTX%20Games.yml) · [模板许可](../../TEMPLATES/EdgeTX%20Games/LICENSE.txt) · [模板参考](../template-reference.md)
