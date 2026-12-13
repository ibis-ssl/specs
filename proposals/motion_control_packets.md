# 走行制御のパケット変更（設計案）

この文書は未実装の設計案を扱う。[走行制御の実測と改良](motion_control.md)で示した変更に必要な、層間のパケットの配置を定義する。現在の仕様は[制御パケット](../common/control_packet.md)、[位置制御設定](../common/config_packet.md)、[フィードバックパケット](../common/feedback_packet.md)、[安全停止](../common/safety_stop.md)、[Orion の CAN](../common/orion_can.md)を参照する。

配置と値はたたき台であり、実装と実機での確認を経て見直す。

## 変更の一覧

| 対象 | 変更 | 互換性 |
|---|---|---|
| 制御パケット（crane → CM4） | mode 4 の未使用領域に経路と送信連番を載せる | 65 バイトのまま。対応していない CM4 は現行どおり動く |
| 位置制御設定（crane → CM4） | version 3、32 バイト。横加速度の上限を足す | CM4 は version 2 と 3 の両方を受ける |
| CM4 診断パケット（CM4 → crane） | 新設、90 バイト | 新しいポートを使う。既存の受信側に影響しない |
| フィードバックパケット（Main → CM4 → crane） | Orion のバイト 19 を Main の状態にする | 128 バイトのまま。crane の復号を変える |
| 安全停止 | mode 4 で crane の指令が途絶えたときの動作を改める | CM4 の動作の変更 |
| CAN（Main ↔ BLDC） | 電圧差の上限の指定、駆動状態の報告を足す。電流を平均値にする | 新しい ID と、未使用だった ID を使う |

## 制御パケット：経路の拡張

対象は `CONTROL_MODE = 4` のパケットだけである。`RobotCommandSerializedV2` の byte 0..37 の配置と意味は変えない。

### FLAGS

| bit | 名前 | 意味 |
|---|---|---|
| `4` | `PATH_VALID` | 1 のとき、byte 38..63 を下の配置で読む。mode 4 以外では 0 にする |

bit 5..7 は未使用のままとする。

### byte 38..63 の配置

| offset | 名前 | 符号化 | 意味 |
|---|---|---|---|
| `38` | `PATH_HEADER` | ビット | bit 0..2：頂点の数 `n`（2〜4）。bit 3..7：経路の世代番号（0〜31） |
| `39..40` | `PATH_END_SPEED` | float, range `32.767` | 経路の終点を通過する速度の大きさ [m/s]。終点で止まるときは 0 |
| `41..42` | `PATH_VERTEX_0_X` | float, range `32.767` | 頂点 0 の X [m] |
| `43..44` | `PATH_VERTEX_0_Y` | float, range `32.767` | 頂点 0 の Y [m] |
| `45` | `PATH_VERTEX_0_TOLERANCE` | `uint8`、5 mm/LSB | 頂点 0 の許容誤差。頂点 0 では使わない |
| `46..50` | `PATH_VERTEX_1_*` | 頂点 0 と同じ | 頂点 1 |
| `51..55` | `PATH_VERTEX_2_*` | 頂点 0 と同じ | 頂点 2 |
| `56..60` | `PATH_VERTEX_3_*` | 頂点 0 と同じ | 頂点 3 |
| `61..62` | `TX_SEQUENCE` | uint16 生値（上位バイトが先） | 機体ごとの送信連番。データグラムを 1 つ送るたびに 1 増やし、65535 の次は 0 に戻す |
| `63` | — | — | 予約（0） |

- 2 バイトの座標と速度は、byte 0..37 と同じ `convertFloatToTwoByte(value, 32.767)` で符号化する。量子化幅は約 1 mm である。
- 使わない頂点の X と Y は `0.0` の符号化値（`0x7FFF`）、許容誤差は 0 で埋める。
- `TX_SEQUENCE` は `PATH_VALID` が 1 のパケットで常に有効とする。`CHECK_COUNTER` と違い、機体ごとに数える。

### 経路の意味

- 経路は頂点 0 から頂点 `n−1` までの折れ線である。
- **頂点 0 は始点**で、機体がすでに通過した頂点、または計画したときの機体の位置を入れる。機体は頂点 0 と頂点 1 を結ぶ区間の上か、それより先にいる。
- **頂点 `n−1` は終点**で、最終目標か、経路を 4 頂点で打ち切った点を入れる。打ち切った場合、`PATH_END_SPEED` にその点の計画上の通過速度を入れる。
- 途中の頂点（1 から `n−2`）の許容誤差は、折れ線の角をどれだけ内側へ切ってよいかを表す。0 はその頂点で止まることを意味する。
- 世代番号は、crane が経路を作り直したときに 1 増やし、31 の次は 0 に戻す。CM4 は制御に使わず、診断パケットへ写す。
- `TARGET_GLOBAL_POS_X/Y`、`CONTROL_MODE_ARGS`、`TERMINAL_VELOCITY` には、現行どおりサブゴールと通過速度を入れる。

### 送信側（crane）の規則

- 経路は毎周期すべて送る。変化したときだけ送る方式は使わない。
- 頂点 0 は、経路の刈り込みで通過済みと判定するまで同じ点を送り続ける。
- 連続する 2 頂点の距離は 1 cm 以上にする。
- 経路を作れない周期は `PATH_VALID` を 0 にする。

### 受信側（CM4）の規則

- `PATH_VALID` が 1 で次のすべてを満たすとき、経路を使う。満たさないときは現行どおりサブゴールへの位置制御を行い、診断パケットのフラグで知らせる。停止はしない。
  - `n` が 2〜4
  - 有効な頂点の X と Y の絶対値が 32 m 未満
  - 連続する 2 頂点の距離が 1 cm 以上
  - `PATH_END_SPEED` が 0 以上で、`LINEAR_VELOCITY_LIMIT` を超えない
- 機体の位置（feedback の `vision_based_position`）を折れ線へ射影し、最も近い区間を現在の区間とする。同じ距離なら後ろの区間を選ぶ。状態は持たない。
- 途中の頂点の通過速度は `sqrt(a_n · R)` を上限とする。`R = δ / (1/cos(φ/2) − 1)`、`φ` は頂点での進行方向の変化、`δ` は許容誤差、`a_n` は[位置制御設定](#位置制御設定version-3)の横加速度の上限である。
- 終点までの残りの経路長 `d` に対して、速度の上限 `sqrt(PATH_END_SPEED² + 2·deceleration·d)` を適用する。
- Main へ送る mode 3 のフレームでは、`PATH_VALID` と byte 38..63 を 0 にする。

### 既存の利用との関係

- CM4 の計時用の記録（`--timing-trace`）は、byte 38..41 が `"TPRB"` のとき byte 42 以降を連番として読む。`PATH_VALID` が 1 のパケットではこの読み方をせず、`TX_SEQUENCE` を使う。
- G474 と framework は byte 38..63 と FLAGS の bit 4 を読まない。CM4 が 0 にして送るので、Main と simulator-cli から見た配置は変わらない。
- `ACCELERATION_LIMIT` は機体の並進加速度の上限として扱う。Main は 3.0 m/s² への切り上げをやめる。配置は変えない。

## 位置制御設定：version 3

送信先とポートは現行と同じ `192.168.20.(100 + N):12350` である。

| byte | 内容 |
|---|---|
| 0..3 | magic `'O' 'C' '4' 'C'` |
| 4 | version（`3`） |
| 5 | robot_id（`0xFF` は全機に適用する値という意味） |
| 6..7 | 予約（0） |
| 8..11 | `position_gain`（kp）float32 little endian |
| 12..15 | `deceleration` float32 little endian |
| 16..19 | `position_tolerance` float32 little endian |
| 20..23 | `integral_gain`（ki）float32 little endian |
| 24..27 | `derivative_gain`（kd）float32 little endian |
| 28..31 | `lateral_acceleration`（`a_n`）float32 little endian |

| フィールド | 範囲 | 既定値 |
|---|---|---|
| `lateral_acceleration` | `0.1 <= v <= 10` [m/s²] | 2.0 |

- 他のフィールドの範囲は現行と同じである。
- CM4 は「version 2 かつ 28 バイト」と「version 3 かつ 32 バイト」の両方を受ける。それ以外は拒否する。version 2 を受けたときは `lateral_acceleration` を変えない。
- crane は CM4 が version 3 に対応してから version 3 を送る。CM4 を先に配れば、crane と同時に配る必要はない。
- 指令が途絶えたときの時間（100 ms、300 ms、1 s）はこのパケットに含めない。安全のための値を現地で変えられないようにする。

## CM4 診断パケット

CM4 の内部状態を crane と記録へ渡す。制御には使わない。[CM4 状態パケット](cm4_status_packet.md)は制御と監視のための安定した契約で、連番と時刻を持たない。診断パケットはそれとは別のポートで送り、配置を変えるときは `version` を上げる。

### 通信

- 送信先は `224.5.20.(100 + N):(50300 + N)`。ポート番号は仮である。
- 20 Hz で送る。加えて、`reason`、`flags`、実効の設定のいずれかが変わった周期にも送る。
- UDP のペイロードは 90 バイト固定。整数は little endian、浮動小数点は IEEE 754 binary32 の little endian。UDP チェックサムを有効にする。
- 受信側は、受信長が 90 バイトで `version` が 1 のものだけを復号する。機体番号はグループとポートで識別する。

### 配置

| byte | 項目 | 形式 | 意味 |
|---|---|---|---|
| 0 | `version` | `uint8` | 初版は 1 |
| 1 | `reason` | `uint8` | 位置制御の状態。[値](#reason-の値) |
| 2 | `flags` | ビット | [内容](#flags-の内容) |
| 3 | `control_mode` | `uint8` | crane から最後に採用した指令の `CONTROL_MODE` |
| 4..7 | `uptime_ms` | `uint32` | CM4 のプロセスが起動してからの時間 [ms]。単調に増える |
| 8..11 | `build_id` | `uint32` | CM4 のビルドのコミットハッシュの先頭 32 ビット |
| 12 | `command_check_counter` | `uint8` | 最後に採用した crane の指令の `CHECK_COUNTER` |
| 13 | `tx_check_counter` | `uint8` | CM4 が Main へ最後に送った `CHECK_COUNTER` |
| 14 | `feedback_check_counter` | `uint8` | Main が feedback の byte 3 で最後に返した値 |
| 15 | `path_header` | `uint8` | 最後に採用した指令の `PATH_HEADER`。経路がなければ 0 |
| 16..17 | `command_sequence` | `uint16` | 最後に採用した指令の `TX_SEQUENCE`。経路がなければ 0 |
| 18..19 | `command_age_ms` | `uint16` | 最後に指令を採用してからの時間。65535 で飽和 |
| 20..21 | `command_interval_max_ms` | `uint16` | 前回の定期送信以降の、指令の採用間隔の最大値 |
| 22..23 | `feedback_age_ms` | `uint16` | 最後に feedback を採用してからの時間。65535 で飽和 |
| 24..25 | `command_count` | `uint16` | 採用した指令の累計。65535 の次は 0 |
| 26..27 | `command_lost_count` | `uint16` | `TX_SEQUENCE` の飛びから数えた、届かなかった指令の累計 |
| 28..29 | `command_discard_count` | `uint16` | 長さや `CHECK_COUNTER` の不一致で採用しなかった指令の累計 |
| 30..31 | `feedback_discard_count` | `uint16` | 長さ、同期、CRC の不正で採用しなかった feedback の累計 |
| 32..33 | `config_apply_count` | `uint16` | 値が変わった設定の適用の累計 |
| 34..35 | `config_reject_count` | `uint16` | 拒否した設定の累計 |
| 36..39 | `output_velocity_r` | `float32` | Main へ送った mode 3 の速度の大きさ [m/s] |
| 40..43 | `output_velocity_theta` | `float32` | 同じく方向 [rad] |
| 44..47 | `position_x` | `float32` | 制御に使った機体の位置 X [m] |
| 48..51 | `position_y` | `float32` | 同 Y [m] |
| 52..55 | `target_x` | `float32` | 位置制御へ渡した目標点 X [m] |
| 56..59 | `target_y` | `float32` | 同 Y [m] |
| 60..63 | `target_speed` | `float32` | 位置制御へ渡した終端速度の大きさ [m/s] |
| 64..67 | `path_remaining` | `float32` | 経路の終点までの残りの長さ [m]。経路がなければ目標点までの距離 |
| 68..71 | `position_gain` | `float32` | 実効の kp |
| 72..75 | `integral_gain` | `float32` | 実効の ki |
| 76..79 | `derivative_gain` | `float32` | 実効の kd |
| 80..83 | `deceleration` | `float32` | 実効の deceleration |
| 84..87 | `position_tolerance` | `float32` | 実効の position_tolerance |
| 88..89 | `lateral_acceleration_x100` | `uint16` | 実効の `a_n` の 100 倍 |

累計の項目は起動時に 0 から始める。受信側は差分で使う。

### reason の値

| 値 | 名前 | 意味 |
|---|---|---|
| 0 | `Ok` | 制御則が速度を出した |
| 1 | `AtTarget` | 許容誤差内で、終端速度が 0 |
| 2 | `StopEmergency` | crane が `STOP_EMERGENCY` を立てた |
| 3 | `CommandStale` | crane の指令が 1 s 以上途絶えた |
| 4 | `FeedbackStale` | Main の feedback が途絶えた |
| 5 | `VisionUnavailable` | crane が機体を見失っている |
| 6 | `VisionStale` | crane が機体を最後に捉えてから 500 ms を超えた |
| 7 | `InvalidCommand` | 目標位置か現在位置がありえない値 |
| 8 | `CommandHold` | 指令が途絶え、受け取り済みの経路を減速しながら走っている |
| 9 | `CommandBrake` | 指令が途絶え、速度 0 を指令して制動している |

0〜7 は現行の `PositionControllerReason` と同じ順である。

### flags の内容

| bit | 名前 | 意味 |
|---|---|---|
| 0 | `stop_emergency_out` | Main へ `STOP_EMERGENCY` を立てて送っている |
| 1 | `path_active` | 経路を使って制御している |
| 2 | `path_rejected` | `PATH_VALID` が 1 だったが、検査で経路を使わなかった |
| 3 | `feedforward_rejected` | 終端速度が未設定の値だったので 0 とみなした |
| 4 | `corner_limited` | 角の通過速度の上限が効いている |
| 5 | `passthrough` | mode 4 以外を素通ししている |
| 6..7 | — | 予約（0） |

## フィードバックパケット：Main の状態

128 バイトの配置は変えない。Orion では 0 を送っていた byte 19 に、Main の状態を載せる。

| バイト | 項目 | 形式 |
|---|---|---|
| `19` | Orion：`main_status`。4WS：`ball_detection_extra` | 1 バイト |

| bit | 名前 | 意味 |
|---|---|---|
| 0 | `stop_flag` | `sys->stop_flag` が立っている |
| 1 | `stop_emergency` | 受けた指令の `STOP_EMERGENCY` が立っている |
| 2 | `vision_unavailable` | 受けた指令の `IS_VISION_AVAILABLE` が 0 |
| 3 | `vision_stale` | `elapsed_time_ms_since_last_vision` が 500 ms を超えている |
| 4 | `ai_disconnected` | `connected_ai` が偽 |
| 5 | `output_saturated` | 前回の送信以降、いずれかの車輪で目標回転数が上限に当たった |
| 6 | `slip_detected` | 前回の送信以降、滑りを判定して加速を絞った |
| 7 | — | 予約（0） |

- bit 0〜3 は[安全停止](../common/safety_stop.md#g474-の走行停止条件)の走行停止条件に対応する。いずれかが 1 のとき、Main は 4 輪の出力を 0 にしている。
- crane は、受信した UDP の同期バイト（Orion は `0xAB 0xEA`、4WS は `0xAB 0xEB`）で機体の種類を見分け、Orion のときだけ byte 19 を `main_status` として復号する。
- 4WS で同じ状態を載せるかは未決である。

## 安全停止：指令が途絶えたとき

mode 4 の位置制御中に crane の指令が途絶えたときの、CM4 の動作を改める。

| 最後に指令を採用してからの時間 | CM4 の動作 | `reason` | Main への `STOP_EMERGENCY` |
|---|---|---|---|
| 100 ms 以下 | 最後の指令で制御する（現行どおり） | `Ok` または `AtTarget` | 0 |
| 100 ms を超え 300 ms 以下 | 最後に受けた経路に沿って走る。速度の上限を、途絶えた時点の速度から `deceleration` で下げる。終点で止まる | `CommandHold` | 0 |
| 300 ms を超え 1 s 以下 | mode 3 で速度 0 を指令する。Main が加速度上限の範囲で減速する | `CommandBrake` | 0 |
| 1 s を超える | 速度 0 と `STOP_EMERGENCY` を送る（現行の `CommandStale` と同じ） | `CommandStale` | 1 |

- 最後の指令に経路がなかったときは、100 ms を超えた時点で `CommandBrake` に入る。
- `CommandHold` と `CommandBrake` の間は、`KICK_POWER`、`DRIBBLE_POWER`、`ENABLE_CHIP` を落とす。
- `StopEmergency`、`FeedbackStale`、`VisionUnavailable`、`VisionStale`、`InvalidCommand` の判定と動作は変えない。これらは指令の途絶より先に判定する。
- 途絶の間は crane の `elapsed_time_ms_since_last_vision` が更新されない。CM4 は最後の値に途絶の時間を足して `VisionStale` を判定する。
- 100 ms、300 ms、1 s は定数とし、起動時の引数と設定パケットで変えられないようにする。

現行では 100 ms で駆動を切り、機体は惰走する。この案では最長 1 s の間、機体が駆動された状態で動く。採用の前に、試合のルールと安全の面から確認する。

## CAN：Main と BLDC

フレームは Classic CAN、Standard ID、8 バイトで、float は IEEE 754 binary32 の little endian である。

### 電圧差の上限の指定（Main → BLDC）

[Orion の CAN](../common/orion_can.md)でモータパラメータに割り当て済みの ID を使う。現行の BLDC のファームウェアはこの ID を処理していない。

| ID | 対象 | byte 配置 |
|---|---|---|
| 0x300 | Front Right モータ | byte 0＝パラメータ ID、byte 1..4＝float 値、byte 5..7＝0 |
| 0x301 | Back Right モータ | 同上 |
| 0x302 | Back Left モータ | 同上 |
| 0x303 | Front Left モータ | 同上 |

| パラメータ ID | 名前 | 値 |
|---|---|---|
| 1 | `diff_voltage_limit` | 逆起電力の推定に対する電圧差の上限 [V]。`0.5 <= v <= 既定値` |

- 既定値は BLDC が起動時に決める値（現状 4.0 V または 6.0 V）である。範囲外の値と未定義のパラメータ ID は無視する。
- BLDC は最後に受けた値を 200 ms 保持し、それを過ぎたら既定値へ戻す。
- Main は 50 Hz で送る。滑りを判定していない間は既定値以上の値を送らず、送信そのものを止めてよい。

### 駆動状態の報告（BLDC → Main）

| ID | 対象 | byte 配置 |
|---|---|---|
| 0x250 | Front Right モータ | byte 0..3＝出力電圧 float [V]、byte 4＝状態、byte 5..7＝0 |
| 0x251 | Back Right モータ | 同上 |
| 0x252 | Back Left モータ | 同上 |
| 0x253 | Front Left モータ | 同上 |

| 状態の bit | 意味 |
|---|---|
| 0 | 前回の送信以降、電圧差の上限に当たった |
| 1 | 前回の送信以降、出力電圧が電池電圧の半分で飽和した |
| 2..7 | 予約（0） |

送信の周期は 20 ms とする。出力電圧は送信時点の指令値（`Uq`）である。

### 電流の報告

0x230〜0x233 の配置は変えない。値を、瞬時の 1 サンプルから、前回の送信以降の平均値に改める。

## 配る順序

1. CM4：診断パケットの送信、設定 version 3 の受信、経路の拡張の受信。`PATH_VALID` が 0 の指令では現行と同じ動作をする。
2. crane：診断パケットの受信と記録。設定 version 3 の送信。
3. Main と BLDC：byte 19 の `main_status`、CAN の追加。crane の復号を合わせる。
4. crane：経路の送信（`PATH_VALID` を 1 にする）。
5. CM4：指令が途絶えたときの動作の変更。経路の追従を実機で確かめた後に行う。

## 未決事項

- 頂点を 4 点（始点と、その先の 3 点）とするか、`TX_SEQUENCE` をやめて 5 点にするか。
- 診断パケットのポート番号と送信の周期。Wi-Fi のマルチキャストの負荷を測って決める。
- byte 19 を Orion だけの意味にするか、4WS でも同じ状態を載せるか。
- `diff_voltage_limit` の下限と、BLDC が既定値へ戻すまでの時間。
- 途絶時の 300 ms と 1 s。
- 経路を使うときに、`TARGET_GLOBAL_POS` と通過速度（サブゴール）を送り続けるか。
