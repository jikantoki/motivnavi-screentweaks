# motivnavi-screentweaks

Motivnavi OS 用の「スクリーン設定」アプリです。KDE Plasma の電源管理（PowerDevil）の
画面持続時間を、2 つのモードから選んで切り替えます。

| モード                 | 電源接続中               | バッテリー駆動時           |
| ---------------------- | ------------------------ | -------------------------- |
| PCモード（デフォルト） | 常時点灯・スリープしない | 30秒で暗く、60秒でスリープ |
| カーナビモード         | 常時点灯・スリープしない | 1秒で暗く、3秒でスリープ   |

OK を押すと `~/.config/powerdevilrc` を書き換え、PowerDevil に設定を読み直させます。
書き換え前のファイルは `~/.config/powerdevilrc.motivnavi-screentweaks.bak` に保存されます。

## ビルド

```sh
./build-deb.sh
# → ./dist/motivnavi-screentweaks.deb
```

## インストール

```sh
sudo apt install ./dist/motivnavi-screentweaks.deb
```

画面表示には `python3-pyqt6.qtwebengine`（推奨パッケージとして自動で入ります）を使います。
入っていない場合は pywebview → PyQt5 → Chromium の `--app` ウィンドウ → 既定のブラウザの順に切り替わります。

## 使い方

```sh
motivnavi-screentweaks              # 画面を開く
motivnavi-screentweaks --status     # 現在のモードを表示
motivnavi-screentweaks --mode navi  # 画面を出さずにカーナビモードを適用（pc / navi）
motivnavi-screentweaks --backend app  # 表示方法を指定（auto / qt / webview / app / browser）
```

## 書き換える項目

```ini
[AC][Display]
DimDisplayIdleTimeoutSec=-1
DimDisplayWhenIdle=false
TurnOffDisplayIdleTimeoutSec=-1
TurnOffDisplayWhenIdle=false

[AC][SuspendAndShutdown]
AutoSuspendAction=0
LidAction=0
PowerButtonAction=16

[Battery][Display]
DimDisplayWhenIdle=true
DimDisplayIdleTimeoutSec=<暗くなる秒数>
TurnOffDisplayWhenIdle=true
TurnOffDisplayIdleTimeoutSec=<スリープ秒数>

[Battery][SuspendAndShutdown]
AutoSuspendAction=1
AutoSuspendIdleTimeoutSec=<スリープ秒数>
PowerButtonAction=16

[LowBattery][Display]
（[Battery][Display] と同じ）

[LowBattery][SuspendAndShutdown]
（[Battery][SuspendAndShutdown] と同じ）
```

上記以外のグループやキーはそのまま残します。

## 注意

- グループ名は Plasma 6 の PowerDevil が読む `SuspendAndShutdown`（d は小文字）です。
  1.0.0 は誤って `SuspendAndShutDown` に書き込んでいたため、スリープ設定が効いていませんでした。
  1.0.1 以降はモード適用時に誤ったグループを正しいグループへ自動で移します。
- 設定の反映は、システム設定と同じく D-Bus の `org.kde.Solid.PowerManagement.refreshStatus` で行います。
- PowerDevil は「画面を消す」時間を最短 30 秒に切り上げます。カーナビモードでは画面消灯より先に
  3 秒でスリープ（サスペンド）するため、実際の動作は「1 秒で暗く → 3 秒でスリープ」になります。
