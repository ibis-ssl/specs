# トラッカー連携

SSL-Vision 互換の検出情報を Duck で追跡し、crane が受け取るまでの接続を定義する。Duck はボールとロボットの状態を推定して配信する。crane は追跡結果を世界モデルに取り込み、チームの判断と機体指令を担当する。CM4・Main への制御指令や機体フィードバックは[AI・CM4・Mainの連携条件](crane_integration.md)に従う。

## 経路とパケット

```text
SSL-Vision／シミュレータ ── SSL_WrapperPacket ──→ Duck
Duck ── TrackerWrapperPacket ──→ crane
```

| 区間 | 形式 | 利用する情報 |
|---|---|---|
| Vision → Duck | [`SSL_WrapperPacket`](https://github.com/RoboCup-SSL/ssl-game-controller/blob/master/proto/vision/ssl_vision_wrapper.proto) | カメラごとのボール・ロボットの検出情報とフィールド形状。検出位置は mm、向きは rad、撮影時刻 `t_capture` は秒 |
| Duck → crane | [`TrackerWrapperPacket`](https://github.com/RoboCup-SSL/ssl-game-controller/blob/master/proto/tracker/ssl_vision_wrapper_tracked.proto) | 配信元と追跡フレーム。ボールと両チームのロボットを含む。ロボットはチーム色と番号の組で識別する |

追跡結果の位置は SSL-Vision のフィールド座標系で **m**、速度は **m/s**、向きは **rad**、角速度は **rad/s**。入力の mm や、crane 内部でチームの向きに合わせた座標と混同しない。`TrackedFrame.timestamp` は追跡データが表す Unix 時刻（秒）であり、UDP を受信した時刻ではない。省略可能な項目やフィールドの詳細は[公式の追跡フレーム定義](https://github.com/RoboCup-SSL/ssl-game-controller/blob/master/proto/tracker/ssl_vision_detection_tracked.proto)に従う。

## 接続先と配信元

| 用途 | シミュレーション | 実機 LAN に接続する構成例 |
|---|---|---|
| Vision → Duck | `224.5.23.2:10020` | `224.5.23.2:10006` |
| Duck → crane | `224.5.23.2:11010` | `224.5.23.2:11010` |

表の通信は UDP マルチキャスト。Vision の入力は配信元に、Duck の出力は crane の受信先にそれぞれ合わせる。**標準起動の crane が受信する宛先に配信するトラッカーは1つにする。** crane の標準起動にはトラッカー名を選ぶ引数はなく、Duck か別のトラッカーかは、どの配信元をその宛先に接続するかで切り替える。Duck 単体の `default` プロファイルの送信ポート `10010` は、上表の crane 向け `11010` とは異なる。

## 接続確認と実装文書

- crane の `/world_model` で `delay_checkpoints` の `tracker_udp_received` と `tracker_parsed` が更新されることを確認する。座標が表示されるだけでは Vision の代替表示と区別できない。
- 起動方法、トラッカーの指定、実機構成への切り替えは[Crane の連携手順](https://github.com/ibis-ssl/crane/blob/develop/docs/linux-crane-duck-development.md)を参照する。Duck の設定、アルゴリズム、録画・再生は[Duck の文書](https://github.com/ibis-ssl/Duck)で管理する。
- この文書は接続条件を記載する。配備済みの版や実機での適合は、各リポジトリの結合試験と配布タグで確認する。
