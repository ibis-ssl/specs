# AI・SBC・Mainの連携条件

この文書は各リポジトリの境界で満たす契約をまとめる。craneのROSパラメータ・launch構成・内部クラスの操作はcraneリポジトリ、CM4のCLIと診断は[robots](https://github.com/ibis-ssl/robots/blob/main/doc/overview.md)で管理する。

## 機種ごとの指令経路

| 機種 | craneからSBCへ | SBCからMainへ |
| --- | --- | --- |
| Orion | mode 4の位置目標をCM4で速度に変換する。シミュレーションでは[cm4-sim](simulation.md)が担当する | mode 3をUARTで送る |
| Atlas | Cubie A7Zへ[極座標指令](../common/control_packet.md#atlasの極座標手動操作)を送る。位置目標を使う場合はcraneで速度に変換する | [J15のSPI2](../common/atlas_spi.md)でmode 3またはmode 5 A1を送る。A2はSBCで変換する |

Atlasにmode 4をそのまま送らない。craneで位置目標を変換しても、[運転開始条件と通信途絶時の停止](../common/safety_stop.md#atlasの極座標手動操作)を適用する。[モード別の対応範囲](../common/control_modes.md)と[駆動状態](../common/drive_status.md)を確認する。通信方式と実装への入口は[システム構成](../common/system_overview.md)、基板の配線と試験操作は[Atlas Mainの手順](https://github.com/ibis-ssl/robots/blob/main/atlas/main/doc/atlas_bringup.md)を参照する。

## 送信側の要件

- 指令は[65バイト制御パケット](../common/control_packet.md)として機体別に送る。先頭はCHECK_COUNTERで、機体IDではない。
- 実機の宛先は[ネットワーク仕様](../common/system_overview.md)、simの宛先は[シミュレーション契約](simulation.md#ポート)に従う。
- 最後にビジョンで捉えてからの経過時間と遅延は、uint16の範囲に飽和させて符号化する。未知の観測を経過時間0として送らない。
- Orionの位置制御ゲインは[設定パケット](../common/config_packet.md)を使う。指令本体の予約領域へ相乗りさせない。
- 指令と設定を複数機体へ送る場合は、それぞれの宛先へ送る。設定はsimの共通プロセスに対しては1回でよい。
- Duckへ指令を渡す場合は、[制御指令束](../common/control_packet.md#duck向けの制御指令束実装待ち)を機体別ユニキャストと同じ周期・同じ指令で出す。束の送信失敗でユニキャストを止めない。実装待ち。

## 受信側の要件

OrionとAtlasは[同じ配置で復号](../common/feedback_packet.md#orionとatlasの互換性)する。Atlasでは[機種別の有効項目](../common/feedback_packet.md#atlasの帰還値)だけを利用する。姿勢・位置が欠測のときも通信の受信と制御データの有効性を別々に判定する。

[Atlasの駆動状態](../common/drive_status.md)は位置・姿勢が未取得でも照合する。AIは通知が有効かつ許可ありの場合だけ駆動許可を認識する。

craneと生データデバッグツールは[共通feedback](../common/feedback_packet.md)の配置・単位を使う。位置、速度、yawのバイト位置を個別の旧定義から読み取らない。craneは[購読パケット](../common/feedback_subscription.md)を送ったソケットでunicastを受ける。機体番号を`N`とすると、受信ソケットの既定のbind先は実機で`0.0.0.0:(50100 + N)`、[同一ホストのsim](simulation.md#ポート)で`0.0.0.0:(50900 + N)`となる。受信ポートを変更しても、simulator-cliからCM4相当への入力ポート（既定`50100 + N`）とは分ける。

CM4のmode 4経路では指令カウンタをCM4が採番する。Mainが接続中であることだけではcraneの生存を判断できない。停止責務は[停止判定](../common/safety_stop.md)に従う。

## 対応版の確認

送信器、CM4、Main、PCデコーダ、シミュレータを同じパケット契約へ揃える。設定パケットは[version 2](../common/config_packet.md)なら28バイト、[version 3](../common/motion_control_packets.md#位置制御設定version-3)なら40バイトとの一致、feedbackは共通配置・CRCが必要である。長さが同じでも配置が違う受信実装は適合しない。

この文書は外部リポジトリへの配備済み状態を保証しない。各リポジトリの実装・結合試験・配布タグを確認する。[共通状態パケット](../common/cm4_status_packet.md)への切替は実装待ち。現行の受信には生帰還を使う。

## 仕様変更を取り込むとき

craneとrobotsの各リポジトリで固定したspecsのコミットを確認し、更新候補との差分を読む。特に[指令](../common/control_packet.md)、[設定](../common/config_packet.md)、[帰還](../common/feedback_packet.md)、[購読](../common/feedback_subscription.md)、[停止](../common/safety_stop.md)の変更と、機種別の対応範囲を照合する。

1. 送信側・受信側・シミュレータで必要な変更を特定する。検討案と実装待ちの機能は、参照コミットの更新だけで有効にしない。
2. 変更した項目のバイト列、単位、異常入力・途絶時の挙動を両側で試験する。シミュレータを更新した場合は使用したイメージのタグも記録する。
3. specsのマージ後、各リポジトリで採用するコミットと試験結果を更新PRに記載する。配備前に、運用する組み合わせで差分が残っていないか確認する。
