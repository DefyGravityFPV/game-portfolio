<details>
<summary>🌐 Lingue · <strong>Italiano</strong></summary>

<p>
  <a href="../../README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <strong>Italiano</strong> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.ru.md">Русский</a> · <a href="README.uk.md">Українська</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a>
</p>

</details>

# Configura il radiocomando EdgeTX per giocare

Un **modello** EdgeTX è un insieme di impostazioni del radiocomando salvate. Crea un modello dedicato ai giochi, così quando torni a volare ritrovi le impostazioni dei tuoi velivoli come le avevi lasciate. Con entrambi i moduli RF spenti, puoi usare il radiocomando per giocare senza inviare comandi a un velivolo.

**Perché configurare gli interruttori.** Tramite USB, Windows riconosce i comandi come pulsanti numerati. La configurazione del radiocomando nel gioco usa numeri precisi per avviare una partita o tornare indietro. Il modello indica al radiocomando quale numero inviare quando azioni un interruttore. Se i numeri non corrispondono, l'interruttore può attivare un'altra azione o non avere alcun effetto. [Come EdgeTX trasmette i comandi via USB](https://manual.edgetx.org/color-radios/model-settings/model-setup/usb-joystick)

![Un radiocomando FPV, un visore e un piccolo quadricottero su un banco di lavoro che si affaccia sulle luci al neon di LiPo City](../../media/edgetx-arcade-workbench.jpg)

[Configura il radiocomando](#set-up-your-radio) · [Gioca su Windows tramite USB](#play-over-usb-on-windows)

<a name="set-up-your-radio"></a>

## Configura il radiocomando

Hai già un modello per il simulatore? Puoi usarlo anche per giocare se entrambi i moduli RF sono spenti e gli interruttori funzionano già con i tuoi giochi.

**TX-15 con EdgeTX 2.12 in Mode 2.** Se il gas è sullo stick sinistro, scarica [il modello EdgeTX Games in formato ZIP](https://raw.githubusercontent.com/DefyGravityFPV/game-portfolio/main/edgetx/EdgeTX-Games-Template.zip). Estrai lo ZIP e copia `TEMPLATES` e `IMAGES` nella directory principale della scheda SD del radiocomando, unendole alle cartelle esistenti. Il file del modello va in `TEMPLATES/EdgeTX Games/EdgeTX Games.yml` e l’immagine del modello in `IMAGES/GamePad.png`.

Sul radiocomando, apri **Manage Models → New → New Model**. Apri la cartella **EdgeTX Games** e seleziona **EdgeTX Games** al suo interno. Il radiocomando crea e seleziona un nuovo modello con gli stick e gli interruttori già configurati. Copiare o sostituire il file lascia intatti i modelli già salvati. Crea un nuovo modello per applicare le impostazioni degli interruttori. [Modelli di configurazione EdgeTX](https://manual.edgetx.org/color-radios/select-model#creating-a-new-model)

**Altri radiocomandi.** Apri **Manage Models → New → New Model → Blank Model** e assegna al modello il nome **EdgeTX Games**. Per usarlo tramite USB, apri più sotto **Configura a mano i comandi USB**.

**Prima di giocare**, seleziona il modello di gioco. In **Model Setup**, verifica che **Internal RF** ed **External RF** siano entrambi su **Off**. Per giocare sul radiocomando, apri il gioco da **Tools** o **Apps**.

<a name="play-over-usb-on-windows"></a>

## Gioca su Windows tramite USB

![Illustrazione di un radiocomando FPV collegato via USB a un portatile su un banco di lavoro illuminato al neon](../../media/edgetx-usb-desk.jpg)

1. Con il cavo USB scollegato, seleziona il modello di gioco e verifica che **Model Setup → USB Joystick** sia su **Classic**. Collega un cavo USB dati alla **porta dati** del radiocomando e, se richiesto, scegli **USB Joystick**.
2. Premi **Windows + R**, digita `joy.cpl` e premi **Invio**. Seleziona il radiocomando e apri **Proprietà → Test**. Muovi entrambi gli stick e aziona gli interruttori. Con il modello di configurazione per TX-15, gli interruttori accendono gli indicatori dei pulsanti **1–12**.
3. Segui le istruzioni del gioco per configurare il controller USB. Se disponibile, usa la configurazione predefinita per il radiocomando.

**Gli stick funzionano e gli interruttori no?** Sul radiocomando, apri **Channel Monitor** e aziona gli interruttori. Con il modello di configurazione per TX-15, osserva i canali **CH9–CH20**. Se restano fermi, crea e seleziona un nuovo modello a partire dal file di configurazione. Se i canali si muovono ma gli indicatori dei pulsanti in Windows restano spenti, verifica che sia selezionato **Classic**, poi scollega e ricollega il cavo USB. [Monitor dei canali EdgeTX](https://manual.edgetx.org/color-radios/channel-monitor)

<details>
<summary>Configura a mano i comandi USB</summary>

Se hai creato un modello vuoto su un radiocomando in Mode 2, vai in **Mixes** e assegna a ciascuno di questi canali un mix con peso al 100%.

| Canale | Sorgente | Comando |
| --- | --- | --- |
| CH1 | `Ail` | Stick destro a sinistra e a destra |
| CH2 | `Ele` | Stick destro in alto e in basso |
| CH3 | `Thr` | Stick sinistro in alto e in basso |
| CH4 | `Rud` | Stick sinistro a sinistra e a destra |

Per usare un interruttore via USB, configuralo in modo che invii il numero di un pulsante riconosciuto dal gioco. In modalità Classic, CH9 corrisponde al pulsante 1, CH10 al pulsante 2 e così via. Verifica il numero nel test di Windows e assegnalo nelle impostazioni dei comandi del gioco, se disponibili. Puoi anche usare la tastiera per le azioni e gli stick per muoverti. [Mappatura dei canali USB di EdgeTX](https://manual.edgetx.org/color-radios/model-settings/model-setup/usb-joystick)

</details>

[Esplora i giochi](../../../docs/readme/README.it.md) · [File di configurazione](../../TEMPLATES/EdgeTX%20Games/EdgeTX%20Games.yml) · [Licenza del modello di configurazione](../../TEMPLATES/EdgeTX%20Games/LICENSE.txt) · [Riferimento tecnico](../template-reference.md)
