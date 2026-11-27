# インストール後の機器確認とパッチ

[linux-gaokun の対応表](https://github.com/right-0903/linux-gaokun)では USB、USB-PD、USB-C DisplayPort Alt Mode は動作扱いで、DP には UCSI PPM 初期化の問題も記載されています。以下は GK-W7X（BIOS 2.18）とローカルカーネルでの実測です。ポート、プラグの向き、接続順によって結果が変わりました。

## 最初に記録すること

カーネルのリリース、DTS/DTB の版、左右のポート、プラグの向き、充電器の状態を記録します。以下のコマンドで USB の速度とドライバー、ディスク登録、Type-C パートナー、DRM の接続と EDID、カーネルイベントの時刻を確認できます。最後のコマンドを接続操作の前に実行し、Ctrl+C で終了します。未接続時は sysfs のパターンに一致する項目がないことがあります。

~~~sh
uname -r
lsusb -t
lsblk -o NAME,TRAN,MODEL,SIZE,MOUNTPOINTS
ls -l /sys/class/typec/
grep -H . /sys/class/drm/card*-DP-*/status
wc -c /sys/class/drm/card*-DP-*/edid
sudo journalctl -kf -o short-monotonic
~~~

## 症状別の切り分け

| 症状 | 次に確認すること |
| --- | --- |
| USB ディスクが一瞬だけ認識される | `lsusb -t` の 480M/5000M とドライバーを `lsblk` と照合します。再列挙、リセット、`HC died` を区別し、登録後は読み取りも確認します。 |
| HDMI を挿しても Type-C パートナーが現れない | 同じポートで機器を付けていない USB-A アダプターと比較します。取り外し通知は来ても再接続通知が来ない例や、UCSI の直接照会でも未接続になる例がありました。 |
| パートナーは現れるが EDID が空 | EC が右側の DP 状態を報告し、HPD high が届いたかを確認します。HDMI を挿したまま充電器を外して更新と映像が戻る場合と戻らない場合がありました。 |
| EDID は読めるが LG は無信号 | AUX のレーン状態、リンクトレーニングのタイムアウト（`-110`）、EC と QMP の向きを比較します。EC が `REVERSE`、QMP が `NORMAL` の失敗後、同じ向きで再接続して両者が一致し映像が出た例を記録しました。 |
| HDMI を抜いても接続状態が残る | パートナーの解除、HPD low、EDID が 0 バイトになることを個別に確認します。DRM が解除された後も USB の状態が残る場合があるため、`lsusb -t` も比較します。 |

初回接続と同じ向きでの再接続を別々に記録し、180 度反転して繰り返します。Type-C → EC の DP 状態 → HPD → AUX/EDID → リンクトレーニング → 実際の映像の順で時刻を照合し、ケーブルは一度に一つだけ操作します。

## 関連パッチ

- **プロジェクト PR #9 · マージ済み** — 左側 USB0 HS PHY の PLL 電源（`vdda-pll-supply`）を L6D から L9D に変更しました。L6D では xHCI が応答を失い、L9D の比較試験では 480 Mbps で再列挙後、32 KiB の直接読み取りに成功しました。L9D でも初回接続は一度切れました。当時のメインライン DTS にはすでに L9D が指定されていたため、実際に使う DTB の出所を確認します。 [PR #9](https://github.com/right-0903/linux-gaokun/pull/9)
- **Linux xHCI RFC** — `USB3_ONLY` への移行後にコントローラーが応答しなくなる現象を報告し、追加計測について質問しました。 [RFC](https://lore.kernel.org/r/CA+m4KrAQZeEUL68dwJnVpO_ftJSS1ed86_XgnbW1g=EN=xKRcA@mail.gmail.com/)
- **Linux A/B/C v1 · 投稿済み、マージ未確認** — A は EC I²C の短い転送と PAN ACK の不正なビット番号を扱います。B は空の更新とエラーを区別し、コネクター別の遅延処理を行います。C は取り外し時の HPD low と DP 切り替え前の向き設定を修正します。ローカル試験では初回接続で Type-C パートナーが現れない場合が残りました。 [A](https://lore.kernel.org/r/CA+m4KrC5=QzYthdWOyeJy68OrgTCrKdYFRovD3vRC+V26NkqGw@mail.gmail.com/) · [B](https://lore.kernel.org/r/CA+m4KrA14J-3ovbau1EGjvwc1R4Maya3wzqD+n-_khotDhcRFQ@mail.gmail.com/) · [C](https://lore.kernel.org/r/CA+m4KrCtvNdz8o0abjKONb0Ys78VPk54egzCDydpvgyZs0pWuQ@mail.gmail.com/)

## 表示の向きは正常だがタッチが隅に偏る場合

表示設定が正しくても、Himax SPI タッチの座標範囲がずれることがあります。`venusdec2` の試験用 DTB を再ビルドした際、以前の補正が抜け、タッチが右下に偏りました。起動中の DT の X/Y サイズは `25600/16000`、`evtest` のマルチタッチ軸の最大値は `15999/25599` でした。

- `grep -i -A8 himax /proc/bus/input/devices` でタッチのイベントデバイスを特定し、`sudo evtest /dev/input/eventN` で `ABS_MT_POSITION_X/Y` の範囲を確認します。イベント番号は起動ごとに変わることがあります。
- この機体で検証した DTB は Himax SPI ノードで `touchscreen-size-x = <2560>` と `touchscreen-size-y = <1600>` を使います。軸の交換・反転設定は維持します。軸交換後の期待最大値は `1599/2559` です。
- DTB の再ビルド後は両方の値を確認し、試験起動で画面の四隅をタッチして確認します。表示の向き自体が変わる場合は GDM とユーザーセッションの画面設定を個別に確認します。

この範囲は、Arch の試験カーネルと Ubuntu ベースの easy-for-gaokun が使用した Himax SPI ドライバー向けです。元の linux-gaokun の DKMS ドライバーでは `25600 × 16000` の座標範囲を使います。モジュール構成なら `readlink -f /sys/bus/spi/devices/spi0.0/driver/module` でバインドされたモジュールを確認できます。ドライバーごとの差を確認したため、DTS のみを変更する PR は閉じました。 [Original driver change](https://github.com/right-0903/linux-gaokun/commit/de126d3a886d9a790dc18c0f54d690b3a4607137) · [PR #10](https://github.com/right-0903/linux-gaokun/pull/10)
