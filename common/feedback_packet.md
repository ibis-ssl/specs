# Main共通フィードバックパケット

MainからCM4、CM4からcrane・PCの生データデバッグツールへ渡す128バイトの契約を定義する。Orionと4WS（Atlas）は共通の配置を使い、Mainが同期値で機種を示す。

## 送信元と経路

Orionは[MainのUART](../stm/orion_board_spec.md#cm4-との通信)、Atlasは[MainのJ15 SPI2](atlas_spi.md)で上位SBCへ送る。ネットワーク宛先は[システム構成](system_overview.md)を参照する。

OrionMainは制御周期の中で目標125 Hzに間引いて送信する。デバッグ操作による一時停止、FW更新、UART送信中などで送信できない場合があるため、受信側は固定周期の到着を保証として使わず、[停止判定](safety_stop.md)に従って鮮度を判定する。

CM4は検証済みフレームを、[購読](feedback_subscription.md)したcrane・ツールへのunicastとCM4内の位置制御用loopbackへ渡す。UARTの読み手とソケット構成は[CM4ブリッジ実装](https://github.com/ibis-ssl/robots/blob/main/doc/bridge.md)に記載する。

## パケット仕様

パケット長は 128 バイト固定です。

### OrionとAtlasの互換性

Orionの128バイト配置を基準とする。同期値で機種を判別し、共通のデコーダで同じ位置の項目を同じ型、バイト順、単位、倍率、ビットの意味で復号する。各機種で利用できる項目は復号後に選ぶ。Atlasで使わない項目を詰めたり、同じビットに別の意味を割り当てたりしない。

byte 19 は両機種とも `ball_detection_extra` として扱う。駆動許可を含む追加情報には、既存の受信側が別の項目として解釈しない形式を使う。

### ヘッダ

- `0`: 同期バイト `0xAB`
- `1`: 機種別同期バイト。Orionは `0xEA`、4WS（Atlas）は `0xEB`。
- `2`: CRC-8/ATM（byte 3..127 を対象）
- `3`: `check_counter`（Mainが受けた指令の `check_counter` をそのまま返す）

CRC-8/ATM のパラメータは多項式 `0x07`、初期値 `0x00`、入力・出力とも反転なし、最終 XOR `0x00` です。
計算範囲は **byte 3..127 の125バイト**で、同期バイトとbyte 2は含めません。
標準検査値は `"123456789" → 0xF4` です。送信側は全ペイロードの確定後にbyte 2を書きます。
CM4は長さ・同期バイト・CRCを確認し、不正なパケットを位置制御にも再配信にも渡しません。

Mainが機種別の同期値を設定します。CM4は未知の同期値を拒否し、検証済みの128バイトを変更せずに購読者へのUDP unicastとloopbackへ転送します。PCとcraneも同じ同期値で判別します。同期値はCRC対象外なので、機種の判定とCRCの検証は個別に行います。

byte 3 は指令の `check_counter` の反射です。mode 4 の位置制御経路では **CM4 が `check_counter` を採番する**
ので、ここを見れば「CM4 が出した指令がどこまで OrionMain に届いたか」が分かります
（詳細は [制御パケット](control_packet.md#check_counter) を参照）。
**これは実機だけの性質です。** シミュレータは自走カウンタを送ります
（[シミュレータとの接続](#シミュレータとの接続)を参照）。

### ペイロード
ヘッダの後、byte 4から下表の記述順に隙間なく配置します。各項目は表のバイト位置で扱います。

#### コア機能

| バイト | 項目 | 形式・意味 |
| --- | --- | --- |
| `4` | `tx_cycle_count` | DMA送信登録成功ごとに1増える`uint8_t`。送信完了・受信の確認ではない |
| `5..6` | `current_error_id` | little-endian `uint16_t` |
| `7..8` | `current_error_info` | little-endian `uint16_t` |
| `9..12` | `current_error_value` | little-endian IEEE754 float |

#### メイン基板

| バイト | 項目 | 形式 |
| --- | --- | --- |
| `13..16` | `imu_yaw_deg` | little-endian IEEE754 float |
| `17..18` | `ball_detection[2]` | 各1バイト |
| `19` | `ball_detection_extra` | 1バイト。OrionMainでは未使用で0 |
| `20..23` | `diff_angle_deg` | little-endian IEEE754 float |

#### 電源基板

| バイト | 項目 | 形式 |
| --- | --- | --- |
| `24..27` | `battery_voltage` | little-endian IEEE754 float |
| `28` | `kick_state_div10` | 1バイト |
| `29` | `temp_fet` | 1バイト |
| `30..31` | `temp_coil[2]` | 各1バイト |
| `32..35` | `capacitor_boost_voltage` | little-endian IEEE754 float |
| `36..39` | `mouse_odom_x` | little-endian IEEE754 float |
| `40..43` | `mouse_odom_y` | little-endian IEEE754 float |
| `44..47` | `mouse_global_vel_x` | little-endian IEEE754 float |
| `48..51` | `mouse_global_vel_y` | little-endian IEEE754 float |
| `52..55` | `mouse_quality` | little-endian IEEE754 float |

#### モーター基板

| バイト | 項目 | 形式 |
| --- | --- | --- |
| `56..59` | `motor_current_x10[4]` | 各1バイト、電流の10倍 |
| `60..63` | `temp_motor[4]` | 各1バイト、駆動モーター温度 [°C] |
| `64..67` | `output_vel_x` | little-endian IEEE754 float |
| `68..71` | `output_vel_y` | little-endian IEEE754 float |
| `72..75` | `motor_feedback_0` | little-endian IEEE754 float、回転数 [rps] |
| `76..79` | `motor_feedback_1` | little-endian IEEE754 float、回転数 [rps] |
| `80..83` | `motor_feedback_2` | little-endian IEEE754 float、回転数 [rps] |
| `84..87` | `motor_feedback_3` | little-endian IEEE754 float、回転数 [rps] |
| `88..91` | `local_odom_speed_mvf_x` | little-endian IEEE754 float |
| `92..95` | `local_odom_speed_mvf_y` | little-endian IEEE754 float |
| `96..99` | `local_odom_speed_mvf_w` | little-endian IEEE754 float |
| `100..107` | `steering_angle[4]` | 各2バイト、ステア現在角度 [rad] |
| `108..111` | `temp_steering_motor[4]` | 各1バイト、ステアモーター温度 [°C] |

`steering_angle[0..3]`は輪番号順に各2バイトを上位バイトから格納します。
符号化範囲は±10π radで、[mode 5](control_modes.md)の各輪速度形式の操舵角と同じ2バイト表現です。A1指令の操舵角はmrad単位で符号化されます。
`temp_steering_motor[0..3]`の輪番号も操舵角と対応させます。
OrionMainはステアを搭載しないため、各角度を0 radの符号化値`0x7FFF`、各ステアモーター温度を0として送ります。

#### 制御

| バイト | 項目 | 形式 |
| --- | --- | --- |
| `112..115` | `vision_based_position_x` | little-endian IEEE754 float |
| `116..119` | `vision_based_position_y` | little-endian IEEE754 float |
| `120..123` | `global_odom_speed_x` | little-endian IEEE754 float |
| `124..127` | `global_odom_speed_y` | little-endian IEEE754 float |

byte 4..127はすべて上表のフィールドに割り当てます。
FW更新ゲートウェイ動作中は通常のfeedback送信を停止します。更新プロトコルの応答と、独立した16バイトの`FWRP`応答フレームはこの128バイト配置に格納しません。更新の経路は[MCU更新](firmware_update.md)を参照してください。

CM4のローカルカメラ情報は、このfeedbackパケットとは別の経路で受けます。形式は[CM4カメラ実装](https://github.com/ibis-ssl/robots/blob/main/doc/camera.md)を参照してください。


## Atlasの帰還値

同期値が `AB EB` の場合に適用する。車輪別の配列は[Atlasの車輪番号と座標系](atlas_can.md#aiとsbcで使う車輪番号と座標系)に従う。

| 項目 | J15で受け取る値と判定 |
|---|---|
| `check_counter` | Mainで最後に受理されたJ15指令の番号。キャリブレーション完了や駆動許可を示さない |
| `current_error_id`、`current_error_value` | 電源基板の異常情報。IDが0でも機体全体の正常や駆動許可は保証されない |
| `motor_feedback_0`～`motor_feedback_3` | 符号付きローター回転数。未取得・期限切れはNaN |
| `steering_angle` | 実操舵角。高速帰還が150 ms以上途絶、角度無効、初回または再接続後のキャリブレーション通知未受信、キャリブレーション中・未キャリブレーション・異常の軸は `0xFFFF`。連続した有効な高速角度があれば低速キャリブレーション通知の期限だけでは欠測にしない。4軸すべて有効でも駆動許可を示さない |
| `diff_angle_deg` | 手動開始からのジャイロ相対角度、反時計回り正、停止中は0 |
| `output_vel_x`、`output_vel_y` | 手動の制限後の機体座標速度目標、前・左が正、m/s。停止中は0 |
| `motor_current_x10` | 駆動電流指令の絶対値、0.1 A単位。実測電流には使わない |
| `temp_motor` | 現行のAtlasでは未取得のため0が格納される。AIとPCは欠測として扱う |
| `temp_steering_motor` | 有効な正の温度が得られない場合も0が格納される。0から実測温度を判断しない |
| IMUのyaw | Vision補正を含む方位角、度。無効時はNaN |
| 推定位置、オドメトリ速度 | J15ではNaN。SBCで計算して無線とローカルの共通帰還に格納する。無効時はNaN |

以下の項目は現行のAtlasでは0で埋められる。AIとSBCでは対応する値を取得済みとして扱わない。

| byte | Atlasで使用しない項目 |
|---|---|
| 7..8 | エラー補足値 |
| 18..19 | 2番目と追加のボールセンサ。機体のボール検出にはbyte 17を使う |
| 28 | キック状態 |

128バイトの共通帰還には駆動許可を含めない。Atlasは[駆動状態](drive_status.md)を別に送る。通信の成立、指令の受理、駆動の許可は区別する。

## Atlasの移動計測

J15で128バイトの直前に40バイトを送る。多バイト数値は下位バイト先行。共通帰還と周期・エコーが一致しCRCが正しい場合だけ使う。無線にはこの40バイトを送らない。

| byte | 内容 |
|---|---|
| 0..5 | AB EF、byte 3以降のCRC-8/ATM、版1、周期、指令エコー |
| 6 | bit 0..3はG0～G3のローター角有効、bit 4はVision位置有効、bit 5はジャイロ有効。残りは0 |
| 7 | エンコーダーの連続性を失うごとに増える8 bitの世代番号 |
| 8..11 | Main起動後の計測時刻、uint32、ms |
| 12..27 | G0～G3の符号付きローター積算カウント各32 bit。1回転8192、正回転で増加。差分は2の32乗で折り返す |
| 28..31 | Vision X、Y、各int16、mm |
| 32..33 | Vision観測からの合計経過時間、uint16、ms。無効は65535 |
| 34..35 | Mainで補正したジャイロZ角速度、int16、mrad/s。無効は−32768 |
| 36..39 | Mainの方位からVision方位を引いた値、float、度。無効はNaN |

共通帰還の36..51はMainでOrionと同じマウス積算位置と直近の更新差分を格納する。差分は毎秒換算しない。未取得・期限切れはNaN。SBCは実操舵角とカウント差から88..99の機体速度（前・左・反時計回り、m/s、m/s、rad/s）と120..127のフィールド速度（m/s）を求め、112..119にVision観測後の移動を補った位置（m）を格納する。基準方位はMainの補正済み方位を使う。連続性がない区間の速度と履歴が不足する位置はNaN。J15とSBC内の20..23は手動相対角を維持し、無線ではOrion同様にMain方位とVision方位の差（度）を格納する。SBCは変更後にCRCを再計算する。

SBCは駆動状態と同じUDP宛先に12バイトの診断を別送する。byte 0..5は AB F0、byte 3以降のCRC-8/ATM、版1、周期、指令エコー。6..7は4輪の転動速度ベクトルと推定剛体運動との差の二乗平均平方根（uint16、mm/s、無効65535）。8..11は手動相対角（float、度）。多バイトは下位バイト先行。共通帰還と周期・エコーを100 ms以内で照合する。診断は駆動許可には使わない。

## 受信側の契約

- CM4の位置制御と生データ再配信は、長さ・同期・CRCが正しいフレームだけを採用する。位置制御は位置のX・Yが有限であることも確認する。不正フレームで受信鮮度を更新しない。
- PCデバッグツールはOrion/4WSのUDP同期値を判別して共通配置を復号する。CRC不一致は診断結果として表示し、CM4の制御経路のように一律破棄する扱いではない。
- 操舵角の各2バイトは上位バイト先行で、`0xFFFF`は有効な角度として扱わない。4WSでは未キャリブレーション・未取得の軸だけを無効にし、ほかの帰還は利用できる。未取得の姿勢・位置のNaNを制御に使わない。他の整数・floatのlittle-endianと区別する。
- ボールセンサは`ball_detection[2]`と`ball_detection_extra`である。送信サイクルカウンタをセンサ値として読まない。
- 稼働中のFWゲートウェイは通常のfeedbackを停止する。独立した`FWRP`応答はこの128バイト配置として復号しない。

## シミュレータとの接続

simulator-cliもこの配置とCRCを生成する必要がある。CRCを定数で代用した出力はCM4で受け付けない。シミュレータのbyte 3は自走カウンタであり、指令到達の反射として使わない。位置・速度の更新源の違いと接続条件は[シミュレーション連携](../pc/simulation.md)を参照する。

## 実装と運用の参照先

- SBC：`shared/protocol/robot_feedback_packet.h`、`shared/bridge/forward_robot_feedback.cpp`、`shared/bridge/forward_ai_cmd_v2.cpp`。
- PC：`host/lib/feedback/packet.py`、`receiver.py`。
- [受信・表示ツール](https://github.com/ibis-ssl/robots/blob/main/doc/host_tools.md)
- [非走行での確認手順](https://github.com/ibis-ssl/robots/blob/main/doc/bridge.md)
- [共通状態パケット（実装待ち）](cm4_status_packet.md)
