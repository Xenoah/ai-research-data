# K16 総合操作室と監督付きスキャンの起動検証

2026年12月29日 JST ／ ローカル実装 dff4fa9

## 結果

既存の操作室を再起動せず、同じ LAN ページに15ノードの工程図、更新間隔と表示範囲の設定、観測履歴を追加した。総合入口は Start-K16.cmd。本人が選ぶまで観測、ゲーム操作、モデルの起動を行わない。常時の状態確認はスキャンの監督期限を延長しない。

| 課題 | 条件 | 結果 | 評価の限界 |
| --- | --- | --- | --- |
| 起動先の確認 | K16 実機、既存ショートカット | 5件とも検証側を参照。新規の総合入口もリンク先を確認 | 本人操作による全機能の起動は未確認 |
| 画面登録 | 現セッションの状態を読み取り | 1段階目のみで期限切れ。2段階目の画面が待機 | 画面登録未完。本人の代わりに操作していない |
| スキャン | 実機、同意と進捗の確認 | 開始失敗表示と観測許可0秒を確認。視点0、移動確認0 | 旧版は原因をまとめて表示するため失敗の内訳は不明 |
| 接続・表示 | 現用 LAN の実ブラウザ、09時18分34秒 | 受信表示は接地、OSC 応答4.727 ms、状態取得39 ms。操作要求0 | 単一時点。行動の選択速度、停止速度、P95は未測定 |
| 待受の重複 | K16 実機 | 同じ LAN の待受2件を検出。追加起動・終了なし | 新しい排他制御は隔離ソケットで検証。既存2件の整理は次の通常切替時 |
| 統合ランチャー | 実ファイルの --check と --ui-check | 構築成功、非表示、8機能と独立停止を用意 | 実機緊急停止、実機の再開は未操作 |
| 回帰 | 模擬・一時ファイル・ループバック | 180件中180件合格、22.141秒 | 実ゲームの精度評価を含まない |
| 依頼・停止 | 隔離ブラウザの合成シナリオ | 14要求、16確認段階。通知3種・取消、監督依頼、観測、個別依頼、一時停止、再読込、停止。最終状態 STOPPED。入力なし | 送信先は隔離サーバー。実機停止を示すものではない |

視覚と表示は更新切れ、地図は保存履歴として区別した。Raycast 補助はオフ、深度・メッシュ、モデルの実推論は未測定。実歩行を開始していないため、周回照合、絶対位置精度、全域のカバー率、誤停止率は算出しない。

## 制御と表示

- 操作室と直近100件の画面内履歴に時間による終了はない。画面を閉じると表示履歴は破棄される。
- 画面登録、本人の同意、前面・接続・停止の監視、個別入力の承認と期限は維持する。
- 表示用の新しい通知は、次のサーバー起動から有効。LAN 利用者は固定の依頼を送れる。依頼だけではプログラムも画面取得も開始しない。
- 既存2作業フォルダーは Git 履歴を共有する。両方に固有の管理外データと実行時の参照があるため保持した。

## 再現と次の確認

1. 本体で Start-K16.cmd --check と Start-K16.cmd --ui-check を実行する。
2. 隔離側で次の回帰を実行する。

```
python -B -X utf8 -m unittest test_station_hub test_station_handoff test_station_graph test_scan_owner_entry test_dashboard_lan test_lan_panel_http test_station_hud_reuse test_station_overlay_owner test_station_scan test_station_scan_local test_station_step test_station_stop_only test_station_panel test_station_auto test_station_reset test_station_control test_station_sources test_station_panel_http test_station_server test_station_stop_http test_station_stop_trace test_station_preview
python -B -X utf8 -c "from station_browser_test import run_isolated_lan_panel; print(run_isolated_lan_panel())"
```

3. 次の保守時間に既存の重複待受を通常終了した後、総合入口から1件だけ起動し、LAN の追加通知が本人端末に届くことを確認する。
4. 本人による画面登録・監督許可が成立した場合だけ、同じ短い経路で OSC と視覚の変化を別々に確認する。承認や入力だけでは歩行を加算しない。
