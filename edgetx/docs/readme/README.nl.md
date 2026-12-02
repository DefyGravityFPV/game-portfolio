<details>
<summary>🌐 Talen · <strong>Nederlands</strong></summary>

<p>
  <a href="../../README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.it.md">Italiano</a> · <strong>Nederlands</strong> · <a href="README.pl.md">Polski</a> · <a href="README.ru.md">Русский</a> · <a href="README.uk.md">Українська</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a>
</p>

</details>

# Stel je EdgeTX-zender in voor games

Een EdgeTX-**model** is een set opgeslagen zenderinstellingen. Maak een apart model voor games. Als je weer gaat vliegen, staan de instellingen van je toestel nog zoals je ze hebt achtergelaten. Met beide RF-modules uit kun je de zender gebruiken als spelbesturing zonder commando’s naar een toestel te sturen.

**Waarom je de schakelaars instelt.** Via USB ziet Windows genummerde knoppen. Het zenderprofiel van een game verwacht specifieke nummers om bijvoorbeeld een spel te starten of terug te gaan. Het model bepaalt welk knopnummer de zender doorgeeft wanneer je een schakelaar omzet. Komen de nummers niet overeen, dan kan de schakelaar een andere actie uitvoeren of niets doen. [Zo geeft EdgeTX USB-besturing door](https://manual.edgetx.org/color-radios/model-settings/model-setup/usb-joystick)

![Een FPV-zender, een bril en een kleine quad op een werkbank met uitzicht op het neonverlichte LiPo City](../../media/edgetx-arcade-workbench.jpg)

[Stel je zender in](#set-up-your-radio) · [Speel op Windows via USB](#play-over-usb-on-windows)

<a name="set-up-your-radio"></a>

## Stel je zender in

Heb je al een model voor een simulator? Dat kun je ook voor games gebruiken als beide RF-modules uitstaan en de schakelaars al werken met je games.

**TX-15 met EdgeTX 2.12 en Mode 2.** Zit je gas op de linkerknuppel? Download [het EdgeTX Games-sjabloon als ZIP-bestand](https://raw.githubusercontent.com/DefyGravityFPV/game-portfolio/main/edgetx/EdgeTX-Games-Template.zip). Pak het ZIP-bestand uit en kopieer `TEMPLATES` en `IMAGES` naar de hoofdmap van de SD-kaart van je zender. Voeg ze samen met de bestaande mappen. Het modelbestand hoort in `TEMPLATES/EdgeTX Games/EdgeTX Games.yml` en de modelafbeelding in `IMAGES/GamePad.png`.

Open op de zender **Manage Models → New → New Model**. Open de map **EdgeTX Games** en kies daarin **EdgeTX Games**. De zender maakt en selecteert een nieuw model met de juiste instellingen voor de knuppels en schakelaars. Als je het sjabloonbestand kopieert of vervangt, behouden eerder gemaakte modellen hun instellingen. Maak een nieuw model om de schakelaarinstellingen uit dit sjabloon te gebruiken. [EdgeTX-modelsjablonen](https://manual.edgetx.org/color-radios/select-model#creating-a-new-model)

**Andere zenders.** Open **Manage Models → New → New Model → Blank Model** en noem het model **EdgeTX Games**. Wil je het via USB gebruiken, open dan hieronder **USB-besturing handmatig instellen**.

**Voordat je speelt**, selecteer je het model voor games. Controleer in **Model Setup** of zowel **Internal RF** als **External RF** op **Off** staat. Om op de zender te spelen, open je de game via **Tools** of **Apps**.

<a name="play-over-usb-on-windows"></a>

## Speel op Windows via USB

![Illustratie van een FPV-zender die via USB is aangesloten op een laptop op een neonverlichte werkbank](../../media/edgetx-usb-desk.jpg)

1. Selecteer het model voor games terwijl de USB-kabel los is. Controleer of **Model Setup → USB Joystick** op **Classic** staat. Sluit een USB-datakabel aan op de **datapoort** van je zender en kies **USB Joystick** als de zender daarom vraagt.
2. Druk op **Windows + R**, typ `joy.cpl` en druk op **Enter**. Selecteer je zender en open **Eigenschappen → Testen**. Beweeg beide knuppels en zet de schakelaars om. Met het TX-15-sjabloon reageren de knopindicatoren **1–12** op de schakelaars.
3. Volg de instructies van de game voor het instellen van een USB-controller. Gebruik het zenderprofiel dat de game aanbiedt, als dat beschikbaar is.

**Werken de knuppels wel, maar de schakelaars niet?** Open op de zender **Channel Monitor** en zet de schakelaars om. Kijk bij het TX-15-sjabloon naar **CH9–CH20**. Als die kanalen niet reageren, maak en selecteer dan een nieuw model op basis van het sjabloon. Reageren de kanalen wel en blijven de knoppen in Windows donker? Controleer of **Classic** is geselecteerd en sluit de USB-kabel opnieuw aan. [EdgeTX Channel Monitor](https://manual.edgetx.org/color-radios/channel-monitor)

<details>
<summary>USB-besturing handmatig instellen</summary>

Heb je een leeg model gemaakt op een zender in Mode 2? Geef elk kanaal hieronder onder **Mixes** één mixerregel met een gewicht van 100%.

| Kanaal | Bron | Besturing |
| --- | --- | --- |
| CH1 | `Ail` | Rechterknuppel naar links en rechts |
| CH2 | `Ele` | Rechterknuppel omhoog en omlaag |
| CH3 | `Thr` | Linkerknuppel omhoog en omlaag |
| CH4 | `Rud` | Linkerknuppel naar links en rechts |

Wil je een schakelaar via USB gebruiken, stel die dan in om een knopnummer door te geven dat de game herkent. In Classic-modus komt CH9 overeen met knop 1, CH10 met knop 2, enzovoort. Kijk welk nummer bij de Windows-test oplicht en wijs het toe in de controllerinstellingen van de game als die beschikbaar zijn. Je kunt ook met de knuppels sturen en het toetsenbord voor acties gebruiken. [Toewijzing van USB-kanalen in EdgeTX](https://manual.edgetx.org/color-radios/model-settings/model-setup/usb-joystick)

</details>

[Bekijk de games](../../../docs/readme/README.nl.md) · [Sjabloonbestand](../../TEMPLATES/EdgeTX%20Games/EdgeTX%20Games.yml) · [Licentie van het sjabloon](../../TEMPLATES/EdgeTX%20Games/LICENSE.txt) · [Technische gegevens van het sjabloon](../template-reference.md)
