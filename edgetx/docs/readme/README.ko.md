<details>
<summary>🌐 언어 · <strong>한국어</strong></summary>

<p>
  <a href="../../README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.it.md">Italiano</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.ru.md">Русский</a> · <a href="README.uk.md">Українська</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <strong>한국어</strong>
</p>

</details>

# EdgeTX 조종기를 게임용으로 설정하기

EdgeTX의 **모델**은 조종기 설정을 모아 저장한 것입니다. 게임 전용 모델을 하나 만들면 다시 비행할 때 기존 기체 설정을 그대로 쓸 수 있습니다. 내부와 외부 RF 모듈을 모두 끄면 기체에 조종 신호를 보내지 않고도 게임을 조작할 수 있습니다.

**스위치 설정이 중요한 이유.** USB로 연결하면 Windows는 스위치 입력을 번호가 붙은 버튼으로 받습니다. 게임의 조종기 프리셋은 시작이나 뒤로 가기에 정해진 버튼 번호를 사용합니다. 모델 설정에 따라 스위치를 움직였을 때 전송되는 번호가 정해집니다. 번호가 맞지 않으면 다른 동작이 실행되거나 아무 반응이 없을 수 있습니다. [EdgeTX가 USB 입력을 보내는 방식](https://manual.edgetx.org/color-radios/model-settings/model-setup/usb-joystick)

![네온이 빛나는 LiPo City가 내려다보이는 작업대 위에 FPV 조종기, 고글, 소형 쿼드콥터가 놓여 있다](../../media/edgetx-arcade-workbench.jpg)

[조종기 설정하기](#set-up-your-radio) · [Windows에서 USB로 플레이하기](#play-over-usb-on-windows)

<a name="set-up-your-radio"></a>
## 조종기 설정하기

이미 시뮬레이터에 쓰는 모델이 있나요? 내부와 외부 RF 모듈이 모두 꺼져 있고 플레이할 게임에서 스위치가 이미 제대로 작동한다면 그 모델을 그대로 써도 됩니다.

**EdgeTX 2.12와 Mode 2를 사용하는 TX-15.** 스로틀이 왼쪽 스틱에 있다면 [EdgeTX Games 템플릿 ZIP](https://raw.githubusercontent.com/DefyGravityFPV/game-portfolio/main/edgetx/EdgeTX-Games-Template.zip)을 다운로드하세요. ZIP을 풀고 `TEMPLATES`와 `IMAGES`를 조종기 SD 카드의 루트에 복사하세요. 같은 이름의 폴더가 있으면 병합하세요. 모델 파일은 `TEMPLATES/EdgeTX Games/EdgeTX Games.yml`에, 모델 이미지는 `IMAGES/GamePad.png`에 둡니다.

조종기에서 **모델 관리(Manage Models) → 새로 만들기(New) → 새 모델(New Model)**을 여세요. **EdgeTX Games** 폴더를 열고 그 안의 **EdgeTX Games**를 선택하세요. 조종기가 스틱과 스위치가 설정된 새 모델을 만들고 선택합니다. 템플릿 파일을 복사하거나 교체해도 이전에 만든 모델에는 기존 설정이 그대로 남습니다. 이 템플릿의 스위치 설정을 적용하려면 새 모델을 만드세요. [EdgeTX 모델 템플릿](https://manual.edgetx.org/color-radios/select-model#creating-a-new-model)

**다른 조종기.** **모델 관리(Manage Models) → 새로 만들기(New) → 새 모델(New Model) → 빈 모델(Blank Model)**을 열고 모델 이름을 **EdgeTX Games**로 지정하세요. USB로 사용할 모델이라면 아래의 **USB 입력 직접 설정하기**를 펼치세요.

**플레이하기 전에** 게임용 모델을 선택하세요. **모델 설정(Model Setup)**에서 **내부 RF(Internal RF)**와 **외부 RF(External RF)**가 모두 **Off**로 표시되는지 확인하세요. 조종기에서 바로 플레이하려면 **Tools** 또는 **Apps**에서 게임을 여세요.

<a name="play-over-usb-on-windows"></a>
## Windows에서 USB로 플레이하기

![네온빛 작업대에서 FPV 조종기와 노트북이 USB 케이블로 연결되어 있다](../../media/edgetx-usb-desk.jpg)

1. USB 케이블을 뺀 상태에서 게임용 모델을 선택하고 **모델 설정(Model Setup) → USB Joystick**이 **Classic**으로 설정되어 있는지 확인하세요. USB 데이터 케이블을 조종기의 **데이터 포트**에 꽂고, 연결 방식을 묻는 메시지가 나오면 **USB Joystick**을 선택하세요.
2. **Windows + R**을 누르고 `joy.cpl`을 입력한 뒤 **Enter**를 누르세요. 조종기를 선택하고 **속성(Properties) → 테스트(Test)**를 여세요. 두 스틱을 움직이고 스위치를 조작해 보세요. TX-15 템플릿에서는 스위치가 화면의 버튼 표시등 **1–12번**에 대응합니다.
3. 게임의 USB 컨트롤러 설정 안내를 따르세요. 게임에 조종기 프리셋이 있다면 사용하세요.

**스틱은 움직이는데 스위치가 반응하지 않나요?** 조종기에서 **채널 모니터(Channel Monitor)**를 열고 스위치를 조작하세요. TX-15 템플릿을 사용한다면 **CH9–CH20**을 확인하세요. 채널 값이 바뀌지 않으면 템플릿으로 새 모델을 만들어 선택하세요. 채널 값은 바뀌는데 Windows의 버튼 표시등이 켜지지 않으면 **Classic**이 선택되어 있는지 확인하고 USB 케이블을 뺐다가 다시 연결하세요. [EdgeTX 채널 모니터](https://manual.edgetx.org/color-radios/channel-monitor)

<details>
<summary>USB 입력 직접 설정하기</summary>

Mode 2 조종기에서 빈 모델을 만들었다면 **믹스(Mixes)**에서 아래 채널마다 가중치 100%인 믹스를 하나씩 추가하세요.

| 채널 | 입력 소스 | 대응하는 조작 |
| --- | --- | --- |
| CH1 | `Ail` | 오른쪽 스틱 좌우 |
| CH2 | `Ele` | 오른쪽 스틱 상하 |
| CH3 | `Thr` | 왼쪽 스틱 상하 |
| CH4 | `Rud` | 왼쪽 스틱 좌우 |

USB로 스위치를 사용하려면 게임이 읽을 수 있는 버튼 신호를 보내도록 설정하세요. Classic 모드에서는 CH9가 버튼 1, CH10이 버튼 2에 대응하며, 이후 채널도 같은 순서를 따릅니다. Windows 테스트 화면에서 번호를 확인하고, 게임이 지원한다면 조작 설정에서 버튼을 지정하세요. 스틱으로 방향을 조작하고 동작에는 키보드를 사용할 수도 있습니다. [EdgeTX USB 채널 매핑](https://manual.edgetx.org/color-radios/model-settings/model-setup/usb-joystick)

</details>

[게임 둘러보기](../../../docs/readme/README.ko.md) · [템플릿 파일](../../TEMPLATES/EdgeTX%20Games/EdgeTX%20Games.yml) · [템플릿 라이선스](../../TEMPLATES/EdgeTX%20Games/LICENSE.txt) · [템플릿 참고 자료](../template-reference.md)
