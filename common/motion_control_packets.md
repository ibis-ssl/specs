# 走行制御の拡張パケット

**実装待ち。** 以下はAIとSBCが実装する形式、受信条件、診断の配信を定める。craneとSBC（CM4・cm4_sim）の変更だけで実現する。経路追従の手順、Mainの帰還変更、BLDCの変更は[検討中](../proposals/motion_control_packets.md)。現行の帰還、停止要求、CANの意味は変更しない。

## 制御パケット

`RobotCommandSerializedV2` の byte 0..37 の配置と意味は変えない。以下の byte 番号は、[制御パケット](../common/control_packet.md)と同じく 64 バイトの指令本体の中の番号である。UDP のペイロードでは 1 を足す。

### FLAGS

拡張の割当と Main へ渡す際の処理は[共通のFLAGS](../common/control_packet.md#flags)に従う。以下の経路領域は mode 4 専用である。[mode 5](control_modes.md) の byte 38..39 はモジュール3の操舵角に使う。

### mode 4 の byte 38..63 の配置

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
- CM4 は、長さと `CHECK_COUNTER` の検査を通ったデータグラムのうち `SEQUENCE_VALID` が 1 のものについて、基準の連番との差（16 ビットの剰余）を見る。全ゼロの指令の判定より前に行う。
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
- `TARGET_GLOBAL_POS_X/Y`、`CONTROL_MODE_ARGS`、`TERMINAL_VELOCITY` には、現行どおりサブゴールと通過速度を入れる。経路を送らない場合と、受信側で経路の検査に失敗した場合に使う。

### 送信側（crane）の規則

- 経路に対応した送信先には、経路を毎周期すべて送る。変化したときだけ送る方式は使わない。
- 連続する 2 頂点の距離は受信側の下限以上にする。短い区間は隣の区間へまとめる。
- 経路情報の欠落や不正によって非常停止要求を無効にしてはならない。
- 経路を作れない周期と、mode 4 以外の指令では、`PATH_VALID` を 0 にする。

### 受信側（CM4）の規則

mode 4 で `PATH_VALID` が 1 の場合に限り経路を検査する。経路を使用できないときは基本指令のサブゴールを使う。[停止判定](safety_stop.md)を常に優先する。経路の検査条件は次のとおり。

- `n` が 2〜4
- 有効な頂点の X と Y の絶対値が 32 m 未満
- 連続する 2 頂点の距離が合意した下限以上。下限は[評価中](../proposals/motion_control_packets.md#未決事項)で、確定まで経路を有効にしない
- `PATH_END_SPEED` が 0 以上で、`LINEAR_VELOCITY_LIMIT` を超えない
- 機体の位置（feedback の `vision_based_position`）から折れ線までの距離が 0.5 m 以内。採用した指令ごとに判定し、境界に幅（ヒステリシス）は設けない

`CONTROL_MODE` が 4 以外で `PATH_VALID` が 1 のパケットは、経路を読まずに現行どおり扱う。

## 経路追従

経路から目標点と通過速度を決める CM4 の手順は[検討中](../proposals/motion_control_packets.md#経路追従の候補)である。手順を確定し、`cm4_sim` で確かめるまで、CM4 は経路を受けても基本指令のサブゴールを使う。

許容誤差 0 の途中の頂点は停止点とする。距離だけで通過済みにしない。

## 位置制御設定：version 3

送信先、機体番号、基本項目の範囲と拒否時の扱いは[version 2](config_packet.md)に従う。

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

- 追加項目も非有限値または範囲外なら設定全体を拒否し、現在の設定を維持する。
- 追加3項目の既定値は未設定時の初期値である。実効値は受理済みの設定に従う。方向別の項目を追加する場合は版を分ける。
- CM4 は「version 2 かつ 28 バイト」と「version 3 かつ 40 バイト」の両方を受ける。それ以外は拒否する。version 2 を受けたときは、足した 3 つの値を変えない。
- crane は 1 つの version を全機へ送る。version 3 を送り始めるのは、全機の CM4 と `cm4_sim` のイメージが version 3 に対応してからにする。対応していない CM4 は version 3 のパケットを丸ごと拒否し、現在の設定を保持する。

## CM4 診断パケット

CM4 の内部状態を crane と記録へ渡す。制御には使わない。[CM4 状態パケット](cm4_status_packet.md)は制御と監視のための安定した契約で、連番と時刻を持たない。診断パケットはそれとは別のポートで送り、配置を変えるときは `version` を上げる。

### 通信

- 送信先は `224.5.20.(100 + N):(50300 + N)` の UDP multicast（`N` は[機体番号](system_overview.md#機体番号とネットワーク)）。feedback（`50100 + N`）、[CM4 状態パケット](cm4_status_packet.md)（`50200 + N`）とはポートを分ける。
- 20 Hz で定期的に送る。加えて、`reason` か実効の設定が変わった周期にも送る。変化による送信は、前回の送信から 20 ms 以上空ける。
- 周期は、配信を始めた後の Wi-Fi の負荷の測定で見直すことがある（[確認事項](../proposals/motion_control_packets.md#経路追従の確認事項)）。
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
| 20..21 | `command_interval_max_ms` | `uint16` | 前回の定期送信以降の、指令の採用間隔の最大値 |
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

現行の `PositionControllerReason` と同じ順である。値を足すときは末尾に足す。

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


連番が0の場合、診断パケットだけでは未使用と巡回後の0を区別できない。欠落の計数には指令側の `SEQUENCE_VALID` を使う。
