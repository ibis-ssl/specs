# 検討中の方式と評価

[正式仕様](../README.md)の実装状況は各契約を参照する。ここにある候補だけを根拠に送信形式や走行動作を変更しない。

- [ボール基準制御とSPI通信](control_modes.md)
- [共通状態の配信開始条件](cm4_status_packet.md)
- [Atlasの未決事項](atlas_can.md)
- [走行制御の実測と改良](motion_control.md)：実測、機体の同定、加減速の値、Main・BLDCの改良案
- [経路追従の手順案、Main詳細診断とBLDCの変更案](motion_control_packets.md)
- [Orionの速度指令をDuckへ渡す方式](orion_velocity_command.md)：CM4がMainへ送った速度をDuckの予測に使うための通信の比較
