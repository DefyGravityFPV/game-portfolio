<details>
<summary>🌐 語言 · <strong>繁體中文</strong></summary>

<p>
  <a href="../../README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.it.md">Italiano</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.ru.md">Русский</a> · <a href="README.uk.md">Українська</a> · <a href="README.zh-CN.md">简体中文</a> · <strong>繁體中文</strong> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a>
</p>

</details>

# 設定 EdgeTX 遙控器來玩遊戲

在 EdgeTX 中，**模型**是一組儲存好的遙控器設定。為遊戲另外建立一個模型，回去飛行時就能繼續使用原來的飛行器設定。關閉內外兩個射頻模組後，遙控器仍然能控制遊戲，也不會向飛行器傳送指令。

**為什麼開關也要設定？** 透過 USB 連線時，Windows 辨識的是有編號的按鈕。遊戲的遙控器預設會用特定的按鈕編號執行開始或返回等操作。撥動開關時，模型會告訴遙控器該送出哪個編號。如果編號不符，開關可能觸發別的動作，也可能沒有反應。 [瞭解 EdgeTX 如何透過 USB 傳送控制訊號](https://manual.edgetx.org/color-radios/model-settings/model-setup/usb-joystick)

![FPV 遙控器、飛行眼鏡和小型四軸機放在工作桌上，遠處是霓虹閃爍的 LiPo City](../../media/edgetx-arcade-workbench.jpg)

[設定遙控器](#set-up-your-radio) · [在 Windows 上透過 USB 遊玩](#play-over-usb-on-windows)

<a name="set-up-your-radio"></a>
## 設定遙控器

已經有用於模擬器的模型？如果內外兩個射頻模組都已關閉，而且開關在你的遊戲中已能正常使用，就可以沿用這個模型。

**使用 EdgeTX 2.12 和 Mode 2 的 TX-15。** 如果油門在左側搖桿，請下載 [EdgeTX Games 範本 ZIP](https://raw.githubusercontent.com/DefyGravityFPV/game-portfolio/main/edgetx/EdgeTX-Games-Template.zip)。解壓縮 ZIP，將 `TEMPLATES` 和 `IMAGES` 複製到遙控器 SD 卡的根目錄，與現有的同名資料夾合併。模型檔案位於 `TEMPLATES/EdgeTX Games/EdgeTX Games.yml`，模型圖片位於 `IMAGES/GamePad.png`。

在遙控器上開啟 **管理模型（Manage Models）→ 新增（New）→ 新增模型（New Model）**。開啟 **EdgeTX Games** 資料夾，再選取裡面的 **EdgeTX Games**。遙控器會建立並選取新模型，搖桿和開關也會設定完成。複製或替換範本檔案時，先前建立的模型會保留原來的設定。若要套用這個範本的開關設定，請用它建立新模型。 [EdgeTX 模型範本](https://manual.edgetx.org/color-radios/select-model#creating-a-new-model)

**其他遙控器。** 開啟 **管理模型（Manage Models）→ 新增（New）→ 新增模型（New Model）→ 空白模型（Blank Model）**，將模型命名為 **EdgeTX Games**。若要透過 USB 使用這個模型，請展開下方的 **手動設定 USB 控制**。

**開始遊戲前**，先選取遊戲模型。在 **模型設定（Model Setup）** 中確認 **內部射頻（Internal RF）** 和 **外部射頻（External RF）** 都顯示 **關閉（Off）**。要直接在遙控器上遊玩，請從 **工具（Tools）** 或 **應用程式（Apps）** 開啟遊戲。

<a name="play-over-usb-on-windows"></a>
## 在 Windows 上透過 USB 遊玩

![霓虹燈下的工作桌上，一台 FPV 遙控器透過 USB 連接筆記型電腦](../../media/edgetx-usb-desk.jpg)

1. 先拔掉 USB 線，選取遊戲模型，確認 **模型設定（Model Setup）→ USB Joystick** 已設為 **Classic**。再把 USB 資料線插入遙控器的 **資料連接埠**。如果出現提示，請選擇 **USB Joystick**。
2. 按 **Windows + R**，輸入 `joy.cpl`，再按 **Enter**。選取遙控器，開啟 **內容（Properties）→ 測試（Test）**。移動兩支搖桿，再撥動開關。使用 TX-15 範本時，開關對應編號 **1–12** 的按鈕指示燈。
3. 依照遊戲的 USB 控制器說明完成設定。若遊戲提供遙控器預設，請使用該預設。

**搖桿有反應，開關沒反應？** 在遙控器上開啟 **通道監看（Channel Monitor）**，然後撥動開關。使用 TX-15 範本時，請觀察 **CH9–CH20**。如果這些通道的數值沒有變化，請用範本建立新模型並選取它。如果通道數值有變化，但 Windows 的按鈕指示燈沒亮，請確認已選擇 **Classic**，再拔掉並重新接上 USB 線。 [EdgeTX 通道監看](https://manual.edgetx.org/color-radios/channel-monitor)

<details>
<summary>手動設定 USB 控制</summary>

如果你在 Mode 2 遙控器上新增了空白模型，請在 **混控（Mixes）** 中為下列每個通道加入一筆權重為 100% 的混控。

| 通道 | 輸入來源 | 對應操作 |
| --- | --- | --- |
| CH1 | `Ail` | 右搖桿向左、向右 |
| CH2 | `Ele` | 右搖桿向上、向下 |
| CH3 | `Thr` | 左搖桿向上、向下 |
| CH4 | `Rud` | 左搖桿向左、向右 |

若要在 USB 模式下使用開關，請讓它送出遊戲能辨識的按鈕訊號。在 Classic 模式下，CH9 對應按鈕 1，CH10 對應按鈕 2，依此類推。先在 Windows 測試畫面確認編號，再到遊戲的控制設定中指定該按鈕（若遊戲支援自訂）。也可以用鍵盤執行動作，用搖桿控制方向。 [EdgeTX USB 通道對應](https://manual.edgetx.org/color-radios/model-settings/model-setup/usb-joystick)

</details>

[瀏覽遊戲](../../../docs/readme/README.zh-TW.md) · [範本檔案](../../TEMPLATES/EdgeTX%20Games/EdgeTX%20Games.yml) · [範本授權](../../TEMPLATES/EdgeTX%20Games/LICENSE.txt) · [範本參考](../template-reference.md)
