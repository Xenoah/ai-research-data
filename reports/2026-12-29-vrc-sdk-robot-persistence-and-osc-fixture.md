# VRChatの補助センサーを保存後に検証する

2026-12-29 JST ・ 実装 `de2e954a6e7c58d1bf9a441d5a8aa9b0f475e54d` ・ 隔離ブランチ `review/observed-autonomy`

## 結論

K16で公式SDK Robotを複製し、別のUnityプロセスで保存済みの7本と21項目を確認した。実際のVRChatクライアントには接続していない。現用の補助センサーは引き続き無効。未確認の補助センサーを歩行許可に使わない。

## 実機でのSDK確認

Unity 2022.3.22f1、SDK 3.10.7、VRCRaycast 1.1、専用のK16-Avatar-SDK-Checkを使用。先行する4学習の終了状態がcompletedで、全プロセス終了とfinal.json保存を確認した。両バッチは直列で実行した。

| 実行 | 終了コード | 秒 | Unity本体のピーク作業メモリ MiB | サンプル中の空きRAM最小 MiB | C#エラー |
|---|---:|---:|---:|---:|---:|
| 公式Robotから別シーン生成 | 0 | 216 | 1432 | 3123 | 0 |
| 保存物を別プロセスで再検証 | 0 | 44 | 1404 | 3788 | 0 |

時間はプロセス起動から終了までの概数。メモリはプロセス照会とOSのサンプル値で、子プロセス分はUnity本体に含まない。既存シェーダーのエディターに未使用変数の警告あり。

- 初回は `XRAY_CALIBRATION_CONFIG_OK`、再読込は `XRAY_SAVED_SCENE_VERIFIED` が成立。
- 単一のSDK Robot、前方系3本と下方系4本、各センサーの有効性、方向・距離・ルート、HitWorlds、SnapToEndを検査。21項目はHitがBool、RatioとDistanceがFloat。Expressionは保存とネット同期が無効。FX側も名前・型・初期値を照合した。
- 生成前にハッシュを採った元のRobot用シーン2件を含む206ファイルは、生成後・再読込後とも差分0。別パッケージのサンプルシーン1件は生成前のハッシュ対象外。更新時刻は生成前で、再読込の前後のみハッシュ一致を確認した。

## 模擬OSCの鮮度

通信は自己完結した一時ポート間のIPv4ループバック。前方1本のHit 4件、Ratio 7件、Distance 7件を型付きUDPで送受信し、既存の照合器に接続した。時刻、OSCQuery相当の値、Distanceの期待値は合成。実際のAnimator値や実通信遅延を測ったものではない。

| 合成条件 | 判定数 | HitとRatioの両方が150 ms以内 | 保留 |
|---|---:|---:|---:|
| 初回hit、miss、別距離hit | 3 | 3 | 0 |
| 静止無通信 | 1 | 0 | 1 |
| Hit固定、Ratioのみ更新。Hitから149・150・151 ms | 3 | 2 | 1 |
| 新しい対照、画面変更、アバター変更 | 3 | 1 | 2 |
| 計 | 10 | 6 | 4 |

Distance照合の不一致0/10。missを通行可と扱った件数0/1。未校正での許可増加0/10、古い世代の採用0/2。模擬校正下の危険拒否4件。意図的に境界と世代変更を含むため、6/10を実センサーの可用率に外挿できない。

## 再現と次の試験

1. 同じSDKの未使用専用プロジェクトで元資産を記録し、`AVATAR-RAYCAST.md` の2段階手順を使う。`-batchmode -nographics -quit -job-worker-count 2` に対し初回は `-executeMethod AgentAvatarRaycastCalibration.BuildCalibration`、次回は `-executeMethod VerifyRobotRaycastScene.VerifySaved`。既存の生成先は上書きしない。
2. `python -B -m unittest test_avatar_raycast test_hybrid_localisation test_osc_velocity_odometry test_terrain_guard` で起点 `df6e517` の26件と隔離版の37件が成功。過去の26件の選定記録がないため今回の対象を明示した。
3. `python -B -m unittest test_ray_fixture_check` で6件成功。`python -B ray_fixture_check.py` で集計を再現できる。隔離版の全選定試験316件には37件と6件を含む。
4. 実行中のVRChatは1クライアントのみ。別の承認済み試験環境がなく、Build & Test、アバター切替、実AnimatorとOSCの一致、実測150 ms可用率、実際の歩行・停止は未検証。次は現用を変更しない専用クライアントでWorld-onlyの1本に絞り、既知コライダー、静止、miss、別距離、Ratio単独変化、アバター切替を順に測る。

公開・アップロード・学習の再開・操作入力は行っていない。
