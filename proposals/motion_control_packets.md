# 走行制御のパケット変更（設計案）

この文書は未実装の設計案を扱う。[走行制御の実測と改良](motion_control.md)で示した変更に必要な、層間のパケットの配置を定義する。現在の仕様は[制御パケット](../common/control_packet.md)、[位置制御設定](../common/config_packet.md)、[フィードバックパケット](../common/feedback_packet.md)、[Orion の CAN](../common/orion_can.md)を参照する。

配置と値はたたき台であり、実装と実機での確認を経て見直す。指令が途絶えたときの動作は、安全停止の変更になるので別の設計案で扱う。

## 変更の一覧

| 対象 | 変更 | 互換性 |
|---|---|---|
| 制御パケット（crane → CM4） | 機体ごとの送信連番を載せる。mode 4 では経路も載せる | 65 バイトのまま。対応していない CM4 は現行どおり動く |
| 位置制御設定（crane → CM4） | version 3、40 バイト。経路の追従に使う値を足す | CM4 は version 2 と 3 の両方を受ける |
| CM4 診断パケット（CM4 → crane） | 新設、100 バイト | 新しいポートを使う。既存の受信側に影響しない |
| フィードバックパケット（Main → CM4 → crane） | Orion の byte 19 を Main の状態にする | 128 バイトのまま。crane とツールの復号を変える |
| CAN（Main ↔ BLDC） | 電流をローパス後の値にする。滑りの抑制を入れる場合に、電圧差の上限の指定と駆動状態の報告を足す | 新しい ID と、未使用だった ID を使う |

## 制御パケット

`RobotCommandSerializedV2` の byte 0..37 の配置と意味は変えない。以下の byte 番号は、[制御パケット](../common/control_packet.md)と同じく 64 バイトの指令本体の中の番号である。UDP のペイロードでは 1 を足す。

現行の仕様は、byte 38..63 を未使用とし、「ゼロとは限らない。受信側は予約領域がゼロであることを前提にしない」と定めている。この案は、現行の仕様で未使用（常に 0）の `FLAGS` の bit 6 と bit 7 を有効フラグにして、この領域を使う。bit 4（`STEER_INIT`）と bit 5（`PAD_POLAR`）は Atlas が使っているので避ける。フラグが 0 のパケットでは、受信側はこの領域を読まない。

現行の CM4、Orion の Main（G474）、framework（simulator-cli）は、`FLAGS` の bit 0・1・3 だけを読み、byte 38..63 を制御に使わない（コードで確認）。CM4 の指令の全ゼロ判定だけが、この領域を見る。Atlas の Main が bit 6・7 と byte 38..63 をどう扱うかは確かめていない。

### FLAGS

| bit | 名前 | 意味 |
|---|---|---|
| `6` | `PATH_VALID` | 1 のとき、byte 38..60 を経路として読む。`CONTROL_MODE` が 4 のときだけ 1 にできる |
| `7` | `SEQUENCE_VALID` | 1 のとき、byte 61..62 を送信連番として読む。どの `CONTROL_MODE` でも 1 にできる |

bit 0..5 の意味は変えない。

### byte 38..63 の配置

| offset | 名前 | 符号化 | 意味 |
|---|---|---|---|
| `38` | `PATH_HEADER` | ビット | bit 0..2：頂点の数 `n`。有効な値は 2〜4。bit 3..7：経路の世代番号（0〜31） |
| `39..40` | `PATH_END_SPEED` | float, range `32.767` | 経路の終点を通過する速度の大きさ [m/s]。向きは最後の区間の進行方向。終点で止まるときは 0 |
| `41..42` | `PATH_VERTEX_0_X` | float, range `32.767` | 頂点 0 の X [m] |
| `43..44` | `PATH_VERTEX_0_Y` | float, range `32.767` | 頂点 0 の Y [m] |
| `45` | `PATH_VERTEX_0_TOLERANCE` | `uint8`、5 mm/LSB | 頂点 0 の許容誤差。頂点 0 と終点では使わない |
| `46..50` | `PATH_VERTEX_1_*` | 頂点 0 と同じ | 頂点 1 |
| `51..55` | `PATH_VERTEX_2_*` | 頂点 0 と同じ | 頂点 2 |
| `56..60` | `PATH_VERTEX_3_*` | 頂点 0 と同じ | 頂点 3 |
| `61..62` | `TX_SEQUENCE` | uint16 生値（上位バイトが先） | 機体ごとの送信連番 |
| `63` | — | — | 予約（0） |

- 2 バイトの座標と速度は、byte 0..37 と同じ `convertFloatToTwoByte(value, 32.767)` で符号化する。量子化の幅は約 1 mm である。
- 使わない頂点の X と Y は `0.0` の符号化値（`0x7FFF`）、許容誤差は 0 で埋める。
- 経路の配置は crane の送信処理と CM4 の専用の関数に閉じ、4 者で共有する `RobotCommandV2` の構造体には足さない。

### 送信連番

- crane は、ある機体へデータグラムを 1 つ送るたびに、その機体の連番を 1 増やす。65535 の次は 0 に戻す。`CHECK_COUNTER` と違い、機体ごとに数える。
- crane は、連番を載せたパケットで `SEQUENCE_VALID` を 1 にする。経路の有無とは独立である。Atlas の操舵初期校正（`STEER_INIT`）と手動操作（`PAD_POLAR`）の指令は `FLAGS` のビットを限定しているので、`SEQUENCE_VALID` を 0 のままにする。
- CM4 は、長さと `CHECK_COUNTER` の検査を通ったすべてのデータグラムについて、基準の連番との差（16 ビットの剰余）を見る。全ゼロの指令の判定より前に行う。
  - 差が 1〜1000 のとき、`差 − 1` を欠落の数に足し、基準をその連番に進める。
  - 差が 0 または 64536 以上（1000 個以内の後戻り）のとき、重複か順序の入れ替わりとして数えない。基準は変えない。
  - それ以外のときは、crane の再起動とみなして基準を取り直す。数えない。
  - `SEQUENCE_VALID` が 1 の最初のパケットと、`SEQUENCE_VALID` が 0 のパケットの次のパケットも、基準を取り直すだけで数えない。
- CM4 の計時用の記録（`--timing-trace`）は、mode 3 のパケットの byte 38..41 が `"TPRB"` のとき byte 42..45 を連番として読む。この読み方は変えない。byte 61..62 とは重ならない。

### 経路の意味

- 経路は頂点 0 から頂点 `n−1` までの折れ線である。
- **頂点 0 は始点**で、crane がその周期の計画に使った機体の位置（外挿しない値）を入れる。機体は頂点 0 と頂点 1 を結ぶ区間の上か、それより先にいる。
- **頂点 `n−1` は終点**で、最終目標か、経路を 4 頂点で打ち切った点を入れる。打ち切った場合、`PATH_END_SPEED` にその点の計画上の通過速度を入れる。
- 途中の頂点（1 から `n−2`）の許容誤差は、折れ線の角をどれだけ内側へ切ってよいかを表す。0 はその頂点で止まることを意味する。
- 世代番号は、crane が経路を全再計画したときに 1 増やし、31 の次は 0 に戻す。CM4 は制御に使わず、診断パケットへ写す。
- `TARGET_GLOBAL_POS_X/Y`、`CONTROL_MODE_ARGS`、`TERMINAL_VELOCITY` には、現行どおりサブゴールと通過速度を入れる。対応していない CM4 と、経路の検査に失敗した CM4 がこれを使う。

### 送信側（crane）の規則

- 経路は毎周期すべて送る。変化したときだけ送る方式は使わない。
- 連続する 2 頂点の距離は 5 cm 以上にする。短い区間は隣の区間へまとめる。
- 経路を 4 頂点で打ち切るときは、打ち切った点を直前の頂点から 0.3 m 以上離す。経路の頂点がそれより近い場合は、その頂点で打ち切る。
- 経路を作れない周期と、mode 4 以外の指令では、`PATH_VALID` を 0 にする。

### 受信側（CM4）の規則

`CONTROL_MODE` が 4 で、`PATH_VALID` が 1 で、次のすべてを満たすとき、経路を使う。満たさないときは現行どおりサブゴールへの位置制御を行い、診断パケットのフラグで知らせる。停止はしない。

- `n` が 2〜4
- 有効な頂点の X と Y の絶対値が 32 m 未満
- 連続する 2 頂点の距離が 5 cm 以上
- `PATH_END_SPEED` が 0 以上で、`LINEAR_VELOCITY_LIMIT` を超えない
- 機体の位置から折れ線までの距離が 0.5 m 以下

`CONTROL_MODE` が 4 以外で `PATH_VALID` が 1 のパケットは、経路を読まずに現行どおり扱う。

経路を使うとき、CM4 は次の順で `position_controller` への入力を決める。`position_controller` の制御則は変えない。

1. **現在の区間**：機体の位置（feedback の `vision_based_position`）を折れ線へ射影し、最も近い区間を現在の区間とする。距離の差が 2 cm 以内の区間が複数あるときは、経路の順で後ろの区間を選ぶ。機体が頂点 0 より手前にあるときは、頂点 0 を射影した点とする。ただし、現在の区間の終わりの頂点 `i` と機体の距離が `max(δ_i, position_tolerance)` 以内のときは、その頂点を通過したものとして、次の区間を現在の区間とする。
2. **頂点の速度の上限**：途中の頂点 `i` の通過速度の上限を `v_i = sqrt(a_n · R_i)` とする。
   - `R_i = min( δ·cos(φ/2) / (1 − cos(φ/2)), L / (2·tan(φ/2)) )`
   - `φ` は頂点での進行方向の変化、`δ` は許容誤差、`L` は隣り合う 2 つの区間の短いほうの長さ、`a_n` は横加速度の上限である。
   - `φ` が 1° 未満のときは上限を設けない。`δ` が 0 のとき、または `φ` が 170° を超えるときは `v_i = 0` とする。
   - 終点の `v_i` は `PATH_END_SPEED` とする。
3. **速度の上限**：射影した点より先にある各頂点と終点について、`sqrt(v_i² + 2 · path_deceleration · d_i)` を求める。`d_i` は射影した点からその点までの経路に沿った長さである。これらと `LINEAR_VELOCITY_LIMIT` の最小値を、速度の上限とする。
4. **目標点**：射影した点から経路に沿って `lookahead_distance` だけ先の点とする。ただし、現在の区間の終わりの頂点を越えない。
5. **通過速度**：目標点での 3 と同じ式の値（`d_i` を目標点から測る）を大きさとし、現在の区間の進行方向を向きとする。目標点が頂点 `i` のときは `v_i` になる。

`position_controller` への入力は次のとおりにする。ほかの入力は、受けた指令の値をそのまま使う。

| 入力 | 値 |
|---|---|
| 目標位置 | 4 の目標点 |
| `terminal_velocity_xy` | 5 の通過速度のベクトル |
| `terminal_velocity` | 5 の通過速度の大きさ |
| `linear_velocity_limit` | 3 の速度の上限 |

補足は次のとおりである。

- 2 の第 1 項は、頂点から `δ` だけ内側を通る円弧の半径である。第 2 項は、その円弧が隣の区間の半分に収まる条件である。角が連続する経路では第 2 項が効く。半径 0.26 m の円を 12 角形で近似した経路（辺 0.135 m、`φ` = 30°）では、`R` = 0.25 m、`a_n` = 1.3 m/s² で `v` = 0.57 m/s になる。
- 3 は、頂点の手前から減速させるための上限である。目標点より先の頂点だけを見る方法では、機体が頂点に近づいたときにその頂点の上限が外れる。
- 4 で目標点を頂点の手前に止めるのは、角の内側への切り込みを `δ` 以内に抑えるためである。CM4 は障害物を知らないので、頂点を越えた先を目標にすると、折れ線の内側にある障害物へ近づく。crane の現行のサブゴールの選択は、先読みした点まで通れるかを障害物と照らして決めている。
- `path_deceleration` は crane の計画減速度に当たり、CM4 の `deceleration` とは別の値である。直線の経路では、4 と 5 は crane の現行のサブゴールと通過速度の計算と同じ値になる。
- crane の現行の計算と違う点は、頂点ごとの速度の上限があること、目標点が頂点を越えないこと、通過速度の向きを区間の進行方向にそろえることである。
- この手順は、シミュレーションと実機で確かめていない。頂点を通る速度と内側への切り込みを、`cm4_sim` で角のある経路を走らせて確かめてから実装に入る。
- CM4 は Main へ送るフレームで、`FLAGS` の bit 6・7 を 0 にする。0 にしたフラグに対応する領域（`PATH_VALID` なら byte 38..60、`SEQUENCE_VALID` なら byte 61..62）も 0 にする。フラグが立っていないパケットの byte 38..63 は変えない。Atlas の Main がこれらのビットをどう扱うかを確かめていないためである。
- 提案中の [mode 5〜8](control_modes.md) は byte 38..63 を予約としている。採用するときは、byte 61..62 を送信連番として除く。mode 8 で CM4 が mode 4 相当の指令を作る場合、経路は使わない。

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
| 32..35 | `path_deceleration` float32 little endian |
| 36..39 | `lookahead_distance` float32 little endian |

| フィールド | 範囲 | 既定値 |
|---|---|---|
| `lateral_acceleration` | `0.1 <= v <= 10` [m/s²] | 1.3 |
| `path_deceleration` | `0.1 <= v <= 20` [m/s²] | 1.2 |
| `lookahead_distance` | `0.05 <= v <= 1.0` [m] | 0.3 |

- 他のフィールドの範囲は現行と同じである。
- `lateral_acceleration` の既定値は、横方向の加速度の実測（1.55〜1.83 m/s²）の約 0.8 倍である。
- CM4 は「version 2 かつ 28 バイト」と「version 3 かつ 40 バイト」の両方を受ける。それ以外は拒否する。version 2 を受けたときは、足した 3 つの値を変えない。
- crane は 1 つの version を全機へ送る。version 3 を送り始めるのは、全機の CM4 と `cm4_sim` のイメージが version 3 に対応してからにする。対応していない CM4 は version 3 のパケットを丸ごと拒否し、既定のゲインのまま走る。

## CM4 診断パケット

CM4 の内部状態を crane と記録へ渡す。制御には使わない。[CM4 状態パケット](cm4_status_packet.md)は制御と監視のための安定した契約で、連番と時刻を持たない。診断パケットはそれとは別のポートで送り、配置を変えるときは `version` を上げる。

### 通信

- 送信先は `224.5.20.(100 + N):(50300 + N)`。既存の `50100 + N`（feedback）、`50200 + N`（CM4 状態パケットの案）と重ならない。ポート番号は仮である。
- 20 Hz で送る。加えて、`reason` か実効の設定が変わった周期にも送る。変化による送信は、前回の送信から 20 ms 以上空ける。
- UDP のペイロードは 100 バイト固定。整数は little endian、浮動小数点は IEEE 754 binary32 の little endian。UDP チェックサムを有効にする。
- 受信側は、受信長が 100 バイトで `version` が 1 のものだけを復号する。機体番号はグループとポートで識別する。
- `cm4_sim` は機体ごとに同じパケットを送る。

### 配置

| byte | 項目 | 形式 | 意味 |
|---|---|---|---|
| 0 | `version` | `uint8` | 初版は 1 |
| 1 | `reason` | `uint8` | 位置制御の状態。[値](#reason-の値)。位置制御をしていない間は 0 |
| 2 | `flags` | ビット | [内容](#flags-の内容) |
| 3 | `control_mode` | `uint8` | crane から最後に採用した指令の `CONTROL_MODE` |
| 4..7 | `uptime_ms` | `uint32` | CM4 のプロセスが起動してからの時間 [ms]。単調に増える時計で測る |
| 8..11 | `build_id` | 4 バイト | CM4 のビルドのコミットハッシュの先頭 4 バイトを、そのままの順で入れる |
| 12 | `command_check_counter` | `uint8` | 最後に採用した crane の指令の `CHECK_COUNTER` |
| 13 | `tx_check_counter` | `uint8` | CM4 が Main へ最後に送った `CHECK_COUNTER` |
| 14 | `feedback_check_counter` | `uint8` | Main が feedback の byte 3 で最後に返した値 |
| 15 | `path_header` | `uint8` | 最後に採用した指令の `PATH_HEADER`。`PATH_VALID` が 0 なら 0 |
| 16..17 | `command_sequence` | `uint16` | 最後に採用した指令の `TX_SEQUENCE`。`SEQUENCE_VALID` が 0 なら 0 |
| 18..19 | `command_age_ms` | `uint16` | 最後に指令を採用してからの時間。65535 で飽和 |
| 20..21 | `command_interval_max_ms` | `uint16` | 前回の 20 Hz の送信以降の、指令の採用間隔の最大値 |
| 22..23 | `feedback_age_ms` | `uint16` | 最後に feedback を採用してからの時間。65535 で飽和 |
| 24..25 | `command_count` | `uint16` | 長さと `CHECK_COUNTER` の検査を通った指令の累計。全ゼロの指令は数えない |
| 26..27 | `command_lost_count` | `uint16` | [送信連番](#送信連番)の規則で数えた、届かなかった指令の累計 |
| 28..29 | `command_discard_count` | `uint16` | 長さか `CHECK_COUNTER` の不一致で採用しなかった指令の累計。全ゼロの指令は数えない |
| 30..31 | `feedback_discard_count` | `uint16` | 長さ、同期、CRC、位置の値の不正で採用しなかった feedback の累計 |
| 32..33 | `config_accept_count` | `uint16` | 受理した設定パケットの累計。同じ値の再送も数える |
| 34..35 | `config_reject_count` | `uint16` | 拒否した設定パケットの累計 |
| 36..39 | `output_velocity_r` | `float32` | Main へ送った mode 3 の速度の大きさ [m/s] |
| 40..43 | `output_velocity_theta` | `float32` | 同じく方向 [rad] |
| 44..47 | `position_x` | `float32` | 制御に使った機体の位置 X [m]。feedback の `vision_based_position` |
| 48..51 | `position_y` | `float32` | 同 Y [m] |
| 52..55 | `target_x` | `float32` | `position_controller` へ渡した目標点 X [m] |
| 56..59 | `target_y` | `float32` | 同 Y [m] |
| 60..63 | `target_speed` | `float32` | `position_controller` へ渡した通過速度の大きさ [m/s] |
| 64..67 | `path_remaining` | `float32` | 射影した点から経路の終点までの長さ [m]。経路を使っていなければ目標点までの距離 |
| 68..71 | `position_gain` | `float32` | 実効の kp |
| 72..75 | `integral_gain` | `float32` | 実効の ki |
| 76..79 | `derivative_gain` | `float32` | 実効の kd |
| 80..83 | `deceleration` | `float32` | 実効の deceleration |
| 84..87 | `position_tolerance` | `float32` | 実効の position_tolerance |
| 88..91 | `lateral_acceleration` | `float32` | 実効の lateral_acceleration |
| 92..95 | `path_deceleration` | `float32` | 実効の path_deceleration |
| 96..99 | `lookahead_distance` | `float32` | 実効の lookahead_distance |

- 累計の項目は起動時に 0 から始め、65535 の次は 0 に戻す。受信側は 16 ビットの剰余の差で使い、`uptime_ms` が減ったら基準を取り直す。
- `cm4_sim` は 1 つのプロセスで複数の機体を扱う。設定の累計は機体ごとに持つ。

### reason の値

| 値 | 名前 | 意味 |
|---|---|---|
| 0 | `Ok` | 制御則が速度を出した |
| 1 | `AtTarget` | 許容誤差内で、通過速度が 0 |
| 2 | `StopEmergency` | crane が `STOP_EMERGENCY` を立てた |
| 3 | `CommandStale` | crane の指令が途絶えた |
| 4 | `FeedbackStale` | Main の feedback が途絶えた |
| 5 | `VisionUnavailable` | crane が機体を見失っている |
| 6 | `VisionStale` | crane が機体を最後に捉えてから 500 ms を超えた |
| 7 | `InvalidCommand` | 目標位置か現在位置がありえない値 |

現行の `PositionControllerReason` と同じ順である。値を足すときは末尾に足す。指令が途絶えたときの動作を変える別の設計案は、8 を足す。

### flags の内容

| bit | 名前 | 意味 |
|---|---|---|
| 0 | `stop_emergency_out` | Main へ `STOP_EMERGENCY` を立てて送っている |
| 1 | `path_active` | 経路を使って制御している |
| 2 | `path_rejected` | `PATH_VALID` が 1 だったが、検査で経路を使わなかった |
| 3 | `feedforward_rejected` | 通過速度が未設定の値だったので 0 とみなした |
| 4 | `corner_limited` | 頂点の速度の上限が通過速度を決めている |
| 5 | `passthrough` | 位置制御をせず、指令を素通ししている（mode 4 以外、または `--passthrough`） |
| 6 | `build_dirty` | コミットされていない変更を含むビルドである |
| 7 | — | 予約（0） |

## フィードバックパケット：Main の状態

128 バイトの配置は変えない。前提は、CRC-8 つきの新しい配置（`G474_Orion_main` の `feat/feedback-crc8`）を main へ取り込んだ後の Main である。Orion では 0 を送っている byte 19 に、Main の状態を載せる。

| byte | 項目 | 形式 |
|---|---|---|
| `19` | Orion：`main_status`。4WS：`ball_detection_extra` | 1 バイト |

| bit | 名前 | 意味 |
|---|---|---|
| 0 | `stop_flag` | `sys->stop_flag` が立っている |
| 1 | `stop_emergency` | 受けた指令の `STOP_EMERGENCY` が立っている |
| 2 | `vision_unavailable` | 受けた指令の `IS_VISION_AVAILABLE` が 0 |
| 3 | `vision_stale` | `elapsed_time_ms_since_last_vision` が 500 ms を超えている |
| 4 | `ai_disconnected` | `connected_ai` が偽 |
| 5 | `output_saturated` | 前回の feedback の送信以降、いずれかの車輪で目標回転数が上限に当たった |
| 6 | — | 予約（0）。滑りの判定を入れる場合に使う |
| 7 | — | 予約（0） |

- bit 0〜3 は[安全停止](../common/safety_stop.md#g474-の走行停止条件)の走行停止条件に対応する。AI 制御のモードでいずれかが 1 のとき、Main は 4 輪の目標回転数を 0 にしている。
- AI との接続が切れると、Main は内部の指令を `STOP_EMERGENCY` あり・Vision 無効に書き換える。このとき bit 1・2・4 が同時に立つ。
- デバッグ用のモードとエラーのモードでも出力は 0 になるが、このバイトには出ない。
- crane は複数の feedback を 1 つにまとめて publish する。bit 5 は、まとめる区間の論理和を取る。
- crane は現在 Orion の feedback（同期 `0xAB 0xEA`）だけを受ける。crane、`crane_packet_forge`、ホスト側のツールは、byte 19 を `ball_detection_extra` として復号しているので、合わせて直す。
- crane が 4WS の feedback を受けるようにするときに、機体の種類の見分け方を決める。[CM4 状態パケット](cm4_status_packet.md)の `machine_type` が候補である。

## CAN：Main と BLDC

フレームは Classic CAN、Standard ID、8 バイトで、float は IEEE 754 binary32 の little endian である。

### 電流の報告

0x230〜0x233 の配置は変えない。値を、瞬時の 1 サンプルから、BLDC が内部で持つローパス後の値（`getCurrentMotorAverage()`）に改める。送信の周期（約 100 ms）は変えない。Main はこの値を feedback への転記とログにだけ使っており、保護には使っていない。crane の表示への影響を、変更の前に確かめる。

### 滑りの抑制を入れる場合の追加

以下は、機体の同定の結果、滑りの抑制を入れると決めた場合の案である。

ID とバス、車輪の対応は、目標回転数（0x100〜0x103）と同じにする。BLDC 基板 1 枚が 2 輪を受け持ち、基板番号 `b`（0 または 1）の基板が `基底 ID + 2b` と `基底 ID + 2b + 1` を使う。

| 車輪 | バス | 目標回転数 | 電圧差の上限の指定 | 駆動状態の報告 |
|---|---|---|---|---|
| Front Right | FDCAN1 | 0x100 | 0x300 | 0x250 |
| Back Right | FDCAN1 | 0x101 | 0x301 | 0x251 |
| Back Left | FDCAN2 | 0x102 | 0x302 | 0x252 |
| Front Left | FDCAN2 | 0x103 | 0x303 | 0x253 |

#### 電圧差の上限の指定（Main → BLDC）

[Orion の CAN](../common/orion_can.md)でモータパラメータに割り当て済みの ID と形式を使う。Main には送信の関数（`actuator_motor_param()`）があるが、呼び出していない。BLDC の main（2026-08-24 時点）はこの ID を受信していない。

| byte | 内容 |
|---|---|
| 0 | パラメータ ID |
| 1..4 | float 値 |
| 5..7 | 0 |

| パラメータ ID | 名前 | 値 |
|---|---|---|
| 1 | `drive_voltage_diff_limit` | 加速側の電圧差の上限 [V] |

- 上限は加速側にだけ適用する。制動側の上限は BLDC の既定値（現状 4.0 V または 6.0 V）のまま変えない。加速側と制動側は、出力電圧 `out_v` と逆起電力の推定 `eff` から次のように決める。
  - `|eff|` が 0.3 V 未満のときは、どちらの向きも加速側とする。
  - `eff` と `out_v` が同じ符号で `|out_v| > |eff|` のときは、加速側とする。
  - それ以外は制動側とする。
- BLDC は、0.5 V 未満の値を 0.5 V、既定値を超える値を既定値として扱う。Main は既定値を知らなくてよく、大きい値を送れば絞りを解除できる。未定義のパラメータ ID は無視する。
- BLDC は最後に受けた値を 200 ms 保持し、それを過ぎたら既定値へ戻す。
- Main は滑りを抑えている間だけ 50 Hz で送る。
- BLDC の受信フィルタは ID の一覧の方式で、8 枠のうち空きは 1 つである。基板 1 枚が 2 つの ID を受けるので、フィルタの追加が要る。

#### 駆動状態の報告（BLDC → Main）

| byte | 内容 |
|---|---|
| 0..3 | 出力電圧 float [V]。送信時点の指令値 |
| 4 | 状態 |
| 5..7 | 0 |

| 状態の bit | 意味 |
|---|---|
| 0 | 前回の送信以降、加速側の電圧差の上限に当たった |
| 1 | 前回の送信以降、制動側の電圧差の上限に当たった |
| 2 | 前回の送信以降、出力電圧が電池電圧の半分で飽和した |
| 3..7 | 予約（0） |

- 送信の周期は 20 ms とする。
- BLDC は 2 ms ごとに、回転数 2 フレームと、巡回する報告 1 フレームを送っている。送信の枠は 3 つなので、駆動状態の報告は、巡回する報告を送らない周期に載せる。基板 1 枚の 2 フレームは、別々の周期に載せる。
- Main の受信フィルタは全 ID を通すので、変更は要らない。

## 配る順序

1. Main：feedback の新しい配置を main へ取り込み、全機に入れる。
2. CM4：診断パケットの送信、送信連番の受信、設定 version 3 の受信、経路の受信。`PATH_VALID` が 0 の指令では現行と同じ動作をする。`cm4_sim` のイメージも更新する。
3. crane：診断パケットの受信と記録、送信連番の送信。全機の CM4 が対応した後に、設定 version 3 の送信。
4. Main と crane：byte 19 の `main_status` と、その復号。
5. crane：経路の送信（`PATH_VALID` を 1 にする）。
6. Main と BLDC：電流の報告の変更。滑りの抑制を入れる場合の CAN の追加。

2 から 4 は走行の動作を変えない。5 は、全機の CM4 が 2 に対応していなくても動く。対応していない CM4 はサブゴールで走る。

## 未決事項

- 診断パケットのポート番号と送信の周期。Wi-Fi のマルチキャストの負荷を測って決める。20 Hz・100 バイトは、機体あたり feedback の 1 割強の通信量である。
- 経路の追従の手順そのもの。頂点を通る速度、内側への切り込み、頂点の通過の判定を、シミュレーションで確かめる。
- 現在の区間を選ぶ方法。状態を持たない方式は、折り返しのある経路で先の区間へ飛ぶおそれがある。前回の区間を覚えて前へだけ進める方式と比べる。
- 経路を使う・使わないの切り替わり（0.5 m の境界）に幅を持たせるか。
- 経路から外れたとみなす距離（0.5 m）と、連続する 2 頂点の距離の下限（5 cm）。
- `lateral_acceleration`、`path_deceleration` の既定値。機体の同定の結果で見直す。
- byte 19 を Orion だけの意味にするか、4WS でも同じ状態を載せるか。
- `drive_voltage_diff_limit` の下限と、BLDC が既定値へ戻すまでの時間。
