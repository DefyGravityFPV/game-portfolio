<details>
<summary>🌐 Idiomas · <strong>Español</strong></summary>

<p>
  <a href="../../README.md">English</a> · <strong>Español</strong> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.it.md">Italiano</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.ru.md">Русский</a> · <a href="README.uk.md">Українська</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a>
</p>

</details>

# Configura tu emisora EdgeTX para jugar

Un **modelo** de EdgeTX es un conjunto de ajustes guardados de la emisora. Crea uno solo para jugar. Así, cuando vuelvas a volar, los ajustes de tus aeronaves seguirán como los dejaste. Con los dos módulos de radiofrecuencia (RF) apagados, la emisora puede controlar un juego sin enviar órdenes a una aeronave.

**Por qué importa configurar los interruptores.** Al conectar la emisora por USB, Windows detecta botones numerados. La configuración que trae el juego para la emisora busca números concretos para empezar una partida o volver atrás. El modelo le indica a la emisora qué número debe enviar cuando accionas un interruptor. Si los números no coinciden, el interruptor puede activar otra acción o no hacer nada. [Cómo envía EdgeTX los controles por USB](https://manual.edgetx.org/color-radios/model-settings/model-setup/usb-joystick)

![Una emisora FPV, unas gafas y un dron pequeño sobre una mesa de trabajo con vistas a las luces de neón de LiPo City](../../media/edgetx-arcade-workbench.jpg)

[Configura tu emisora](#set-up-your-radio) · [Juega por USB en Windows](#play-over-usb-on-windows)

<a name="set-up-your-radio"></a>
## Configura tu emisora

¿Ya tienes un modelo para un simulador? Puedes usarlo para jugar si los dos módulos RF están apagados y los interruptores ya funcionan con tus juegos.

**TX-15 con EdgeTX 2.12 y modo 2.** Si el acelerador está en la palanca izquierda, descarga el [ZIP de la plantilla EdgeTX Games](https://raw.githubusercontent.com/DefyGravityFPV/game-portfolio/main/edgetx/EdgeTX-Games-Template.zip). Descomprime el ZIP y copia `TEMPLATES` e `IMAGES` a la raíz de la tarjeta SD de la emisora. Combina estas carpetas con las que ya existan. El archivo del modelo va en `TEMPLATES/EdgeTX Games/EdgeTX Games.yml` y la imagen del modelo en `IMAGES/GamePad.png`.

En la emisora, abre **Manage Models → New → New Model**. Abre la carpeta **EdgeTX Games** y selecciona **EdgeTX Games** dentro de ella. La emisora crea y selecciona un nuevo modelo con las palancas y los interruptores configurados. Al copiar o sustituir el archivo de la plantilla, los modelos que ya creaste conservan sus ajustes. Crea un modelo nuevo para aplicar la configuración de los interruptores de esta plantilla. [Plantillas de modelos de EdgeTX](https://manual.edgetx.org/color-radios/select-model#creating-a-new-model)

**Otras emisoras.** Abre **Manage Models → New → New Model → Blank Model** y ponle el nombre **EdgeTX Games**. Si vas a usarlo por USB, abre más abajo **Configura los controles USB a mano**.

**Antes de jugar**, selecciona el modelo que usas para los juegos. En **Model Setup**, asegúrate de que tanto **Internal RF** como **External RF** indiquen **Off**. Para jugar en la emisora, abre el juego desde **Tools** o **Apps**.

<a name="play-over-usb-on-windows"></a>
## Juega por USB en Windows

![Ilustración de una emisora FPV conectada por USB a un portátil sobre una mesa de trabajo iluminada con neón](../../media/edgetx-usb-desk.jpg)

1. Con el USB desconectado, selecciona el modelo de juegos y comprueba que **Model Setup → USB Joystick** esté en **Classic**. Conecta un cable USB de datos al **puerto de datos** de la emisora y elige **USB Joystick** si aparece la opción.
2. Pulsa **Windows + R**, escribe `joy.cpl` y pulsa **Intro**. Selecciona tu emisora y abre **Propiedades → Prueba**. Mueve las dos palancas y acciona los interruptores. Con la plantilla de la TX-15, los interruptores encienden los indicadores de los botones **1–12**.
3. Sigue las instrucciones del juego para configurar el mando USB. Usa el perfil para tu emisora si el juego ofrece uno.

**¿Funcionan las palancas, pero fallan los interruptores?** En la emisora, abre **Channel Monitor** y acciona los interruptores. Con la plantilla de la TX-15, fíjate en **CH9–CH20**. Si esos canales no cambian, crea y selecciona un nuevo modelo a partir de la plantilla. Si los canales cambian pero los botones de Windows no se encienden, comprueba que esté seleccionado **Classic** y vuelve a conectar el cable USB. [Monitor de canales de EdgeTX](https://manual.edgetx.org/color-radios/channel-monitor)

<details>
<summary>Configura los controles USB a mano</summary>

Si has creado un modelo en blanco en una emisora en modo 2, añade en **Mixes** una mezcla al 100 % para cada canal de la tabla.

| Canal | Fuente | Qué controla |
| --- | --- | --- |
| CH1 | `Ail` | Palanca derecha hacia la izquierda y la derecha |
| CH2 | `Ele` | Palanca derecha hacia arriba y abajo |
| CH3 | `Thr` | Palanca izquierda hacia arriba y abajo |
| CH4 | `Rud` | Palanca izquierda hacia la izquierda y la derecha |

Si quieres usar un interruptor por USB, configúralo para que envíe un botón que el juego reconozca. En modo Classic, CH9 envía el botón 1, CH10 envía el botón 2, y así sucesivamente. Comprueba el número en la prueba de Windows y asígnalo en los ajustes del mando del juego si están disponibles. También puedes usar el teclado para las acciones y manejar el movimiento con las palancas. [Asignación de canales USB de EdgeTX](https://manual.edgetx.org/color-radios/model-settings/model-setup/usb-joystick)

</details>

[Ver los juegos](../../../docs/readme/README.es.md) · [Archivo de la plantilla](../../TEMPLATES/EdgeTX%20Games/EdgeTX%20Games.yml) · [Licencia de la plantilla](../../TEMPLATES/EdgeTX%20Games/LICENSE.txt) · [Referencia de la plantilla](../template-reference.md)
