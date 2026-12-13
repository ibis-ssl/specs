# Orionの走行制御の分担

対象はOrion（CM4・cm4_sim）である。Atlasの走行制御は扱わない。

## 基本経路

craneは経路を計画し、障害物、味方機、ルール上の制約を考慮してサブゴールと通過速度を決める。SBCは[mode 4](control_packet.md)の目標と有効な[帰還](feedback_packet.md)からmode 3の速度指令を生成する。Mainは機体速度と方位を車輪の目標に変換し、BLDC基板は各輪を制御する。非常停止は[停止判定](safety_stop.md)に従う。

## 責務の固定

- 経路計画、障害物の扱い、ルール上の制約、味方機どうしの回避はcraneが担当する。SBCへ経路計画を移さない。障害物の位置の遅れは縮まらず、ルールの制約が二重管理になるためである。
- SBCは外部カメラ（SSL-Vision）の検出を直接受けない。機体の観測位置はcraneが指令の`VISION_GLOBAL_*`で渡す。Wi-Fiのマルチキャストは受信がまとまって届きやすく、位置の遅れが増えるおそれがある（未測定）。
- craneが遅延を補うために外挿した自機位置はcraneの内部だけで使う。指令へ入れる値は[制御パケット](control_packet.md#各フィールドの使われ方)に従う。
- SBCの[位置制御則](https://github.com/ibis-ssl/Orion_CM4/blob/main/doc/position_control.md)は経路の有無で変えない。経路を使う場合も、位置制御の前段で目標点と通過速度を決める。

## 拡張時の分担（実装待ち）

- craneは経路の頂点を送る場合も基本指令を入れる。経路計画と障害物回避は引き続きcraneが担当する。
- SBCは有効な経路から目標点と通過速度を選び、位置制御に渡す。手順は[検討中](../proposals/motion_control_packets.md#経路追従の候補)で、確定するまで経路を有効にしない。機体ごとの送信連番は欠落の診断用で、指令の生存判定には使わない。
- 拡張は[指令・設定・診断の形式](motion_control_packets.md)に従う。送受信の対応と設定の一致を確認するまでは基本経路を使う。実機とcm4_simの双方で確認する。

## 加減速の値の管理（実装待ち）

craneとSBCの間の加減速の値は、層ごとに独立して決めず、次の関係で揃える。具体的な値は機体の同定の結果で決める。

| 値 | 決め方 |
|---|---|
| craneの計画の加速度・減速度 | 管理元。SBCへ送る値はここから決める |
| SBCの`path_deceleration`（[設定version 3](motion_control_packets.md#位置制御設定version-3)） | craneの計画減速度と同じ値をcraneが送る |
| SBCの`deceleration`（[位置制御設定](config_packet.md)） | 機体が出せる減速度に当たる値をcraneが送る。計画減速度とは別に管理する |

- 設定パケットの送信間隔と、届かないときに最後の値を保持する扱いは[位置制御設定](config_packet.md#運用上の性質)に従う。
- 通常走行の加減速設定を非常停止に流用しない。
- 指令の`ACCELERATION_LIMIT`との関係と、Mainでの採用範囲は[比較検討](../proposals/motion_control.md)で扱う。

機体の同定値、余裕係数、方向別・機体別に値を持つか、craneの到達時間の見積もりに使う値、速度プロファイルを作る場所の一本化は[比較検討](../proposals/motion_control.md)で扱う。
