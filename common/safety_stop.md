# 停止判定

各層が停止を要求する条件と判定時刻を定義する。非常停止時の停止モードと減速方法は機体側のFWが決める。

Orion と Atlas は共通の停止要求 `STOP_EMERGENCY` を使う。G474 の通信判定と走行停止条件は Orion に適用する。Atlas の通常走行の停止条件と応答時間は未定義である。

## Atlasの極座標手動操作

[PAD_POLAR](control_packet.md#atlasの極座標手動操作)は同じ入力元の停止付き指令で準備し、全輪停止、操舵キャリブレーション、操舵範囲、電源、帰還、IMUのジャイロキャリブレーションと有効性の条件を満たして開始する。IMUの無効化、積分の再初期化、100 msを超えるIMU欠測で停止し、復帰後は停止付き指令から準備し直す。駆動中の停止要求、入力元変更、SW7変更、物理ボタン操作、帰還・電源異常、Mainでの有効な指令の更新途絶100 msでMainが停止を要求する。非停止指令のカウンタは0～200を巡回し、直前の有効な手動指令からの進みが1～100のものを受理する。重複・逆順の非停止指令で保持期限を更新しない。

FIELD_YAWが1のとき、Mainは有効なVisionで方位を同期してから準備を許可する。駆動開始にもVision有効が必要。駆動中にVisionが欠測しても相対方位に切り替えず、最後に補正に使った観測から500 msを超えると停止する。観測の経過時間は指令受信後の時間、遅延、Vision経過時間を含む。準備時と異なる座標系の非停止指令や、駆動中の座標系変更でも停止し、停止付き指令から準備し直す。

## Atlasの操舵初期化キャリブレーション

[STEER_INIT](control_packet.md#atlasの操舵初期化キャリブレーション)はMainが監視する。初期化キャリブレーションの動作条件は[MainFW](https://github.com/ibis-ssl/4WS_MainFW/blob/main/doc/atlas_bringup.md)と[ステアFW](https://github.com/ibis-ssl/4WS_G474_Controller/blob/dev/dual_board/doc/can_protocol.md)で管理する。

## Atlasのステア基板

ステア基板はFAULTをMCUリセットまで保持する。

## 何が落ちたら誰が止めるか

| 何が落ちたか | 停止を判定する主体 | 判定・伝達時間の目安 |
|---|---|---|
| crane（無線断・プロセス停止）、mode 4 の位置制御中 | CM4 が `STOP_EMERGENCY` を立てる | G474 の判定まで約 104 ms |
| crane、mode 3 の素通し中 | G474 の AI 接続タイムアウト | 250 ms |
| CM4（`ai_cmd_v2.out` の停止、UART 断） | G474 の AI 接続タイムアウト | 250 ms |
| G474 feedback（mode 4 の位置制御中） | CM4（`FeedbackStale`） | `--feedback-timeout-ms`（既定 100 ms） |
| ビジョン喪失 | CM4（mode 4 の場合）と G474 の両方 | 即時 / 500 ms 超 |

素通し経路でも位置制御経路でも、crane に届く無線が劣化すると、まず `elapsed_time_ms_since_last_vision` の条件が成立する。

## G474 の通信タイムアウト

`Core/Src/ai_comm.c` の `commStateCheck()` が制御周期ごとに判定する。時間はすべて `system_time_ms`（2 ms 周期で 2 ずつ進む ms カウンタ）が基準。

| 判定 | 条件 | タイムアウト時の動作 |
|---|---|---|
| AI 接続（`connected_ai`） | `check_counter` が変化しない時間が **250 ms**（`AI_CMD_TIMEOUT 0.5 × MAIN_LOOP_CYCLE 500`）以上 | `connected_ai = false`。`resetAiCmdData()` で指令を停止側に戻す（`stop_emergency = true`、`is_vision_available = false`、キック・ドリブル・速度制限を 0）。`requestStop(1000)` |
| CM4 接続（`connected_cm4`） | チェックサムの正しい制御指令フレーム（`FWVR` / `FWUP` を除く）の受信が途絶えた時間が **500 ms**（`CM4_CMD_TIMEOUT 1.0 × 500`）以上 | `connected_cm4 = false`、`connected_ai` も false |
| 自己リセット | 一度 AI に接続したあと、`connected_cm4 = false` が **6 s**（3000 周期）続く | `NVIC_SystemReset()`。最後のフレームからおよそ 6.5 s 後になる。`MAIN_MODE_CMD_DEBUG_MODE` では行わない |

自己リセットの内部処理とデバッグはMain repoの文書を参照する。

## G474 の走行停止条件

G474 は `MAIN_MODE_FULL_AI_CONTROL` で次のいずれかが成立すると走行停止を要求する。

```c
sys->stop_flag || ai_cmd->stop_emergency || !ai_cmd->is_vision_available
  || ai_cmd->elapsed_time_ms_since_last_vision > 500
```

- `sys->stop_flag`：停止要求（`requestStop()`）、CAN 受信のタイムアウト（100 周期、約 200 ms）、エンコーダやマウスの初期化が終わっていないときなどに立つ。
- `stop_emergency`：指令の停止フラグ。AI 接続がタイムアウトしたときも `resetAiCmdData()` によって true になる。
- ビジョン：`is_vision_available` が偽、または最後に捉えてから 500 ms を超えたとき。500 ms は調整パラメータではなくファームウェアの定数。

停止中の内部制御状態の扱いは[Mainの速度制御実装](https://github.com/ibis-ssl/G474_Orion_main/blob/main/doc/hw_control.md#停止条件)で管理する。

エラーが起きたときはメインモードを `MAIN_MODE_ERROR` にし、モータを止め、CAN でエラーを送り、手動で電源をリセットするまで待つ。

## CM4 の安全停止（mode 4 の位置制御経路）

mode 4 を受けたとき、CM4 の `position_controller` は次のどれかで速度指令を 0 にし、`STOP_EMERGENCY`（byte 22 bit3）を立てる。上から順に判定し、最初に成り立った条件を停止理由（`reason`）にする。

| 条件 | `reason` | 既定 |
|---|---|---|
| crane が `STOP_EMERGENCY` を立てた | `StopEmergency` | — |
| crane からのパケットが途絶えた | `CommandStale` | `--command-timeout-ms 100` |
| G474 feedback が途絶えた（起動直後のまだ受信していない状態を含む） | `FeedbackStale` | `--feedback-timeout-ms 100` |
| 起動直後か指令の途絶からの再開直後で、新しい指令を反映した G474 の位置がまだ返っていない（[下記](#再開直後に位置を待つ理由)） | `FeedbackStale` | — |
| crane がビジョンでこのロボットを見失っている（`is_vision_available` = 0） | `VisionUnavailable` | — |
| crane のビジョンがこのロボットを最後に捉えてから時間が経ちすぎた | `VisionStale` | 500 ms（G474 の定数と同じ。500 は動き、501 で止まる） |
| 目標位置・現在位置が物理的にありえない値 | `InvalidCommand` | — |

安全停止のときは `KICK_POWER` / `DRIBBLE_POWER` / `ENABLE_CHIP` も落とす。古いキック指令を撃ち続けないためである。判定は `position_controller` の中にあるので、実機のバイナリと `cm4_sim` が同じ経路を通る。詳細は [位置制御](https://github.com/ibis-ssl/Orion_CM4/blob/main/doc/position_control.md) を参照。

### 再開直後に位置を待つ理由

指令の途絶中、G474 が返す位置は最後に受けた `VISION_GLOBAL_*` に戻っていく。機体が惰走していると実際の位置と離れるので、再開直後にその位置で制御すると、止まっているべき機体が一瞬走り出す。CM4 は、再開後に送った指令の `check_counter` が G474 feedback で返るまで停止を続ける。番号は一巡するので、再開前から変わっていない返事では解除しない。

### ビジョンの 2 条件を CM4 でも見る理由

crane が見失っている間の `target_global_pos` は「見えていないロボット」についての推測値なので、そこへ向かって走らせてはいけない。G474 は同じ 2 条件で止まるので、CM4 も同じ判定をしないと「G474 なら止まる状況で CM4 だけが走らせ続ける」ことになる。

`vision_age_limit_ms`（500 ms）に CLI オプションを用意していないのは意図的である。現地で違う値を設定できると「CM4 は走らせているのに G474 は止めている」状態を作れてしまう。CM4 は G474 と同じ 2 バイトを同じ `uint16_t` として読み、巻き戻りの補正などはしない。実機と同じ判定になることのほうが重要だからである。

crane は `elapsed_time_ms_since_last_vision` を 0〜65535 に飽和させてから入れ、world model からロボットを引けない例外時には 65535 を入れる（fail-closed）。それでも、`is_vision_available` が主な防壁で、`VisionStale` は無線劣化を早く捉える補助として両方を見る。

## Orionのmode 4で指令が途絶えてからMainが停止要求を判定するまで

mode 4 の位置制御経路では、crane が沈黙しても CM4 は `check_counter` を進めながら送信を続ける（停止中も `--tx-rate-hz` で送る）。したがって G474 の `connected_ai` は真のままで、G474 は CM4 が立てた `STOP_EMERGENCY` で停止を判定する。250 ms の AI 接続タイムアウトはこの経路では効かない。

`--command-timeout-ms`（既定 100 ms）に次が加わる。

| 要素 | 時間 |
|---|---|
| 1 kHz ポーリングの検出遅れ | 最大 1 ms |
| UART 72 バイト @ 1 Mbps | 0.72 ms |
| G474 のメインループ 500 Hz | 最大 2 ms |

**合計で約 104 ms**。停止理由が変わった周期は `--tx-rate-hz` のゲートを待たずに停止指令を送る。この時間に機体が静止するまでの時間は含まない。

`--passthrough` では `check_counter` が crane から来た値なので、crane が落ちると G474 の 250 ms 判定で止まる。

シミュレータとの違いは [シミュレーション](../pc/simulation.md#実機との停止動作の差) を参照。
