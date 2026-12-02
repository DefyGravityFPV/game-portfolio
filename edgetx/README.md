<details>
<summary>🌐 Languages · <strong>English</strong></summary>

<p>
  <strong>English</strong> · <a href="docs/readme/README.es.md">Español</a> · <a href="docs/readme/README.fr.md">Français</a> · <a href="docs/readme/README.de.md">Deutsch</a> · <a href="docs/readme/README.pt-BR.md">Português (Brasil)</a> · <a href="docs/readme/README.it.md">Italiano</a> · <a href="docs/readme/README.nl.md">Nederlands</a> · <a href="docs/readme/README.pl.md">Polski</a> · <a href="docs/readme/README.ru.md">Русский</a> · <a href="docs/readme/README.uk.md">Українська</a> · <a href="docs/readme/README.zh-CN.md">简体中文</a> · <a href="docs/readme/README.zh-TW.md">繁體中文</a> · <a href="docs/readme/README.ja.md">日本語</a> · <a href="docs/readme/README.ko.md">한국어</a>
</p>

</details>

# Set up your EdgeTX radio for games

An EdgeTX **model** is a saved set of radio settings. Make one just for games so you can go back to flying with your aircraft settings as you left them. With both RF modules off, the radio can still control a game without sending commands to an aircraft.

**Why the switch setup matters.** Over USB, Windows sees numbered buttons. A game's radio preset looks for specific numbers to start a run or go back. The model tells the radio which number to send when you flip a switch. If the numbers don't match, the switch can trigger the wrong action or do nothing. [How EdgeTX sends USB controls](https://manual.edgetx.org/color-radios/model-settings/model-setup/usb-joystick)

![An FPV transmitter, goggles, and a tiny quad on a workbench overlooking neon LiPo City](media/edgetx-arcade-workbench.jpg)

[Set up your radio](#set-up-your-radio) · [Play over USB on Windows](#play-over-usb-on-windows)

## Set up your radio

Already have a simulator model? You can use it if both RF modules are off and its switches already work with your games.

**TX-15 with EdgeTX 2.12 and Mode 2.** If your throttle is on the left stick, [download the EdgeTX Games template ZIP](https://raw.githubusercontent.com/DefyGravityFPV/game-portfolio/main/edgetx/EdgeTX-Games-Template.zip). Unzip it and copy both `TEMPLATES` and `IMAGES` to the root of your radio’s SD card. Merge them with the existing folders. The model file goes in `TEMPLATES/EdgeTX Games/EdgeTX Games.yml` and the model picture goes in `IMAGES/GamePad.png`.

On the radio, open **Manage Models → New → New Model**. Open the **EdgeTX Games** folder and select **EdgeTX Games** inside it. EdgeTX creates and selects a new model with the TX15 console logo on the home screen and the sticks and switches set up. Create a fresh model each time you install a template revision. [EdgeTX model templates](https://manual.edgetx.org/color-radios/select-model#creating-a-new-model)

**Other radios.** Open **Manage Models → New → New Model → Blank Model** and name it **EdgeTX Games**. If you're using it over USB, open **Set up USB controls by hand** below.

**Before you play**, select your game model. In **Model Setup**, make sure **Internal RF** and **External RF** both show **Off**. To play on the radio, open your game from **Tools** or **Apps**.

## Play over USB on Windows

![Illustration of an FPV transmitter and a laptop connected by USB at a neon workbench](media/edgetx-usb-desk.jpg)

1. With USB unplugged, select your game model and check that **Model Setup → USB Joystick** is set to **Classic**. Plug a USB data cable into the radio's **data port** and choose **USB Joystick** if asked.
2. Press **Windows + R**, type `joy.cpl`, and press **Enter**. Select your radio and open **Properties → Test**. Move both sticks and flip your switches. With the TX-15 template, the switches use button lights **1–12**.
3. Follow your game's USB controller setup. Use its radio preset if it offers one.

**Sticks work, but the switches don't?** On the radio, open **Channel Monitor** and flip the switches. With the TX-15 template, watch **CH9–CH20**. If those channels stay still, create and select a fresh model from the template. If the channels move but the Windows buttons stay dark, check that **Classic** is selected, then unplug and reconnect USB. [EdgeTX Channel Monitor](https://manual.edgetx.org/color-radios/channel-monitor)

<details>
<summary>Set up USB controls by hand</summary>

If you made a blank model on a Mode 2 radio, give each of these channels one 100% mix under **Mixes**.

| Channel | Source | What it controls |
| --- | --- | --- |
| CH1 | `Ail` | Right stick left and right |
| CH2 | `Ele` | Right stick up and down |
| CH3 | `Thr` | Left stick up and down |
| CH4 | `Rud` | Left stick left and right |

If you want to use a switch over USB, set it up to send a button the game reads. In Classic mode, CH9 sends button 1, CH10 sends button 2, and so on. Check the number in the Windows test and assign it in the game's controller settings if available. You can also use the keyboard for actions and steer with the sticks. [EdgeTX USB channel mapping](https://manual.edgetx.org/color-radios/model-settings/model-setup/usb-joystick)

</details>

[Browse the games](../README.md) · [Template file](TEMPLATES/EdgeTX%20Games/EdgeTX%20Games.yml) · [Template license](TEMPLATES/EdgeTX%20Games/LICENSE.txt) · [Template reference](docs/template-reference.md)
