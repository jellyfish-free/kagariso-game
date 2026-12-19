v1.0.14 更新手順
1. D1をバックアップ。migrations/update-v1.0.14.sql を既存DBに実行。
2. worker/src/index.js を既存Workerへ反映。バインディングとCronは維持。
3. index.html と script.js をGitHubのルートに上書き。画像や他ファイルは維持。
4. 管理画面 NPC管理 → 生活観測。両NPC、日付変更、日記、既存機能を確認。
既存データの削除・初期化なし。通信失敗はAI.runの例外のみ、全体集計。
本番D1未接続のため実環境テストが必要。
