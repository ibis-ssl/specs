# トラッカー連携

SSL-Vision 互換の検出情報を Duck で追跡し、crane が受け取るまでの接続を定義する。Duck はボールとロボットの状態を推定して配信する。crane は追跡結果を世界モデルに取り込み、チームの判断と機体指令を担当する。CM4・Main への制御指令や機体フィードバックは[AI・CM4・Mainの連携条件](crane_integration.md)に従う。

## 経路とパケット

```text
SSL-Vision／シミュレータ ── SSL_WrapperPacket ──→ Duck
Duck ── TrackerWrapperPacket ──→ crane
crane ── 制御指令束 ──→ Duck（実装待ち）
```

| 区間 | 形式 | 利用する情報 |
|---|---|---|
| Vision → Duck | [`SSL_WrapperPacket`](https://github.com/RoboCup-SSL/ssl-game-controller/blob/master/proto/vision/ssl_vision_wrapper.proto) | カメラごとのボール・ロボットの検出情報とフィールド形状。検出位置は mm、向きは rad、撮影時刻 `t_capture` は秒 |
| Duck → crane | [`TrackerWrapperPacket`](https://github.com/RoboCup-SSL/ssl-game-controller/blob/master/proto/tracker/ssl_vision_wrapper_tracked.proto) | 配信元と追跡フレーム。ボールと両チームのロボットを含む。ロボットはチーム色と番号の組で識別する |

追跡結果の位置は SSL-Vision のフィールド座標系で **m**、速度は **m/s**、向きは **rad**、角速度は **rad/s**。入力の mm や、crane 内部でチームの向きに合わせた座標と混同しない。`TrackedFrame.timestamp` は追跡データが表す Unix 時刻（秒）であり、UDP を受信した時刻ではない。省略可能な項目やフィールドの詳細は[公式の追跡フレーム定義](https://github.com/RoboCup-SSL/ssl-game-controller/blob/master/proto/tracker/ssl_vision_detection_tracked.proto)に従う。

追跡結果に機体帰還を添えて渡す形式は、[追跡結果と機体帰還の配信](../common/tracking_and_feedback_packet.md)を参照。この形式は未実装で、上記の既存配信は変更しない。

## 接続条件と配信元

両区間とも UDP マルチキャストを使う。Duck の受信先は Vision の配信先に、Duck の配信先は crane の受信先に合わせる。**crane が受信する宛先に配信するトラッカーは1つにする。** Duck を使う場合は、その宛先への配信元を Duck にする。

craneから機体へ送る指令は、[制御指令束](../common/control_packet.md#duck向けの制御指令束実装待ち)としてDuckへ別宛先のmulticastで渡す。上記の「配信元を1つにする」規則はトラッカーの配信宛先に対するもので、指令束には適用しない。指令束はヘッダのチーム色で送信元のチームを示すので、Duckに設定は要らない。

## 接続確認と実装文書

- crane が Duck の追跡パケットを受信して解釈できていることを確認する。座標の表示だけでは、Vision の検出情報を表示している場合と区別できない。
- アドレス・ポート、起動方法、トラッカーの指定は[Crane の連携手順](https://github.com/ibis-ssl/crane/blob/develop/docs/linux-crane-duck-development.md)を参照する。Duck の設定、アルゴリズム、録画・再生は[Duck の文書](https://github.com/ibis-ssl/Duck)で管理する。
- この文書は接続条件を記載する。配備済みの版や実機での適合は、各リポジトリの結合試験と配布タグで確認する。
