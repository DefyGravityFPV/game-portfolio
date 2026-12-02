<details>
<summary>🌐 言語 · <strong>日本語</strong></summary>

<p>
  <a href="../../README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.it.md">Italiano</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.ru.md">Русский</a> · <a href="README.uk.md">Українська</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文</a> · <strong>日本語</strong> · <a href="README.ko.md">한국어</a>
</p>

</details>

# EdgeTX プロポをゲーム用に設定する

EdgeTX の **モデル** とは、プロポの設定をひとまとめに保存したものです。ゲーム専用のモデルを作っておけば、飛行に戻るときに機体の設定を変えずに済みます。内蔵と外付けの RF モジュールを両方オフにすれば、機体に操作信号を送らずに、プロポでゲームを操作できます。

**スイッチの割り当てが必要な理由。** USB で接続すると、Windows はスイッチの操作を番号付きのボタンとして受け取ります。ゲームのプロポ用プリセットでは、開始や戻る操作に特定のボタン番号が割り当てられています。モデルの設定で、どのスイッチを動かすとどの番号が送られるかが決まります。番号が合わないと、別の操作になったり、何も反応しなかったりします。 [EdgeTX の USB 操作信号の仕組み](https://manual.edgetx.org/color-radios/model-settings/model-setup/usb-joystick)

![ネオンに照らされた LiPo City を望む作業台に、FPV プロポ、ゴーグル、小型クアッドが並ぶ](../../media/edgetx-arcade-workbench.jpg)

[プロポを設定する](#set-up-your-radio) · [Windows で USB 接続して遊ぶ](#play-over-usb-on-windows)

<a name="set-up-your-radio"></a>
## プロポを設定する

シミュレーター用のモデルは、内蔵と外付けの RF モジュールが両方オフで、遊びたいゲームでもスイッチがすでに使えるなら、そのまま使えます。

**EdgeTX 2.12 と Mode 2 を使用する TX-15。** 左スティックがスロットルなら、[EdgeTX Games テンプレートの ZIP ファイル](https://raw.githubusercontent.com/DefyGravityFPV/game-portfolio/main/edgetx/EdgeTX-Games-Template.zip)をダウンロードしてください。ZIP を展開し、`TEMPLATES` と `IMAGES` をプロポの SD カードのルートにコピーします。同名のフォルダーがあれば統合します。モデルファイルは `TEMPLATES/EdgeTX Games/EdgeTX Games.yml`、モデルの画像は `IMAGES/GamePad.png` に置きます。

プロポで **モデル管理（Manage Models）→ 新規（New）→ 新規モデル（New Model）** を開きます。**EdgeTX Games** フォルダーを開き、中にある **EdgeTX Games** を選びます。スティックとスイッチを設定済みの新しいモデルが作成され、自動的に選択されます。テンプレートファイルをコピーしたり置き換えたりしても、以前作ったモデルの設定はそのままです。このテンプレートのスイッチ設定を使うには、新しいモデルを作成してください。 [EdgeTX のモデルテンプレート](https://manual.edgetx.org/color-radios/select-model#creating-a-new-model)

**その他のプロポ。** **モデル管理（Manage Models）→ 新規（New）→ 新規モデル（New Model）→ 空のモデル（Blank Model）** を開き、**EdgeTX Games** という名前を付けます。USB で使う場合は、下の **USB 操作を手動で設定する** を開いてください。

**遊ぶ前に**、ゲーム用モデルを選択します。**モデル設定（Model Setup）** を開き、**内蔵 RF（Internal RF）** と **外付け RF（External RF）** が両方とも **Off** になっていることを確認してください。プロポで遊ぶときは **Tools** または **Apps** からゲームを起動します。

<a name="play-over-usb-on-windows"></a>
## Windows で USB 接続して遊ぶ

![ネオンの光が差す作業台で、FPV プロポとノートパソコンが USB でつながっている](../../media/edgetx-usb-desk.jpg)

1. USB ケーブルを抜いた状態でゲーム用モデルを選択し、**モデル設定（Model Setup）→ USB Joystick** が **Classic** になっていることを確認します。USB データケーブルをプロポの **データ用ポート** に接続します。接続モードを聞かれたら **USB Joystick** を選びます。
2. **Windows + R** を押し、`joy.cpl` と入力して **Enter** を押します。プロポを選び、**プロパティ（Properties）→ テスト（Test）** を開きます。両方のスティックを動かし、スイッチも操作してみます。TX-15 テンプレートでは、スイッチは画面上のボタン **1–12** に対応します。
3. ゲームの案内に従って USB コントローラーを設定します。プロポ用のプリセットがあれば、それを使ってください。

**スティックは動くのに、スイッチが反応しない場合。** プロポで **チャンネルモニター（Channel Monitor）** を開き、スイッチを操作します。TX-15 テンプレートを使っている場合は **CH9–CH20** を確認してください。値が変わらなければ、テンプレートから新しいモデルを作成して選択します。値が変わるのに Windows のボタン表示が点灯しない場合は、**Classic** が選ばれていることを確認し、USB ケーブルを抜いてから挿し直します。 [EdgeTX のチャンネルモニター](https://manual.edgetx.org/color-radios/channel-monitor)

<details>
<summary>USB 操作を手動で設定する</summary>

Mode 2 のプロポで空のモデルを作った場合は、**ミキサー（Mixes）** で、下のチャンネルにそれぞれウェイト 100% のミックスを 1 つずつ設定します。

| チャンネル | 入力ソース | 操作 |
| --- | --- | --- |
| CH1 | `Ail` | 右スティックの左右 |
| CH2 | `Ele` | 右スティックの上下 |
| CH3 | `Thr` | 左スティックの上下 |
| CH4 | `Rud` | 左スティックの左右 |

USB でスイッチを使う場合は、ゲームが読み取れるボタンを送るように設定します。Classic モードでは、CH9 がボタン 1、CH10 がボタン 2 に対応し、以降もこの順番で続きます。Windows のテスト画面で番号を確認し、ゲーム側で変更できる場合は操作設定で割り当てます。スティックで方向を操作し、アクションにはキーボードを使うこともできます。 [EdgeTX の USB チャンネル割り当て](https://manual.edgetx.org/color-radios/model-settings/model-setup/usb-joystick)

</details>

[ゲーム一覧を見る](../../../docs/readme/README.ja.md) · [テンプレートファイル](../../TEMPLATES/EdgeTX%20Games/EdgeTX%20Games.yml) · [テンプレートのライセンス](../../TEMPLATES/EdgeTX%20Games/LICENSE.txt) · [テンプレートのリファレンス](../template-reference.md)
