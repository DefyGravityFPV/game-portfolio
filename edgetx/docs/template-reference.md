# EdgeTX Games template reference

[Українська](template-reference.uk.md)

**TX-15 Mode 2 template v4** is the shared EdgeTX Games model for a stock TX-15 running EdgeTX 2.12. It uses Classic USB Joystick, with Internal RF and External RF set to Off. Set the radio itself to Mode 2 before using the template. Follow the player setup guide to create a model and check your controls. [Player setup guide](../README.md)

## Download and distribution

- [Download the template ZIP](https://raw.githubusercontent.com/DefyGravityFPV/game-portfolio/main/edgetx/EdgeTX-Games-Template.zip) · [Download the YAML file](https://raw.githubusercontent.com/DefyGravityFPV/game-portfolio/main/edgetx/TEMPLATES/EdgeTX%20Games/EdgeTX%20Games.yml)
- [EdgeTX Games Template Free Distribution License 1.0](../TEMPLATES/EdgeTX%20Games/LICENSE.txt)

The standalone ZIP includes the YAML, both menu descriptions, and the license under `TEMPLATES/EdgeTX Games/`, the model picture at `IMAGES/GamePad.png`, and installation instructions. Game ZIPs that include an offline copy should ship the same YAML, license, and model picture at those paths. Use the SHA-256 values below to verify the copies.

| File | SHA-256 |
| --- | --- |
| `EdgeTX Games.yml` | `797D27CA7DC1238395BA74054D379DDDFBE4FD69F1853441E53DFB6849A01780` |
| `LICENSE.txt` | `C52F265299997547767D8B604767DE9FE79A4E6ACB58ECEA336B567C79FBF939` |
| `GamePad.png` | `82E7B944BB7ABA66440548A60277FAE40810078932DC7BED95CDD715CB3F6913` |

## Color home screen

The single main view uses a full-width **Model** widget with a 192 × 114 transparent PNG. The logo depicts the TX15 as a handheld console with a Grand Theft Drone scene on its display. The left throttle is down and the right stick is centered. The panel has a black background and a white model name. The top bar follows the radio’s theme and shows **Radio Info** for the transmitter battery and **Date Time** for the clock. Trim, slider, and flight mode overlays are hidden. All three widgets are built into EdgeTX. [EdgeTX screen settings](https://manual.edgetx.org/color-radios/screen-settings) · [Model picture requirements](https://manual.edgetx.org/color-radios/model-settings/model-setup)

## Descriptions on the radio

Keep [about.txt](../TEMPLATES/EdgeTX%20Games/about.txt) and [EdgeTX Games.txt](../TEMPLATES/EdgeTX%20Games/EdgeTX%20Games.txt) in the same folder as the YAML to show descriptions in **New Model**. EdgeTX reads `about.txt` when the folder is highlighted and `EdgeTX Games.txt` when the template is highlighted. [EdgeTX stock templates](https://github.com/EdgeTX/edgetx-sdcard/tree/master/sdcard/color/TEMPLATES/1.Wizard)

## Channel layout

CH1 through CH4 carry aileron, elevator, throttle, and rudder, in that order. **CH6 carries S1 and CH7 carries S2** as continuous analog axes (WinMM R and U). CH5 and CH8 are unused. In Classic USB mode, CH9–CH20 send the Windows buttons below. The middle position of SA through SD leaves both buttons for that switch off. [EdgeTX USB joystick mapping](https://manual.edgetx.org/color-radios/model-settings/model-setup/usb-joystick)

| Switch | Up or released | Down or pulled |
| --- | --- | --- |
| SA | CH9 · button 1 | CH10 · button 2 |
| SB | CH11 · button 3 | CH12 · button 4 |
| SC | CH13 · button 5 | CH14 · button 6 |
| SD | CH15 · button 7 | CH16 · button 8 |
| SE | CH17 · button 9 | CH18 · button 10 |
| SF (momentary) | CH19 · button 11 | CH20 · button 12 |

### Front pushbuttons

SW1–SW6 are independent momentary buttons. Each button lights cyan and sends its own input while held, then goes dark and releases the input when let go. The template uses EdgeTX’s **Toggle** type and the **–** group setting, which lets you hold several buttons together. [EdgeTX customizable switches](https://manual.edgetx.org/color-radios/model-settings/model-setup/customizable-switches)

| Front button | Channel | Windows button |
| --- | --- | --- |
| SW1 | CH21 | 13 |
| SW2 | CH22 | 14 |
| SW3 | CH23 | 15 |
| SW4 | CH24 | 16 |
| SW5 | CH25 | 17 |
| SW6 | CH26 | 18 |

CH27–CH32 are available for Windows buttons 19–24.

Create and select a fresh model from **Manage Models → New → New Model** to pick up a template revision. In **Channel Monitor**, turn S1 and S2 to check CH6 and CH7, flip SA–SF to check CH9–CH20, and press and release SW1–SW6 to check CH21–CH26. In Windows, open `joy.cpl` to check the axes and numbered buttons. [EdgeTX model templates](https://manual.edgetx.org/color-radios/select-model#creating-a-new-model) · [EdgeTX Channel Monitor](https://manual.edgetx.org/color-radios/channel-monitor)
