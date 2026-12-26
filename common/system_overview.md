# システム構成

Orion（4 輪オムニホイール）と Atlas（4 輪ステアリング）の共通の制御経路と、Orion で確認した機能構成をまとめる。craneからSBCへ送る指令の基本配置は共通で、物理通信、Main のハードウェア、車輪への指令変換、フィードバック、停止動作、MCU 更新は機種ごとに扱う（[機種別の対外仕様](../README.md#orionの対外仕様)）。

## 共通の制御経路

```text
Orion    crane → CM4 → UART → Orion Main → 車輪・周辺機器
Atlas    crane → Cubie A7Z → SPI2 → 4WS Main → 車輪・周辺機器
```

CM4 は mode 4 の位置指令を受けると位置制御ループを閉じ、mode 3 の速度指令を Main へ送る。コマンドのレイアウトとフィールドの意味は [制御パケット](control_packet.md)、Orionの内部実装・操作は[Main開発文書](https://github.com/ibis-ssl/robots/blob/main/orion/main/doc/overview.md)を参照。Atlasの未記載範囲は下記に示す。

## トラッカーと AI の接続

```text
SSL-Vision／シミュレータ → Duck → AI PC（crane）
                 検出情報       追跡結果
```

Duck はボールとロボットの追跡結果を配信する。機体指令とフィードバックの経路は上記の制御経路に従う。追跡データの形式・単位と接続先は[トラッカー連携](../pc/duck_integration.md)を参照。

## CM4 と Main の通信

| 機種 | 物理通信 | 状況・参照先 |
|---|---|---|
| Orion | UART | 現行実装。[CM4 通信の設定と受信・送信処理](../stm/orion_board_spec.md#cm4-との通信) |
| Atlas | Cubie A7Zと[J15 SPI2](atlas_spi.md) | [機種別同期値の帰還](feedback_packet.md#ヘッダ)に対応。 |

OrionのUART指令は[CM4→Mainパケット](control_packet.md#cm4main-パケット72-バイト)に従う。Atlasは[専用バスの転送仕様](atlas_spi.md)に従う。

## Atlasの記載範囲

Atlasの[責務と互換性](atlas_can.md)を参照。J15のSPI2では[手動操作と初期化キャリブレーション](control_packet.md#flags)を扱い、[停止判定](safety_stop.md)を適用する。AtlasのSBCはmode 4の位置目標を受け付けない。[crane側の変換条件](../pc/crane_integration.md#機種ごとの指令経路)を参照する。

## Orion の機能構成

以下の図と構成表は Orion の記録である。Main と各機能基板の役割と通信経路を示す。

```mermaid
flowchart LR
    AI[機体外: AI PC（crane）/ ホスト PC] -->|Wi-Fi UDP| CM4[機体内: CM4]
    CM4 <-->|UART| MAIN[Main 制御基板]
    IMU[IMU] --> MAIN
    SW[操作スイッチ] --> MAIN
    MAIN --> BZ[ブザー]
    MAIN <-->|CAN| RBLDC[右 BLDC 基板]
    MAIN <-->|CAN| LBLDC[左 BLDC 基板]
    MAIN <-->|CAN| SUB[Sub 基板・センサ系]
    MAIN <-->|CAN| POWER[電源・キッカー系]
    RBLDC --> RWH[右前・右後の車輪]
    LBLDC --> LWH[左前・左後の車輪]
```

## Orion の制御機と役割

| 機器 | 役割 | 主な接続 |
|---|---|---|
| AI PC（crane） | 機体ごとの指令（位置指令 mode 4、または速度指令 mode 3）を送る。CM4 経由で届くテレメトリを受ける。 | Wi-Fi、UDP |
| CM4（Raspberry Pi CM4） | 指令を受け、位置制御と Main への転送を行う。Main のテレメトリを UDP で配る。ローカルカメラでボールを検出する。MCU のファームウェア更新を指示する。詳細は [CM4開発文書](https://github.com/ibis-ssl/robots/blob/main/doc/overview.md)。 | Wi-Fi、UART |
| Main 制御基板（STM32G474） | 姿勢とオドメトリの更新、速度と車輪角度の制御、停止判定、各機能基板への指令生成を行う。IMU と操作スイッチを読む。周期と通信設定は [基板仕様](../stm/orion_board_spec.md)、操作は [Orion 概要](https://github.com/ibis-ssl/robots/blob/main/orion/main/doc/overview.md)。 | CM4、IMU、操作スイッチ、CAN |
| 右 BLDC 基板 | 右前・右後の車輪モータを駆動し、回転速度、エンコーダ角度、電流、温度などを返す。 | CAN |
| 左 BLDC 基板 | 左後・左前の車輪モータを駆動し、同様のフィードバックを返す。 | CAN |
| Sub 基板・センサ系 | Main にボール検出とマウスセンサの情報を返す。Main はドリブラーへの指令も送る。センサとドリブラーの基板上の実装位置は確認していない。 | CAN |
| 電源・キッカー系 | 電源の ON/OFF、保護パラメータ、キッカーの充電・電圧・種類・発射の指令を受け、バッテリ電圧、キャパシタ電圧、温度などを返す。 | CAN |

通常制御のCAN IDとバス割当は[Orion CAN契約](orion_can.md)を参照する。ファームウェア更新で指定するバスとノード番号は [MCU ファームウェア更新](firmware_update.md#対象とノード) を参照。

## Orion の制御と情報の流れ

1. crane は機体ごとの指令を Wi-Fi で CM4 へ送る（[制御パケット](control_packet.md)）。
2. CM4 は位置指令なら位置制御ループを閉じ（[位置制御](https://github.com/ibis-ssl/robots/blob/main/doc/position_control.md)）、共通パケットを Orion の UART で Main へ送る。
3. Main は [制御周期](../stm/orion_board_spec.md#制御周期) ごとに指令、モードスイッチ、通信状態を確認する。IMU の yaw、車輪エンコーダ、マウスセンサ、外部ビジョンを姿勢と位置の推定に使う。
4. Main は目標並進速度に加速度制限をかけ、旋回指令と合わせて 4 輪の目標回転に変換する。各輪の角度と回転速度のフィードバックから出力を計算し、CAN で左右の BLDC 基板へ送る（[Orion 速度制御](https://github.com/ibis-ssl/robots/blob/main/orion/main/doc/hw_control.md)）。
5. キッカーとドリブラーは、指令とボール検出をもとに制御する。Main は電源系、モータ、エラーの状態を CAN で受け、テレメトリにして CM4 へ返す（[フィードバックパケット](feedback_packet.md)）。
6. 通信途絶やビジョン喪失のときは、走行出力を止める（[停止判定](safety_stop.md)）。

## 機体番号とネットワーク

以下は現行 CM4 実装の機体番号とネットワーク設定である。フィードバックの経路と機器間の通信は Orion で確認したものを示す。

機体番号`N`は制御対象のロボットID（0～10）を表し、CM4のIPは`192.168.20.(100 + N)`とする。CM4内でのID検出とホストツールの走査範囲は[CM4実装文書](https://github.com/ibis-ssl/robots/blob/main/doc/overview.md)を参照する。

| 用途 | 宛先 | 方向・形式 |
|---|---|---|
| 制御指令 | `192.168.20.(100 + N):12345` | crane → CM4、UDP ユニキャスト 65 B（[制御パケット](control_packet.md#機体別の制御パケット65-バイト)） |
| 位置制御設定 | `192.168.20.(100 + N):12350` | crane → CM4、UDP ユニキャスト 28 B（[位置制御設定パケット](config_packet.md)） |
| CM4 制御 API | `http://192.168.20.(100 + N):8000` | ホスト → CM4、HTTP（[CM4制御API](https://github.com/ibis-ssl/robots/blob/main/doc/overview.md)） |
| カメラ API | `http://192.168.20.(100 + N):8001` | ホスト → CM4、HTTP（[カメラAPI](https://github.com/ibis-ssl/robots/blob/main/doc/camera.md)） |
| カメラ座標 | `224.5.10.(100 + N):(5100 + N)` | CM4 → ホスト、UDP multicast、文字列 |
| robot feedback | 購読者の送信元IP:ポート（crane は `(50100 + N)`） | CM4 → crane・ホスト、UDP unicast 128 B（[フィードバックパケット](feedback_packet.md)、[購読](feedback_subscription.md)） |
| feedback購読 | `192.168.20.(100 + N):12360` | crane・ホスト → CM4、UDP unicast 6 B（[購読](feedback_subscription.md)） |
| [CM4診断](motion_control_packets.md#cm4-診断パケット) | `224.5.20.(100 + N):(50300 + N)` | CM4 → crane・ホスト、UDP multicast 100 B。実装待ち |
| [Duck向け制御指令束](control_packet.md#duck向けの制御指令束実装待ち) | `224.5.20.120:50500` | crane → Duck、UDP multicast 723 B（全機体11スロット）。実装待ち |
| [Atlas駆動状態](drive_status.md) | `224.5.20.(100 + N):(50400 + N)` | SBC → crane・ホスト、UDP multicast 8 B |
| Orion の CM4 ↔ Main | UART | [通信設定](../stm/orion_board_spec.md#cm4-との通信)、[指令](control_packet.md#cm4main-パケット72-バイト)・[テレメトリ](feedback_packet.md) の配置を参照 |

例：機体番号 10 の CM4 は `192.168.20.110`。feedback は購読者（crane なら `:50110`）へ unicast で届き、カメラ座標は `224.5.10.110:5110` に出る。

シミュレーション時のポートは [シミュレーション](../pc/simulation.md#ポート) を参照。

## CM4内の通信

UARTデバイス、feedbackのloopback転送、ローカルカメラUDPはCM4 repo内の構成であり、[ブリッジ](https://github.com/ibis-ssl/robots/blob/main/doc/bridge.md)と[カメラ](https://github.com/ibis-ssl/robots/blob/main/doc/camera.md)を参照する。未実装の[共通状態パケット](cm4_status_packet.md)は現行のポート一覧へ含めない。
