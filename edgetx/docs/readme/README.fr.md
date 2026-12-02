<details>
<summary>🌐 Langues · <strong>Français</strong></summary>

<p>
  <a href="../../README.md">English</a> · <a href="README.es.md">Español</a> · <strong>Français</strong> · <a href="README.de.md">Deutsch</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.it.md">Italiano</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.ru.md">Русский</a> · <a href="README.uk.md">Українська</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a>
</p>

</details>

# Configurez votre radiocommande EdgeTX pour jouer

Un **modèle** EdgeTX regroupe les réglages enregistrés de votre radiocommande. Créez un modèle réservé aux jeux pour retrouver les réglages de vos appareils quand vous reprendrez le vol. Avec les deux modules radiofréquence (RF) désactivés, la radiocommande peut piloter un jeu sans envoyer d’ordres à un appareil.

**Pourquoi configurer les interrupteurs.** En USB, Windows détecte des boutons numérotés. Le profil de radiocommande du jeu attend des numéros précis pour démarrer une partie ou revenir en arrière. Le modèle indique à la radio quel numéro transmettre quand vous actionnez un interrupteur. Si le numéro ne correspond pas, l’interrupteur peut déclencher une autre action ou rester sans effet. [Comment EdgeTX transmet les commandes par USB](https://manual.edgetx.org/color-radios/model-settings/model-setup/usb-joystick)

![Une radiocommande FPV, des lunettes et un petit drone sur un établi avec vue sur les néons de LiPo City](../../media/edgetx-arcade-workbench.jpg)

[Configurez votre radiocommande](#set-up-your-radio) · [Jouez en USB sous Windows](#play-over-usb-on-windows)

<a name="set-up-your-radio"></a>
## Configurez votre radiocommande

Vous avez déjà un modèle pour un simulateur ? Vous pouvez l’utiliser pour jouer si les deux modules RF sont désactivés et si les interrupteurs fonctionnent déjà dans vos jeux.

**TX-15 avec EdgeTX 2.12 en mode 2.** Si les gaz sont sur le manche gauche, téléchargez [l’archive ZIP du modèle EdgeTX Games](https://raw.githubusercontent.com/DefyGravityFPV/game-portfolio/main/edgetx/EdgeTX-Games-Template.zip). Décompressez le ZIP et copiez `TEMPLATES` et `IMAGES` à la racine de la carte SD de votre radiocommande. Fusionnez-les avec les dossiers existants. Le fichier du modèle se trouve dans `TEMPLATES/EdgeTX Games/EdgeTX Games.yml` et l’image du modèle dans `IMAGES/GamePad.png`.

Sur la radiocommande, ouvrez **Manage Models → New → New Model**. Ouvrez le dossier **EdgeTX Games** et sélectionnez **EdgeTX Games** à l’intérieur. La radiocommande crée et sélectionne un nouveau modèle avec les manches et les interrupteurs déjà configurés. Lorsque vous copiez ou remplacez le fichier du modèle prédéfini, les modèles déjà créés conservent leurs réglages. Créez un nouveau modèle pour appliquer les réglages des interrupteurs. [Modèles prédéfinis dans EdgeTX](https://manual.edgetx.org/color-radios/select-model#creating-a-new-model)

**Autres radiocommandes.** Ouvrez **Manage Models → New → New Model → Blank Model** et nommez le modèle **EdgeTX Games**. Si vous comptez l’utiliser en USB, ouvrez plus bas **Configuration manuelle des commandes USB**.

**Avant de jouer**, sélectionnez votre modèle de jeu. Dans **Model Setup**, assurez-vous que **Internal RF** et **External RF** sont tous deux sur **Off**. Pour jouer sur la radiocommande, ouvrez le jeu depuis **Tools** ou **Apps**.

<a name="play-over-usb-on-windows"></a>
## Jouez en USB sous Windows

![Illustration d’une radiocommande FPV reliée par USB à un ordinateur portable sur un établi éclairé au néon](../../media/edgetx-usb-desk.jpg)

1. Avec le câble USB débranché, sélectionnez le modèle de jeu et vérifiez que **Model Setup → USB Joystick** est réglé sur **Classic**. Branchez un câble USB de données sur le **port de données** de la radiocommande et choisissez **USB Joystick** si l’option s’affiche.
2. Appuyez sur **Windows + R**, saisissez `joy.cpl` et appuyez sur **Entrée**. Sélectionnez votre radiocommande, puis ouvrez **Propriétés → Tester**. Bougez les deux manches et actionnez les interrupteurs. Avec le modèle prédéfini pour la TX-15, les interrupteurs allument les voyants des boutons **1–12**.
3. Suivez les instructions du jeu pour configurer la manette USB. Si le jeu propose un profil pour votre radiocommande, utilisez-le.

**Les manches répondent, mais les interrupteurs restent sans effet ?** Sur la radiocommande, ouvrez **Channel Monitor** et actionnez les interrupteurs. Avec le modèle prédéfini pour la TX-15, surveillez les canaux **CH9–CH20**. Si ces canaux ne réagissent pas, créez et sélectionnez un nouveau modèle à partir du modèle prédéfini. Si les canaux changent alors que les voyants restent éteints sous Windows, vérifiez que **Classic** est sélectionné, puis débranchez et rebranchez le câble USB. [Moniteur de canaux d’EdgeTX](https://manual.edgetx.org/color-radios/channel-monitor)

<details>
<summary>Configuration manuelle des commandes USB</summary>

Si vous avez créé un modèle vierge sur une radiocommande en mode 2, ajoutez dans **Mixes** un mixage à 100 % pour chacun des canaux suivants.

| Canal | Source | Commande |
| --- | --- | --- |
| CH1 | `Ail` | Manche droit, de gauche à droite |
| CH2 | `Ele` | Manche droit, de haut en bas |
| CH3 | `Thr` | Manche gauche, de haut en bas |
| CH4 | `Rud` | Manche gauche, de gauche à droite |

Pour utiliser un interrupteur en USB, configurez-le pour qu’il envoie un bouton reconnu par le jeu. En mode Classic, CH9 correspond au bouton 1, CH10 au bouton 2, et ainsi de suite. Vérifiez le numéro dans le test de Windows et attribuez-le dans les réglages de la manette du jeu si cette option existe. Vous pouvez aussi utiliser le clavier pour les actions et les manches pour vous déplacer. [Correspondance des canaux USB dans EdgeTX](https://manual.edgetx.org/color-radios/model-settings/model-setup/usb-joystick)

</details>

[Voir les jeux](../../../docs/readme/README.fr.md) · [Fichier du modèle prédéfini](../../TEMPLATES/EdgeTX%20Games/EdgeTX%20Games.yml) · [Licence du modèle](../../TEMPLATES/EdgeTX%20Games/LICENSE.txt) · [Référence du modèle](../template-reference.md)
