# Judgment Transfer for Lenovo ThinkEdge SE100

**ソリファン合同会社（SOLIFAN） ｜ `1.0.98-se100.40`**

担当者の判断を、根拠のある条件として引き継ぐためのオンプレミス版です。手順書と案件資料を読み、記載が足りない条件を担当者に尋ねます。担当者が説明を補い、責任者が条件を承認すると、同じ案件で補足前後の対応を比較できます。

**[日本語ガイド](README_ja.md) · [English guide](README_en.md) · [開発者向けQ&A](FAQ_ja.md)**

## 国内出張経費のデモ

本人宛ての領収書が届いたとき、経費担当者は何を確認すれば上長に回せるでしょうか。SE100の日本語トップで「4人の出張経費精算デモを開く」を選ぶと、4人の申請とそれぞれの原本が表示されます。SSHトンネル接続中のPCでは `http://localhost:8090/demo/domestic-expense` からも開けます。

同じ18,600円の申請でも、麗 登さんは本人の決済と立替額を明細で確認でき、条件の承認後に書類確認が完了します。永 愛さんには支払明細の追加が必要です。経費精算の可否は、引き続き上長が判断します。

![SE100版で本人のカード支払額と決済状況を比較する画面](screenshots/domestic-payment-comparison-ja.png)

## SE100内の処理

| コンポーネント | 処理 |
| --- | --- |
| OpenVINO GenAI / Qwen2.5-7B INT4（CPU） | 不足条件の確認、資料からの情報抽出、判断条件の起案 |
| Judgment Transfer | 抽出値や引用と原文を照合。国内出張デモでは、照合結果から手順を評価し、該当行を確定 |
| 承認済みルールと記録照会 | 確認済みの案件情報で判定し、根拠を保存。保存済みの申請額・保留理由に答えられる照会はモデル呼び出し0回 |

モデルと依存パッケージを事前に用意すると、推論・承認・判定・記録保存はSE100内で動作します。利用者は同じローカルネットワーク上のPCでSSHトンネルを開き、ブラウザーから操作できます。

## 導入・開発・検証

| 資料 | 日本語 | English |
| --- | --- | --- |
| システム構成と実装 | [構成図](ARCHITECTURE_ja.md) | [Architecture](ARCHITECTURE.md) |
| 導入・更新 | [導入ガイド](README-SE100-Application-JA.md) | [Installation](README-SE100-Application-EN.md) |
| 実機の操作 | [取扱説明書](README-SE100-Workspace-JA.md) | [Operator guide](README-SE100-Workspace-EN.md) |
| 検証 | [検証結果](VERIFICATION_ja.md) | [Verification](VERIFICATION.md) |

[アプリケーションソース](app/) · [国内出張デモの原本](app/fixtures/domestic_expense/) · [`.40` の受入検証コード](device_acceptance.py) · [電源断からの復旧試験記録（`.33`）](verification/se100.33-power-cut.json)

GitHub配布物には、ソースと検証資料を収録しています。機内推論と音声入力に必要なモデルや依存パッケージは、導入ガイドに沿って準備します。取得したソースは、リポジトリのルートで `sha256sum --check --strict PACKAGE.sha256` により照合できます。
