<details>
<summary>🌐 Idiomas · <strong>Português (Brasil)</strong></summary>

<p>
  <a href="../../README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <strong>Português (Brasil)</strong> · <a href="README.it.md">Italiano</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.ru.md">Русский</a> · <a href="README.uk.md">Українська</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a>
</p>

</details>

# Configure seu rádio EdgeTX para jogar

Um **modelo** do EdgeTX é um conjunto de configurações salvas do rádio. Crie um modelo só para jogar. Assim, quando voltar a pilotar, as configurações das suas aeronaves estarão como você as deixou. Com os dois módulos de radiofrequência (RF) desligados, o rádio pode controlar um jogo sem enviar comandos a uma aeronave.

**Por que vale a pena configurar as chaves.** Pela conexão USB, o Windows detecta botões numerados. O perfil de rádio do jogo procura números específicos para iniciar uma partida ou voltar. O modelo diz ao rádio qual número enviar quando você aciona uma chave. Se os números não coincidirem, a chave pode acionar outra função ou não fazer nada. [Como o EdgeTX envia os controles por USB](https://manual.edgetx.org/color-radios/model-settings/model-setup/usb-joystick)

![Um rádio FPV, óculos e um pequeno drone sobre uma bancada com vista para as luzes de neon de LiPo City](../../media/edgetx-arcade-workbench.jpg)

[Configure seu rádio](#set-up-your-radio) · [Jogue por USB no Windows](#play-over-usb-on-windows)

<a name="set-up-your-radio"></a>
## Configure seu rádio

Já tem um modelo para simulador? Você pode usá-lo para jogar se os dois módulos de RF estiverem desligados e as chaves já funcionarem nos seus jogos.

**TX-15 com EdgeTX 2.12 no Modo 2.** Se o acelerador fica no manche esquerdo, baixe o [ZIP da predefinição EdgeTX Games](https://raw.githubusercontent.com/DefyGravityFPV/game-portfolio/main/edgetx/EdgeTX-Games-Template.zip). Extraia o ZIP e copie `TEMPLATES` e `IMAGES` para a raiz do cartão SD do rádio, mesclando essas pastas com as que já existem. O arquivo do modelo fica em `TEMPLATES/EdgeTX Games/EdgeTX Games.yml` e a imagem do modelo em `IMAGES/GamePad.png`.

No rádio, abra **Manage Models → New → New Model**. Abra a pasta **EdgeTX Games** e selecione **EdgeTX Games** dentro dela. O rádio cria e seleciona um novo modelo com os manches e as chaves já configurados. Ao copiar ou substituir o arquivo da predefinição, os modelos que você já criou mantêm as configurações que tinham. Crie um modelo novo para aplicar as configurações das chaves. [Predefinições de modelos do EdgeTX](https://manual.edgetx.org/color-radios/select-model#creating-a-new-model)

**Outros rádios.** Abra **Manage Models → New → New Model → Blank Model** e dê ao modelo o nome **EdgeTX Games**. Se for usar o modelo por USB, abra a seção **Configurar os controles USB manualmente** abaixo.

**Antes de jogar**, selecione o modelo para jogos. Em **Model Setup**, confira se **Internal RF** e **External RF** mostram **Off**. Para jogar no próprio rádio, abra o jogo em **Tools** ou **Apps**.

<a name="play-over-usb-on-windows"></a>
## Jogue por USB no Windows

![Ilustração de um rádio FPV e um notebook conectados por USB em uma bancada iluminada por neon](../../media/edgetx-usb-desk.jpg)

1. Com o cabo USB desconectado, selecione o modelo para jogos e confira se **Model Setup → USB Joystick** está em **Classic**. Conecte um cabo USB de dados à **porta de dados** do rádio e escolha **USB Joystick** se a opção aparecer.
2. Pressione **Windows + R**, digite `joy.cpl` e pressione **Enter**. Selecione seu rádio e abra **Propriedades → Testar**. Mova os dois manches e acione as chaves. Com a predefinição da TX-15, as chaves acendem os indicadores dos botões **1–12**.
3. Siga as instruções do jogo para configurar o controle USB. Use o perfil do seu rádio, se o jogo oferecer um.

**Os manches funcionam, mas as chaves não respondem?** No rádio, abra **Channel Monitor** e acione as chaves. Com a predefinição da TX-15, observe os canais **CH9–CH20**. Se esses canais não reagirem, crie e selecione um novo modelo a partir da predefinição. Se os canais reagirem, mas os indicadores dos botões no Windows continuarem apagados, confira se **Classic** está selecionado. Em seguida, desconecte e reconecte o cabo USB. [Monitor de canais do EdgeTX](https://manual.edgetx.org/color-radios/channel-monitor)

<details>
<summary>Configurar os controles USB manualmente</summary>

Se você criou um modelo em branco em um rádio no Modo 2, adicione em **Mixes** uma mixagem de 100% para cada um destes canais.

| Canal | Fonte | O que controla |
| --- | --- | --- |
| CH1 | `Ail` | Manche direito para a esquerda e para a direita |
| CH2 | `Ele` | Manche direito para cima e para baixo |
| CH3 | `Thr` | Manche esquerdo para cima e para baixo |
| CH4 | `Rud` | Manche esquerdo para a esquerda e para a direita |

Para usar uma chave por USB, configure-a para enviar um botão que o jogo reconheça. No modo Classic, CH9 envia o botão 1, CH10 envia o botão 2 e assim por diante. Confira o número no teste do Windows e atribua o botão nas configurações de controle do jogo, se estiverem disponíveis. Você também pode usar o teclado para as ações e os manches para se mover. [Mapeamento dos canais USB do EdgeTX](https://manual.edgetx.org/color-radios/model-settings/model-setup/usb-joystick)

</details>

[Ver os jogos](../../../docs/readme/README.pt-BR.md) · [Arquivo da predefinição](../../TEMPLATES/EdgeTX%20Games/EdgeTX%20Games.yml) · [Licença da predefinição](../../TEMPLATES/EdgeTX%20Games/LICENSE.txt) · [Referência da predefinição](../template-reference.md)
