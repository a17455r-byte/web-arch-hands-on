# ワークブック

研修参加者向けの手元資料です。印刷またはプロジェクターで表示しながら使います。

## ファイル一覧

| ファイル | 対象 | 内容 |
|---|---|---|
| `day1.md` | QA・FR共通 | Webアプリの仕組み、3つのアーキテクチャの概観 |
| `day2_qa.md` | QAトラック | Postmanを使ったAPIテスト、JWT認証の確認 |
| `day2_fr.md` | FRトラック | React SPAの構築、APIとの接続 |
| `day3_qa.md` | QAトラック | テストケースの設計・作成 |
| `day3_fr.md` | FRトラック | SSRとSPAの比較、Next.jsとの違い |
| `day3b_common.md` | QA・FR共通 | ハイブリッド構成（task-hybrid）の理解 |
| `capstone_register.md` | FRトラック | 総仕上げ：ユーザー登録機能を3つのアーキテクチャで実装 |

## 使い分け

- **Day 1〜3** は研修の進行に合わせて順番に使います
- **capstone_register.md** は Day 3 修了後の発展課題です。期間の制限はなく、しっかり理解することを優先してください

## 参照アプリ

| アプリ | 起動方法 | ポート |
|---|---|---|
| task-api | `./gradlew bootRun` | 8080 |
| task-spa | `npm run dev` | 5173 |
| task-app | `npm run dev` | 3000 |
| task-hybrid | `npm run dev` | 3000 |

> task-spa は task-api が先に起動していることが必要です。
