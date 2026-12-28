# market-runner

非公開リポジトリ `ichiro-labs/market-dashboard` の定時処理を動かすための実行用リポジトリです。
コードとデータは非公開側にあり、ここには実行の設定（`.github/workflows/`）だけを置いています。
処理のログと結果は非公開側に保存し、このリポジトリの実行ログには中身を出しません。

- `pullback.yml` 押し目トラッカー（GAS から 17 時台に起動。予備は 16:40）
- `breakout.yml` 抵抗線ブレイク（52週高値）
- `screening.yml` 朝の好材料スクリーニング
- `demo_report.yml` デモトレードの月次レポート
- `weekly.yml` 週次データ
- `run.yml` 手動・分析用。`requests/run.txt` を push して起動
