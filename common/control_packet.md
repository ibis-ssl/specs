# 制御パケット

AI（crane）から SBC を経由して Main へ送る指令の形式と、各フィールドの意味をまとめる。コマンドの定義は Orion（4 輪オムニホイール）と Atlas（4 輪ステアリング）で共通である。

経路は `crane →(Wi-Fi UDP 65 B)→ SBC →(機種別の物理通信)→ Main`。中身は 64 バイトの `RobotCommandSerializedV2` である。SBC から送る72バイトの指令の配置は共通とし、物理通信方式と採用状況は [システム構成](system_overview.md)を参照。

以下の G474 におけるフィールドの利用、受信処理、接続判定、フィードバックの説明は、`robots/orion/main` で確認した Orion の実装を指す。UART の物理設定と `FWVR` / `FWUP` の受信処理も Orion の記録で、Atlas の操舵初期化キャリブレーションは[FLAGS](#flags)に従う。

## 定義と実装の参照先

パケットのレイアウト・符号化・フィールドの意味はこの文書を正本とする。各リポジトリのヘッダとデコーダはこの契約を実装する。

| 実装 | 主な参照先 |
|---|---|
| crane | `crane_sender/include/crane_sender/robot_packet.h` |
| robotsのSBC | `shared/protocol/robot_packet.h`、`cm4/bridge/packet_codec.py` |
| Atlas Main | `atlas/main/Application/Protocol/sbc_spi_packet.c`、`atlas/main/Application/App/app_sbc_spi.c` |
| OrionMain | `orion/main/Core/Inc/robot_packet.h` |
| framework | `src/simulator/ibis_protocol.h` |

CM4の一致検査・ビルド・テストの実行方法は[CM4開発文書](https://github.com/ibis-ssl/robots/blob/main/doc/development.md)に置く。他リポジトリの対応版を含む接続条件は[連携条件](../pc/crane_integration.md)を参照する。

## 機体別の制御パケット（65 バイト）

送信側は機体ごとに 1 データグラム 65 バイトを、その機体の CM4 の `192.168.20.(100 + N):12345` へユニキャストで送る（`N` は [機体番号](system_overview.md)）。

```text
byte 0    : CHECK_COUNTER（指令本体byte 1と同じ値）
byte 1..64: RobotCommandSerializedV2（64 バイト）
```

- 複数の機体へ送るときは、各機体の IP へ個別にデータグラムを送る。
- 受信側（`ai_cmd_v2.out`）は次のパケットを採用しない：長さが 65 バイトでないもの、先頭CHECK_COUNTERが指令本体byte 1と一致しないもの、64 バイトのコマンドがすべてゼロのもの。
- 使用中のコマンドでも byte 28..31 と 38..63 はゼロとは限らない。受信側は予約領域がゼロであることを前提にしない。

送信側はこの65バイト形式を満たす必要がある。mode 4 の位置指令を送る側は、同じ外枠で下記の mode 4 フィールドを設定する。

機体IDはデータグラムに含めない。実機は宛先IP、simは機体別の受信ポートで識別する（[連携条件](../pc/crane_integration.md)）。

## Duck向けの制御指令束（実装待ち）

機体別ユニキャストはDuckが受信できないため、craneの送信器は全機体の指令を1つにまとめたデータグラムをUDP multicast `224.5.20.120:50500` へ出す。**実装待ち。** 対応版の確認前は有効にしない。

1データグラムは723バイトで、機体0〜10の固定長スロット11個を持つ。

| byte | 内容 |
|---|---|
| 0–1 | 同期値 `AB F1` |
| 2 | 版番号 1 |
| 3 | 束の送信周期番号。その周期の[CHECK_COUNTER](#check_counter)と同じ値 |
| 4–5 | 有効スロットのビットマスク（uint16、上位バイト先行）。bit Nが機体N |
| 6 | 送信元craneのチーム色。1＝黄、2＝青（`TrackerWrapperPacket`の`Team`と同じ値）。0は不正 |
| 7 | 予約（0） |
| `8 + 65N` .. `72 + 65N` | 機体Nのスロット（N=0..10）。上記の65バイトユニキャストと同一のバイト列 |

- 束は、ユニキャストを出す周期と同じ周期に、同じ`RobotCommands`から同時に作る。スロットはcraneが機体へ送る内容そのもので、CM4が書き換えた後の値（`HEADER`の`0xFE`、mode 4からmode 3への変換、CM4採番のCHECK_COUNTER）ではない。拡張bit（bit 6・7）を使う指令も同じ65バイトを載せる。
- 送らなかった機体はマスクbitを0、スロットを全ゼロにする。有効かどうかはマスクで判定し、全ゼロ判定に頼らない。
- 機体番号はスロット位置で決まり、データグラムに機体IDは含めない。チームはヘッダのチーム色で示す。Duckは設定を持たず、受信した束のチーム色とスロット位置から、`TrackerWrapperPacket`のチーム色と番号の組へ対応付ける。黄・青の両craneが同じ宛先へ送っても（自チーム同士の対戦を含む）、チーム色ごとに別の束として扱う。同じチーム色の束を出すcraneは1つにする。
- 受信側は、長さが723バイトであること、同期値、版番号、チーム色（1または2）を検査し、一致しないものを採用しない。有効スロットごとに、byte 0と指令byte 1の一致、指令が全ゼロでないことを、ユニキャストと同じ規則で検査する。不正なスロットだけを捨て、ほかのスロットは採用してよい。
- 束はチーム色ごとに最後に採用した周期番号を覚える。新しい束の周期番号と最後の番号の差を201で割った余りが1〜100のものだけを新しいとみなして採用する。0（重複）と101〜200（逆順）は捨て、有効マスクや指令を更新しない。craneは周期番号が進んだ周期にだけ束を出す。
- 採用した束の有効マスクが0の機体は、その機体の指令を「なし」に更新する。前の束のスロットを残さない。
- チーム色の束を最後に採用してから100 ms以上経った場合、そのチームの全機体の指令を「なし」とし、最後の指令を参照し続けない。失効後は周期番号の差にかかわらず次の正常な束を採用し、それを新しい基準にする。craneの停止や再起動で周期番号が巡回順に並ばなくなっても、失効後に復帰できる。
- 束は参照専用で、CM4・Mainの制御と停止判定に使わない。束の送信失敗やDuck不在でユニキャストの送信を止めない。
- Wi-Fiへ流れるmulticastの負荷（723バイト×送信周期）は未測定。送信インターフェイスはcrane側の設定とする。

## RobotCommandSerializedV2（64 バイト）

64 バイト固定長。mode 3・4 の基本指令は byte 0..37 を使う。拡張領域の解釈は [FLAGS](#flags) と入力モードで決める。

| offset | 名前 | 符号化 | 意味 |
|---|---|---|---|
| `0` | `HEADER` | 生値 | crane は `0x00` を入れる。CM4 が Main へ送る直前に `0xFE` で上書きする |
| `1` | `CHECK_COUNTER` | 生値 | [後述](#check_counter) |
| `2..3` | `VISION_GLOBAL_X` | float, range `32.767` | 外部グローバルカメラ座標系での機体の X [m] |
| `4..5` | `VISION_GLOBAL_Y` | float, range `32.767` | 同 Y [m] |
| `6..7` | `VISION_GLOBAL_THETA` | float, range `M_PI` | 同 現在角度 [rad] |
| `8..9` | `TARGET_GLOBAL_THETA` | float, range `M_PI` | グローバル座標系での目標角度 [rad] |
| `10` | `KICK_POWER` | `uint8 = value * 20` | キッカー出力 |
| `11` | `DRIBBLE_POWER` | `uint8 = value * 20` | ドリブラー出力 |
| `12..13` | `ACCELERATION_LIMIT` | float, range `32.767` | 並進加速度の上限 [m/s²] |
| `14..15` | `LINEAR_VELOCITY_LIMIT` | float, range `32.767` | 並進速度の上限 [m/s] |
| `16..17` | `ANGULAR_VELOCITY_LIMIT` | float, range `32.767` | 角速度の上限 [rad/s] |
| `18..19` | `LATENCY_TIME_MS` | uint16 生値（上位バイトが先） | 外部カメラ情報の遅延 [ms] |
| `20..21` | `ELAPSED_TIME_MS_SINCE_LAST_VISION` | uint16 生値（上位バイトが先） | この機体を最後にビジョンで捉えてからの経過時間 [ms] |
| `22` | `FLAGS` | ビット | [後述](#flags) |
| `23` | `CONTROL_MODE` | 生値 | `3` または `4`。[後述](#制御モード) |
| `24..31` | `CONTROL_MODE_ARGS` | union | `CONTROL_MODE` によって意味が変わる |
| `32..33` | `TARGET_GLOBAL_POS_X` | float, range `32.767` | mode 4 の目標位置 X [m] |
| `34..35` | `TARGET_GLOBAL_POS_Y` | float, range `32.767` | mode 4 の目標位置 Y [m] |
| `36..37` | `TERMINAL_VELOCITY` | float, range `32.767` | mode 4 の到達時の速度上限（スカラー）[m/s] |

crane は mode 3 で送るときも `TARGET_GLOBAL_POS` に現在位置を、`TERMINAL_VELOCITY` に 0 を入れる。

### FLAGS

| bit | 名前 | 意味 |
|---|---|---|
| `0` | `IS_VISION_AVAILABLE` | 外部カメラでこの機体が見えているか |
| `1` | `ENABLE_CHIP` | 1 ならチップキック、0 ならストレートキック |
| `2` | `FIELD_YAW` | AtlasのPAD_POLAR専用。1でフィールド絶対方位、0で駆動開始時に対する相対方位。他の指令では0 |
| `3` | `STOP_EMERGENCY` | 停止指令。パケット内のほかのどの指令よりも優先して走行出力を止める |
| `4` | `STEER_INIT` | Atlas の操舵初期化キャリブレーション要求。対応する Mode 3 でのみ使用する |
| `5` | `PAD_POLAR` | Atlas のネットワーク手動操作。Mode 3 と [Mode 5 A1/A2](control_modes.md#four_wheel_steering_target_mode-5) |
| `6` | `PATH_VALID` | mode 4 だけで使用する。1 のとき指令本体の byte 38..60 が経路を表す |
| `7` | `SEQUENCE_VALID` | 1 のとき指令本体の byte 61..62 が機体別の送信連番を表す（uint16、上位バイト先行） |

bit 6・7 は crane → SBC の拡張用に割り当てる。両者は独立で、0 の項目は拡張として読まない。`STEER_INIT` と `PAD_POLAR` では両方とも 0 とする。連番は `CHECK_COUNTER` と別に扱う。[経路と連番の配置](motion_control_packets.md#制御パケット)を参照。

拡張対応の SBC は Main へ渡す前に bit 6・7 をクリアする。入力が mode 4 で bit 6 が立っていた場合だけ経路領域を、bit 7 が立っていた場合だけ連番領域をゼロにする。別モードで bit 6 が立っていても、そのモードの指令値を消さない。

**実装待ち。** 送信先の SBC が拡張に対応するまでは bit 6・7 を 0 にする。現行の Atlas Main はいずれかが 1 のフレームを拒否する。

### Atlasの極座標手動操作

対応する4WS MainのJ15 SPI2で、SW7が0～2のときだけ使用する。GUI（50 Hz）またはcraneはMode 3またはMode 5 A1/A2をSBCへ送り、停止付きの準備指令から操作に移る。MainにはMode 3またはMode 5 A1が送られる。FLAGSはPAD_POLARと任意のFIELD_YAW・Vision有効bit、チップ要求時のENABLE_CHIP、停止時のSTOP_EMERGENCYに限定する。キャリブレーション要求とは排他にする。通常のAI指令ではPAD_POLARを0とし、位置制御経路でMode 3を生成するときもクリアする。

手動操作中の補機は次の形式で要求する。操作しない項目は0にする。バイト位置は64バイトの指令本体を基準とする。

- byte 11が20の間はドリブラーを回す。0で停止する。
- byte 50～53がASCIIの `KCK1` のときだけ充電を許可する。許可は最長15秒で、再開には一度許可を解除する。
- byte 10は0から20への変化で1回だけキックを要求する。充電許可が必要。ENABLE_CHIPが0ならストレート、1ならチップ。未充電や発射間隔500 ms未満で拒否された場合も、押し続けての再試行はしない。
- 停止指令、手動操作の終了、100 ms以上の指令途絶で充電・発射・ドリブラーの要求を解除する。

速度は0～並進速度上限、方向は±π rad。速度上限0.01～5 m/s、加速度上限0.1～20 m/s²、角速度上限0.1～10 rad/sを既存フィールドで指定する。目標方位は反時計回りを正とする。送信側は停止付きの準備から操作終了まで同じFIELD_YAWを指定する。SBCからMainへもこのbitが転送される。

| FIELD_YAW | 並進方向（26..27）と目標方位（8..9）の基準 | 操舵計画と方位制御で使う角度 |
|---|---|---|
| 0（GUI） | 駆動開始時の前方が+X、左が+Y | 開始時を0としたジャイロ積分角 |
| 1（crane） | Visionと同じフィールド座標。開始時の方位を引かない | MainでVisionの観測遅れとジャイロ積分を使って補正した絶対方位 |

Vision有効bitは観測の有効性だけを表し、座標系を切り替えない。旋回の減衰には両方式ともジャイロの実測角速度が使われる。停止条件は[停止判定](safety_stop.md#atlasの極座標手動操作)を参照。

### Atlasの操舵初期化キャリブレーション

対応する4WS MainのJ15 SPI2入力専用とする。送信側は機体別UDPのMode 3でFLAGSを `0x10`、速度を0（`0x7FFF`）、キックとドリブルを0とし、CHECK_COUNTERを更新しながら送る。UDP上はbyte 23、指令本体ではbyte 22のbit 4。Orion、位置制御から生成する指令、通常走行ではこのbitを0にする。Cubie A7ZはMode 3をそのまま中継する。

解除時はbit 4を下げ、停止付きの速度ゼロ指令を送る。非常停止を優先する。共通feedbackのCHECK_COUNTERは指令受理の反映であり、キャリブレーションの開始・完了を示さない。[キャリブレーションの担当](safety_stop.md#atlasの操舵初期化キャリブレーション)も参照。

### スケーリング

- 「float, range `R`」のフィールドは `convertFloatToTwoByte(value, R)` で 2 バイトにする。計算は `(uint16_t)(32767.f * (value / R) + 32767.f)` で、上位バイトが先。
  - range `32.767` の量子化幅は約 1 mm（1 mm/s）、range `M_PI` は約 0.0001 rad。
  - **丸めずに切り捨てる。** `roundf()` を足すと crane と 1 LSB ずれ、レイアウト検査テストで検出される。
  - 範囲外の値は ±range にクランプする。crane は `std::cout` に警告を出す。CM4側の診断表示と制御計算は[実装文書](https://github.com/ibis-ssl/robots/blob/main/doc/position_control.md)を参照する。
- `kick_power` と `dribble_power` は `value * 20` を 1 バイトに入れる。
- `latency_time_ms` と `elapsed_time_ms_since_last_vision` は素の `uint16_t`。crane は 65535 で飽和させてから入れる。

### ゼロ埋めはゼロ値にならない

range 付きの 2 バイトのフィールドをゼロ埋めすると、`0.0` ではなく **`-32.767`**（range `M_PI` なら `-π`）として復号される。`0.0` を符号化すると `0x7FFF` になるためである。

- `bytearray(64)` のままのテストパケットは、すべてのフィールドが `-32.767` になる。使わないフィールドも `0.0` を明示的に符号化して埋めること。
- byte 18..21 は素の `uint16` なので、ゼロ埋めすると正しく `0` になる。同じパケットに 2 種類の符号化が混在している点に注意する。
- テストでは FLAGS の bit0 を立てること。立て忘れるとロボットは動かない。
- CM4の位置制御は異常な目標・現在位置で停止する（[位置制御](https://github.com/ibis-ssl/robots/blob/main/doc/position_control.md)）。

## 各フィールドの使われ方

ここでは共通のフィールドに対する CM4 の処理と、Orion の G474 での利用方法を示す。Atlas 側の利用方法は機種別仕様で扱う。

- **`VISION_GLOBAL_*`**：遅延が大きく不安定なので、参照するときは注意する。旋回中は特に角度が当てにならない。G474 はこの値をオドメトリと融合して位置を推定する。CM4 は実機ではこの値を書き換えずに素通しする（CM4 の推定値を書き戻すと自己帰還になるため）。crane は Tracker の推定値を**外挿せずに**入れる。crane が内部で位置を外挿する場合も、その値をこのフィールドに入れない。Main が次項の補償時間で同じ遅延を補っているので、外挿した位置を送ると補償が二重になる。[経路](motion_control_packets.md#経路の意味)の頂点 0 も同じく外挿しない値とする。
- **`IS_VISION_AVAILABLE`**：見えていない状態が続いたら、暴走を防ぐためにロボット側でも走行出力を止める。一瞬見失うだけなら、ロボット側のオドメトリを使って安全を保ちつつ動ける。停止条件は [停止判定](safety_stop.md#g474-の走行停止条件) を参照。
- **`ACCELERATION_LIMIT`**：機体に期待する並進加速度の上限。機体側がこれより高い加速度を使うことは許される。Main内部の採用範囲と補正は[速度制御の実装](https://github.com/ibis-ssl/robots/blob/main/orion/main/doc/hw_control.md#加速度制限)で管理する。
- **`LINEAR_VELOCITY_LIMIT`**：G474 は使っていない。CM4 の位置制御器は出力速度の上限として使う（[次節](#linear_velocity_limit--0-の扱い)）。
- **`ANGULAR_VELOCITY_LIMIT`**：G474 は角度制御が作る目標角速度をこの値で制限する。ボールを保持していてゆっくり回りたいときに下げたり、不要に旋回させたくないときに 0 にしたりする。
- **`LATENCY_TIME_MS` / `ELAPSED_TIME_MS_SINCE_LAST_VISION`**：G474 は、受け取った座標から現在位置を推定する補償時間を `latency_time_ms + elapsed_time_ms_since_last_vision + ai_cmd_delta_time` として計算する（`odom.c` の `inntegOdomUpdate()`）。最後の項は、`check_counter` の変化を G474 が最後に検出してからの経過時間。前の 2 項は足し合わされるので、同じ遅延を二重に数えないよう、AI 側で基準時刻を揃える必要がある。`LATENCY_TIME_MS` は送った `VISION_GLOBAL_*` の観測の遅延を表し、プランナー内部の外挿によって意味を変えない。
  - Orion の位置制御（mode 4）では、CM4 が `check_counter` を採番し、最後に受けた指令の `VISION_GLOBAL_*` を周期的に送り直す。このとき CM4 は、指令を受けてからの経過時間を `ELAPSED_TIME_MS_SINCE_LAST_VISION` に足して G474 へ送る（65535 で止める）。`check_counter` が変わるたびに `ai_cmd_delta_time` が 0 に戻り、指令が CM4 に留まっていた時間が補償から抜けるため。CM4 の停止判定（500 ms 超）にも足した後の値を使い、G474 と判定をそろえる。
  - 指令の途絶（`CommandStale`）で CM4 が停止を送っている間は、足した値を `500 − LATENCY_TIME_MS − 20` ms で止める。G474 は、この値が 500 ms 以上だと Vision 途絶の警告を鳴らし、`latency_time_ms` と `ai_cmd_delta_time` を足して 500 ms を超えると機体の向きの Vision 補正をやめるため。crane が送った値が元から上限以上なら、変えずに送る。

### `LINEAR_VELOCITY_LIMIT = 0` の扱い

このフィールドの `0` は、上流と下流で意味が違う。

- crane の位置制御則と CM4 の `position_controller` は、`clampNorm` の仕様上 `0` を「停止」として扱う。
- framework の `ibis_protocol.h` は `0 means "no limit"` と定義している。simulator-cli は値が `> 0` のときだけ制限を適用する。

CM4 では上流（位置制御器）の解釈が先に効く。`linear_velocity_limit = 0` なら位置制御器が `r = 0` を出すので、このバイトを下流へ素通ししても結果は変わらない。これは意図した決定で、`position_controller` の単体テストで固定している。

## 制御モード

| 値 | 名前 | ARGS（24..31）の意味 | 送信元 → 受信先 |
|---|---|---|---|
| `3` | `POLAR_VELOCITY_TARGET_MODE` | `target_global_velocity_r`, `target_global_velocity_theta` | CM4 → Main / cm4_sim → simulator-cli / GUI_Qt → CM4 |
| `4` | `POSITION_TARGET_WITH_TERMINAL_VELOCITY_MODE` | `terminal_velocity_x`, `terminal_velocity_y` | crane → CM4 / crane → cm4_sim |

> **`CONTROL_MODE_ARGS` は union である。`CONTROL_MODE` を見ずに復号してはいけない。** mode 4 のパケットを mode 3 として復号すると、`terminal_velocity_x/y` が `r/theta` として読まれ、警告もなく暴走する。

CM4 は mode 4 を受け取って mode 3 に変換し、Main へ送る。Orion の G474 が実装しているのは mode 3 だけである。mode 4 を G474 へ素通ししてはいけない。

crane の ROS メッセージ（`crane_msgs/msg/RobotCommand.msg`）の制御モード番号は、ここに書いた値とは別物である。

### POLAR_VELOCITY_TARGET_MODE（3）

グローバル座標系の速度を、大きさと方向で指定する。

- `24..25`：`target_global_velocity_r`（range 32.767）。目標速度の大きさ [m/s]
- `26..27`：`target_global_velocity_theta`（range 32.767）。グローバル座標系での移動方向 [rad]
- `28..31`：未使用

### POSITION_TARGET_WITH_TERMINAL_VELOCITY_MODE（4）

- `24..25`：`terminal_velocity_x`（range 32.767）
- `26..27`：`terminal_velocity_y`（range 32.767）
- `28..31`：未使用

目標位置は mode_args ではなく固定フィールドの `TARGET_GLOBAL_POS_X/Y`（32..35）に入る。到達時の速度上限は `TERMINAL_VELOCITY`（36..37）に入る。

## CM4→Main パケット（72 バイト）

UARTでは以下のフレームを送る。[AtlasのSPI2](atlas_spi.md)では転送の先頭に同じフレームを置く。Orionの接続設定は [基板の対外仕様](../stm/orion_board_spec.md#cm4-との通信)を参照。

| byte | 内容 |
|---|---|
| `0` | ヘッダ `0xFE`（コマンドの `HEADER` を上書きしたもの） |
| `1..63` | `RobotCommandSerializedV2` の byte 1..63 |
| `64..70` | 未定義領域。CM4は毎フレーム0で初期化し、受信側は意味を持たせない |
| `71` | チェックサム：byte 0..70 の総和 `& 0xFF` |

- Orion の UART の送信時間と占有率は [UART 占有率](../stm/orion_uart_cm4.md#uart-占有率)を参照。
- ローカルカメラ値はCM4内で扱い、このUARTフレームには含めない。CM4内の受信処理は[カメラ実装](https://github.com/ibis-ssl/robots/blob/main/doc/camera.md)を参照。
- Orion では、byte 1..4 が `FWVR` または `FWUP` のフレームは、制御指令ではなくファームウェアのバージョン照会・更新要求として扱われる（[MCU ファームウェア更新](firmware_update.md)）。

## CHECK_COUNTER

- crane は `RobotCommands` メッセージ 1 通ごとに 1 回インクリメントし、その値を全ロボット共通で入れる。200 を超えると 0 に戻る（1..200、0 を巡回）。world model が更新されていない周期は進めない。
- G474 は **`check_counter` が変化し続けていること**で AI との接続が生きていると判定する（`ai_comm.c` の `checkConnect2AI()`）。タイムアウトの値は [停止判定](safety_stop.md#g474-の通信タイムアウト) を参照。
- 1 バイトなので値は周期的に一巡する。**ロスを検出するためのシーケンス番号としては使えない。**
- G474 は受け取った値をテレメトリの byte 3 でそのまま返す（[フィードバックパケット](feedback_packet.md#ヘッダ)）。

### 経路ごとの採番

| CM4 の経路 | `check_counter` | 送信のきっかけ |
|---|---|---|
| 素通し（mode ≠ 4、または `--passthrough`） | crane から届いた値をそのまま流す | crane の値が変化したとき |
| 位置制御（mode 4） | **CM4 が採番する**（送信ごとに 0..200 を巡回） | `--tx-rate-hz` の時間ゲート |

位置制御の経路では、CM4 が生きていれば crane が落ちていても `check_counter` は変化し続ける。したがって G474 の `connected_ai` は crane が生きていることを意味しない。crane が落ちたときは CM4 が停止を要求する（[停止判定](safety_stop.md)）。

## 拡張モードの適用範囲

[mode 5～8の配置](control_modes.md)を定義する。ボール基準制御の処理は[検討中](../proposals/control_modes.md)。現行のCM4が位置制御として処理するのはmode 4で、OrionMainへmode 3を生成する。未対応モードの拒否・安全停止は実装済みの保証ではない。
