<details>
<summary>🌐 Języki · <strong>Polski</strong></summary>

<p>
  <a href="../../README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.it.md">Italiano</a> · <a href="README.nl.md">Nederlands</a> · <strong>Polski</strong> · <a href="README.ru.md">Русский</a> · <a href="README.uk.md">Українська</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a>
</p>

</details>

# Skonfiguruj aparaturę EdgeTX do gier

**Model** w EdgeTX to zapisany zestaw ustawień aparatury. Utwórz osobny model do gier, aby po powrocie do latania sprzęt miał nadal te same ustawienia. Gdy oba moduły RF są wyłączone, aparatura może sterować grą bez wysyłania poleceń do modelu latającego.

**Po co ustawiać przełączniki?** Przez USB system Windows widzi ponumerowane przyciski. Profil aparatury w grze czeka na określone numery, aby rozpocząć rozgrywkę lub wrócić do poprzedniego ekranu. Model określa, jaki numer aparatura wysyła po zmianie położenia przełącznika. Jeśli numery się nie zgadzają, przełącznik może uruchomić inną funkcję lub nie zadziałać wcale. [Jak EdgeTX przesyła sygnały sterowania przez USB](https://manual.edgetx.org/color-radios/model-settings/model-setup/usb-joystick)

![Aparatura FPV, gogle i mały dron na stole warsztatowym z widokiem na oświetlone neonami LiPo City](../../media/edgetx-arcade-workbench.jpg)

[Skonfiguruj aparaturę](#set-up-your-radio) · [Graj na Windows przez USB](#play-over-usb-on-windows)

<a name="set-up-your-radio"></a>

## Skonfiguruj aparaturę

Masz już model do symulatora? Możesz używać go również do gier, jeśli oba moduły RF są wyłączone, a przełączniki działają już w twoich grach.

**TX-15 z EdgeTX 2.12 w trybie Mode 2.** Jeśli gaz jest na lewym drążku, pobierz [szablon EdgeTX Games w formacie ZIP](https://raw.githubusercontent.com/DefyGravityFPV/game-portfolio/main/edgetx/EdgeTX-Games-Template.zip). Rozpakuj ZIP i skopiuj `TEMPLATES` oraz `IMAGES` do katalogu głównego karty SD aparatury. Scal je z istniejącymi folderami. Plik modelu powinien trafić do `TEMPLATES/EdgeTX Games/EdgeTX Games.yml`, a obraz modelu do `IMAGES/GamePad.png`.

W aparaturze otwórz **Manage Models → New → New Model**. Otwórz folder **EdgeTX Games** i wybierz w nim **EdgeTX Games**. Aparatura utworzy i wybierze nowy model z gotowymi ustawieniami drążków i przełączników. Skopiowanie lub podmiana szablonu nie zmienia wcześniej zapisanych modeli. Utwórz nowy model, aby zastosować ustawienia przełączników z tego szablonu. [Szablony modeli EdgeTX](https://manual.edgetx.org/color-radios/select-model#creating-a-new-model)

**Inne aparatury.** Otwórz **Manage Models → New → New Model → Blank Model** i nadaj modelowi nazwę **EdgeTX Games**. Jeśli chcesz go używać przez USB, rozwiń poniżej sekcję **Ręczna konfiguracja sterowania przez USB**.

**Przed grą** wybierz model do gier. W **Model Setup** sprawdź, czy opcje **Internal RF** i **External RF** mają wartość **Off**. Aby zagrać na aparaturze, uruchom grę z menu **Tools** lub **Apps**.

<a name="play-over-usb-on-windows"></a>

## Graj na Windows przez USB

![Ilustracja aparatury FPV połączonej kablem USB z laptopem na stole warsztatowym oświetlonym neonami](../../media/edgetx-usb-desk.jpg)

1. Przy odłączonym kablu USB wybierz model do gier i sprawdź, czy **Model Setup → USB Joystick** jest ustawione na **Classic**. Podłącz kabel USB do transmisji danych do **portu danych** aparatury. Jeśli pojawi się pytanie o tryb połączenia, wybierz **USB Joystick**.
2. Naciśnij **Windows + R**, wpisz `joy.cpl` i naciśnij **Enter**. Wybierz aparaturę i otwórz **Właściwości → Test**. Poruszaj oboma drążkami i zmieniaj położenie przełączników. Przy użyciu szablonu dla TX-15 przełączniki zapalają kontrolki przycisków **1–12**.
3. Skonfiguruj kontroler USB zgodnie z instrukcjami gry. Jeśli gra ma gotowy profil aparatury, użyj go.

**Drążki działają, a przełączniki nie?** Otwórz na aparaturze **Channel Monitor** i zmieniaj położenie przełączników. Przy użyciu szablonu dla TX-15 obserwuj kanały **CH9–CH20**. Jeśli kanały nie reagują, utwórz i wybierz nowy model z szablonu. Jeśli kanały reagują, ale kontrolki przycisków w systemie Windows się nie zapalają, sprawdź, czy tryb **Classic** jest wybrany. Następnie odłącz i podłącz ponownie kabel USB. [Monitor kanałów EdgeTX](https://manual.edgetx.org/color-radios/channel-monitor)

<details>
<summary>Ręczna konfiguracja sterowania przez USB</summary>

Jeśli tworzysz pusty model w aparaturze pracującej w trybie Mode 2, w sekcji **Mixes** dodaj po jednym miksie o wadze 100% dla każdego z poniższych kanałów.

| Kanał | Źródło | Sterowanie |
| --- | --- | --- |
| CH1 | `Ail` | Prawy drążek w lewo i w prawo |
| CH2 | `Ele` | Prawy drążek w górę i w dół |
| CH3 | `Thr` | Lewy drążek w górę i w dół |
| CH4 | `Rud` | Lewy drążek w lewo i w prawo |

Aby używać przełącznika przez USB, ustaw go tak, aby odpowiadał przyciskowi rozpoznawanemu przez grę. W trybie Classic CH9 wysyła sygnał przycisku 1, CH10 przycisku 2 i tak dalej. Sprawdź numer w teście systemu Windows i przypisz go w ustawieniach sterowania, jeśli gra ma taką opcję. Możesz też używać klawiatury do wykonywania akcji i drążków do kierowania. [Przypisanie kanałów USB w EdgeTX](https://manual.edgetx.org/color-radios/model-settings/model-setup/usb-joystick)

</details>

[Zobacz gry](../../../docs/readme/README.pl.md) · [Plik szablonu](../../TEMPLATES/EdgeTX%20Games/EdgeTX%20Games.yml) · [Licencja szablonu](../../TEMPLATES/EdgeTX%20Games/LICENSE.txt) · [Dane techniczne szablonu](../template-reference.md)
