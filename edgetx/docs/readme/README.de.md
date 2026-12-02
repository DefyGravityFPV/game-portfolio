<details>
<summary>🌐 Sprachen · <strong>Deutsch</strong></summary>

<p>
  <a href="../../README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <strong>Deutsch</strong> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.it.md">Italiano</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.ru.md">Русский</a> · <a href="README.uk.md">Українська</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a>
</p>

</details>

# Deine EdgeTX-Fernsteuerung zum Spielen einrichten

Ein EdgeTX-**Modell** speichert die Einstellungen deiner Fernsteuerung. Lege ein eigenes Modell für Spiele an. So bleiben die Einstellungen deiner Flugmodelle erhalten, wenn du wieder fliegen gehst. Sind beide Funkmodule ausgeschaltet, kannst du mit der Fernsteuerung spielen, ohne Steuerbefehle an ein Flugmodell zu senden.

**Warum die Schalterbelegung wichtig ist.** Über USB erkennt Windows nummerierte Tasten. Das Senderprofil des Spiels erwartet bestimmte Nummern, um eine Runde zu starten oder zurückzugehen. Dein Modell legt fest, welche Nummer die Fernsteuerung beim Umlegen eines Schalters sendet. Stimmt die Nummer nicht, kann der Schalter eine andere Aktion auslösen oder ohne Wirkung bleiben. [So überträgt EdgeTX die USB-Steuerbefehle](https://manual.edgetx.org/color-radios/model-settings/model-setup/usb-joystick)

![Eine FPV-Fernsteuerung, eine Videobrille und eine kleine Drohne auf einer Werkbank mit Blick auf das neonbeleuchtete LiPo City](../../media/edgetx-arcade-workbench.jpg)

[Fernsteuerung einrichten](#set-up-your-radio) · [Unter Windows per USB spielen](#play-over-usb-on-windows)

<a name="set-up-your-radio"></a>
## Fernsteuerung einrichten

Hast du schon ein Modell für einen Simulator? Du kannst es zum Spielen verwenden, wenn beide Funkmodule ausgeschaltet sind und die Schalter in deinen Spielen bereits funktionieren.

**TX-15 mit EdgeTX 2.12 und Mode 2.** Wenn du das Gas mit dem linken Knüppel steuerst, lade die [Vorlage EdgeTX Games als ZIP-Datei](https://raw.githubusercontent.com/DefyGravityFPV/game-portfolio/main/edgetx/EdgeTX-Games-Template.zip). Entpacke die ZIP-Datei und kopiere `TEMPLATES` und `IMAGES` in das Stammverzeichnis der SD-Karte deiner Fernsteuerung. Führe sie mit den vorhandenen Ordnern zusammen. Die Modelldatei liegt unter `TEMPLATES/EdgeTX Games/EdgeTX Games.yml`, das Modellbild unter `IMAGES/GamePad.png`.

Öffne an der Fernsteuerung **Manage Models → New → New Model**. Öffne den Ordner **EdgeTX Games** und wähle darin **EdgeTX Games**. Die Fernsteuerung erstellt und aktiviert ein neues Modell mit eingerichteten Knüppeln und Schaltern. Wenn du die Vorlagendatei kopierst oder ersetzt, behalten vorhandene Modelle ihre Einstellungen. Lege ein neues Modell an, um die Schalterbelegung der Vorlage zu übernehmen. [EdgeTX-Modellvorlagen](https://manual.edgetx.org/color-radios/select-model#creating-a-new-model)

**Andere Fernsteuerungen.** Öffne **Manage Models → New → New Model → Blank Model** und nenne das Modell **EdgeTX Games**. Wenn du es über USB verwenden möchtest, öffne weiter unten **USB-Steuerung von Hand einrichten**.

**Vor dem Spielen** wählst du dein Spielmodell aus. Achte unter **Model Setup** darauf, dass **Internal RF** und **External RF** beide auf **Off** stehen. Um direkt auf der Fernsteuerung zu spielen, starte das Spiel über **Tools** oder **Apps**.

<a name="play-over-usb-on-windows"></a>
## Unter Windows per USB spielen

![Illustration einer per USB mit einem Laptop verbundenen FPV-Fernsteuerung auf einer neonbeleuchteten Werkbank](../../media/edgetx-usb-desk.jpg)

1. Wähle bei abgezogenem USB-Kabel das Spielmodell und prüfe, ob unter **Model Setup → USB Joystick** die Einstellung **Classic** ausgewählt ist. Stecke ein USB-Datenkabel in den **Datenanschluss** der Fernsteuerung und wähle **USB Joystick**, falls du danach gefragt wirst.
2. Drücke **Windows + R**, gib `joy.cpl` ein und drücke die **Eingabetaste**. Wähle deine Fernsteuerung und öffne **Eigenschaften → Testen**. Bewege beide Knüppel und lege die Schalter um. Mit der TX-15-Vorlage leuchten beim Umlegen die Tastenanzeigen **1–12** auf.
3. Folge der Anleitung des Spiels zum Einrichten eines USB-Controllers. Wenn das Spiel ein Profil für deine Fernsteuerung anbietet, verwende es.

**Die Knüppel reagieren, die Schalter bleiben ohne Wirkung?** Öffne an der Fernsteuerung **Channel Monitor** und lege die Schalter um. Beobachte mit der TX-15-Vorlage die Kanäle **CH9–CH20**. Wenn sich deren Werte nicht ändern, erstelle ein neues Modell aus der Vorlage und wähle es aus. Wenn sich die Kanalwerte ändern, aber die Windows-Tastenanzeigen dunkel bleiben, prüfe, ob **Classic** ausgewählt ist. Ziehe dann das USB-Kabel ab und stecke es wieder ein. [Kanalmonitor von EdgeTX](https://manual.edgetx.org/color-radios/channel-monitor)

<details>
<summary>USB-Steuerung von Hand einrichten</summary>

Wenn du auf einer Fernsteuerung in Mode 2 ein leeres Modell angelegt hast, richte unter **Mixes** für jeden dieser Kanäle einen Mischer mit einer Gewichtung von 100 % ein.

| Kanal | Quelle | Steuerung |
| --- | --- | --- |
| CH1 | `Ail` | Rechter Knüppel, links und rechts |
| CH2 | `Ele` | Rechter Knüppel, hoch und runter |
| CH3 | `Thr` | Linker Knüppel, hoch und runter |
| CH4 | `Rud` | Linker Knüppel, links und rechts |

Wenn du einen Schalter über USB nutzen möchtest, richte ihn so ein, dass er eine vom Spiel erkannte Taste sendet. Im Classic-Modus sendet CH9 Taste 1, CH10 Taste 2 und so weiter. Prüfe die Nummer im Windows-Test und weise die Taste in den Controller-Einstellungen des Spiels zu, sofern das Spiel diese Möglichkeit bietet. Du kannst auch die Tastatur für Aktionen nutzen und mit den Knüppeln steuern. [Zuordnung der USB-Kanäle in EdgeTX](https://manual.edgetx.org/color-radios/model-settings/model-setup/usb-joystick)

</details>

[Spiele ansehen](../../../docs/readme/README.de.md) · [Vorlagendatei](../../TEMPLATES/EdgeTX%20Games/EdgeTX%20Games.yml) · [Lizenz der Vorlage](../../TEMPLATES/EdgeTX%20Games/LICENSE.txt) · [Details zur Vorlage](../template-reference.md)
