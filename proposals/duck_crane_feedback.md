# Duck から crane へ追跡結果と機体帰還を渡す案

**検討中・未実装。** 第1段では受信経路だけを変更し、CM4 のフィードバックを使う計算は crane に残す。位置補正や状態推定を Duck に移すのは、入力を入れ替えても crane の結果が変わらないことを確認した後とする。

## 第1段の責務

```text
Vision → Duck のトラッカー ─── 既存の追跡パケット ─┐
CM4 ─── 共通帰還 ─────────────── 受信した原文 ──┴→ Duck → crane
                                                     復号・集約・鮮度判定・計算
```

| 担当 | 第1段で行うこと |
|---|---|
| Duck | 追跡パケットと CM4 の共通帰還を一つのメッセージ形式に載せる。帰還に機体識別子と Duck で受信した時刻を付ける。値の平均化、座標変換、時刻補正、位置補正はしない |
| crane | 元の追跡処理と帰還の復号・集約・鮮度判定へ渡し、計算を従来どおり行う |

既存の [Duck の追跡配信](../pc/duck_integration.md)、機体指令、[Atlas の駆動状態通知](../common/drive_status.md)は別経路のまま。新方式を選んだ crane の計算には、同じ入力を旧経路から重複投入しない。切り替え中も既存の SSL 追跡パケットの型は変えない。

## Protobuf 定義案

crane が使う SSL の `TrackerWrapperPacket` と `RobotId` を再利用する。帰還は型付きの値に置き換えず、[共通帰還](../common/feedback_packet.md)の UDP ペイロードを受信した実長のまま載せる（正常時は128バイト）。Duck では切り詰めたり、ゼロで埋めたりしない。第1段で単位変換や無効値の解釈を二重実装しないためである。

```proto
syntax = "proto2";

package ibis_ssl.duck.integration.v1;

import "ssl_gc_common.proto";
import "ssl_vision_wrapper_tracked.proto";

message DuckCraneUpdate {
  optional .robocup_ssl.TrackerWrapperPacket tracking = 1;
  repeated Cm4FeedbackSample cm4_feedback = 2;
}

message Cm4FeedbackSample {
  optional .robocup_ssl.RobotId robot_id = 1;
  optional uint64 received_unix_ns = 2;
  optional bytes common_feedback_packet = 3;
}
```

| 項目 | 意味と採用条件 |
|---|---|
| `tracking` | 既存の追跡パケット1件。座標系・単位・追跡時刻は元の定義のまま。省略は「このメッセージでは新しい追跡入力なし」 |
| `cm4_feedback` | 新しく受信した帰還を0件以上、Duck の受信順で載せる。同じ機体の複数サンプルを許す。空は「今回新しい帰還なし」であり、既存値の消去や値0ではない |
| `robot_id` | チーム色と機体番号の組。どちらも必要で、番号0は有効。帰還の所属は下記の規則に従う |
| `received_unix_ns` | Duck が帰還を受信した UTC の Unix 時刻（ナノ秒）。CM4 での計測時刻、追跡時刻、crane での再受信時刻とは別。バッチ化や再配送で打ち直さない |
| `common_feedback_packet` | 既存形式の帰還1件。crane の既存の受信検証に実長を渡し、長さ異常は従来どおり異常として数える。採用できない帰還で鮮度を更新しない。不正な帰還1件で同じメッセージの有効な追跡・他機体の帰還を捨てない |

少なくとも一方の入力があるときだけ送る。両方が揃うのを待たず、追跡がない間も帰還を渡せる。帰還の再送・再掲で新しいサンプルを作らない。共通帰還の指令エコーは受信通番として扱わない。時計の異なるホストやシミュレーションでは、帰還時刻を crane が鮮度判定に使う時計と揃える方法を実装前に決める。時刻を比較できない構成で新方式を有効にしない。

## crane 同士で対戦するときのチーム識別

- 識別の単位は **チーム色＋機体番号**。黄0と青0は別の機体として扱い、帰還の値・鮮度・異常件数を混ぜない。同じ `DuckCraneUpdate` に両チームの帰還が入っても、受信側の crane は自チームの帰還だけを既存の計算へ渡す。追跡パケットは従来どおり両チームを含めて渡す。
- CM4 の共通帰還にはチーム色がない。Duck は、チームと機体が一意に対応する受信経路から所属を付ける。機体番号だけ、追跡上の近さ、直前の指令からは推測しない。同じ入力経路に両チームの同番号機が混ざり、区別できない構成では、帰還を採用せず、追跡の受け渡しは続ける。実機とシミュレーターでどう入力を分けるかは実装前に決める。
- 逆向きの [crane → Duck の制御指令束](../common/control_packet.md#duck向けの制御指令束実装待ち) は、そのヘッダのチーム色で区別する。そのチーム色を、所属が不明な CM4 帰還の補完には使わない。

## 採否の確認

- **計算の一致**：同じ追跡・帰還の列を、同じ時刻・同じ集約窓で旧経路と新経路から入力し、crane の採用・棄却、異常件数、計算結果が一致することを確認する。帰還の実長は正常な128バイトに加え、127・129バイトを試す。
- **配送による差**：crane は10 msごとに届いた帰還を集約する。例えば速度0と2が別の周期に届けば0→2、同じ周期に届けば平均1になり得る。周期の境界をまたぐ入力で、帰還時刻を保持していても配送の遅れで差が出ることを計測する。計算の一致とは別に、許容する遅延と出力差を新方式を有効にする前に決める。
- **自分対自分**：黄と青の crane を同時に動かし、異なる値を持つ黄0・青0の帰還を交互に、また同じメッセージにも入れる。各 crane が自チームの値だけを使い、片側の帰還が途切れたとき、相手側の帰還では鮮度が更新されないことを確認する。所属が確定できない帰還を捨てても、追跡は両側に届くことを確認する。
- 帰還なし、追跡なし、機体番号0、同一機体の複数帰還、古い時刻、不正な帰還、欠落・重複を試す。既存の SSL 受信側にも従来の配信が届くことを確認する。
- 通信方式、時刻の揃え方、送信のまとめ方、欠落・重複の扱いは実装前に確定する。UDP を選ぶ場合は、追跡に全機体の帰還が重なった際のパケットサイズも測る。アドレス、ポート、配備時の値はここでは定めない。

現行の照合先は crane の [機体帰還の受信](https://github.com/ibis-ssl/crane/blob/c986d2682aa14f0eac43b2765c7eeddcb932c2ba/crane_robot_receiver/src/robot_receiver_node.cpp)、[帰還の集約](https://github.com/ibis-ssl/crane/blob/c986d2682aa14f0eac43b2765c7eeddcb932c2ba/crane_robot_receiver/include/crane_robot_receiver/robot_feedback_aggregation.hpp)、[世界モデルへの取り込み](https://github.com/ibis-ssl/crane/blob/c986d2682aa14f0eac43b2765c7eeddcb932c2ba/crane_world_model_publisher/src/world_model_data_provider.cpp)。この案では実機・結合試験は行っていない。
