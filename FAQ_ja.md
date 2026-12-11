# Judgment Transfer SE100版の開発者向けQ&A

公開版 `1.0.98-se100.40` の設計、実装、運用に関する35問です。実機・開発機の結果には、それぞれの版と計測条件を記載しています。

[SE100版の概要](README_ja.md) · [構成図と実装](ARCHITECTURE_ja.md) · [導入ガイド](README-SE100-Application-JA.md) · [検証結果](VERIFICATION_ja.md)

## 目次

- [製品の設計](#overview)（Q01–Q03）
- [資料を読んで質問を返すまで](#initial-review)（Q04–Q08）
- [原本から追跡できる情報を作る](#evidence)（Q09–Q12）
- [条件案を確定し、同じ案件で試す](#approval)（Q13–Q17）
- [4件の出張経費と業務委託料](#demo)（Q18–Q22）
- [SE100内で推論・保存・照会する](#local-runtime)（Q23–Q27）
- [保存した原本・承認・判定を守る](#recovery)（Q28–Q31）
- [性能と検証結果](#verification)（Q32–Q35）

<a name="overview"></a>

## 製品の設計

<a name="q01"></a>

### Q01. Judgment Transferは、どの業務の何を整理する仕組みですか？

**手順書・録画・担当者の説明から、必要な情報、条件ごとの対応、人に確認する例外を整理します。**

資料だけでは判断できない点を担当者に尋ね、補足を根拠として残します。責任者が条件を承認すれば、同じ案件を使って判断が変わる範囲を検証できます。出張経費と委託料の請求確認は、この使い方を示す二つの題材です。

参照　[日本語ガイド](README_ja.md) · [構成と実装](ARCHITECTURE_ja.md)

<a name="q02"></a>

### Q02. 初回に不足や質問を返す処理はSQLですか？

**Pythonが原文に番号を振り、OpenVINO上のQwenが根拠の候補と質問をJSONで返します。**

入力は業務目的と番号付きの原文です。Pythonは出力形式と参照番号を検査し、原本から引用を取り直して返します。資料の整理、条件の承認、案件判定はそれぞれ独立した操作です。SE100版の保存先は[Q25](#q25)に記載しています。

参照　[初回整理の実装](https://github.com/solidfdn/judgment-transfer-se100/blob/08109a18ac821d109fa4c9fb6c301f458f99b8a5/app/adapters/local_ov.py#L800-L869) · [根拠を確かめる処理](https://github.com/solidfdn/judgment-transfer-se100/blob/08109a18ac821d109fa4c9fb6c301f458f99b8a5/app/requirements_review.py#L119-L170)

<a name="q03"></a>

### Q03. 何を基準に、手順書の不足を見つけますか？

**業務目的に沿って六つの観点を確認し、回答によって次の対応が変わる不足や矛盾を質問にします。**

観点は「目的と対象範囲」「必要な情報」「作業手順」「判断条件と理由」「例外と人への確認」「完了の条件」です。たとえば「不足資料を依頼する」と書かれていても、その資料が届くまで誰が何を待つかが分からなければ、確認事項になります。

参照　[初回整理の実装](https://github.com/solidfdn/judgment-transfer-se100/blob/08109a18ac821d109fa4c9fb6c301f458f99b8a5/app/adapters/local_ov.py#L800-L869)

<a name="initial-review"></a>

## 資料を読んで質問を返すまで

<a name="q04"></a>

### Q04. モデルが返すJSONには何が入りますか？

**初回整理では、6観点の参照番号 `c` と、追加で聞く質問の配列 `q` を返します。**

`c` は6整数で、原文の番号は1から始まり、0は根拠を特定できない状態です。`q` の `a` は観点番号、`s` は根拠番号の配列、`t` は質問文です。各区間の生成は最大3問です。実装は区間外の番号を拒否し、重複を除き、矛盾の質問を先にして最大5問を返します。

参照　[初回整理の実装](https://github.com/solidfdn/judgment-transfer-se100/blob/08109a18ac821d109fa4c9fb6c301f458f99b8a5/app/adapters/local_ov.py#L800-L869) · [JSON出力の検査](https://github.com/solidfdn/judgment-transfer-se100/blob/08109a18ac821d109fa4c9fb6c301f458f99b8a5/app/adapters/local_ov.py#L740-L788)

<a name="q05"></a>

### Q05. 定型チェックリストで、どの業務にも同じ質問をしていますか？

**共通なのは六つの観点です。通常の資料では、業務目的と原文を入力にして、個別の質問を生成します。**

手順に書いてある答えは重ねて聞かず、判断や引継ぎに影響する問いを出すよう指示しています。公開実装には同梱スターターの特定資料に一致したときに既知の整理結果を返す経路もあります。独自の資料で確認する場合は、新しい業務に原本を登録します。

参照　[初回整理の実装](https://github.com/solidfdn/judgment-transfer-se100/blob/08109a18ac821d109fa4c9fb6c301f458f99b8a5/app/adapters/local_ov.py#L800-L869) · [接続とバックアップ](README-SE100-Workspace-JA.md)

<a name="q06"></a>

### Q06. 資料に書かれていない場合と、資料が互いに矛盾する場合は？

**未記載は要確認とし、同じ条件で対応が食い違う場合は両方の根拠を示して採用する条件を尋ねます。**

検証では、書面の2行目と録画の1.00〜1.75秒に異なる指示があり、自動起案を停止しました。担当者が録画の例外を選び、責任者が承認すると、該当案件が確認待ちに進みました。

参照　[初回整理の実装](https://github.com/solidfdn/judgment-transfer-se100/blob/08109a18ac821d109fa4c9fb6c301f458f99b8a5/app/adapters/local_ov.py#L800-L869) · [資料の矛盾の検証](https://github.com/solidfdn/judgment-transfer-se100/blob/08109a18ac821d109fa4c9fb6c301f458f99b8a5/verify-source-conflict.py)

<a name="q07"></a>

### Q07. 担当者が回答すると、次の整理にどう反映されますか？

**「説明を追加する」で回答を資料として保存し、業務を再整理すると元の資料と合わせて参照できます。**

宿泊費デモの収録時（SE100版 `.36`）には「追加資料が届くまでは確認待ちとし、上長には回しません。」と補足しました。該当原文を特定できた観点は6項目中2から4になり、確認事項が3件残りました。この件数は収録した1回の結果です。

参照　[接続とバックアップ](README-SE100-Workspace-JA.md) · [根拠を確かめる処理](https://github.com/solidfdn/judgment-transfer-se100/blob/08109a18ac821d109fa4c9fb6c301f458f99b8a5/app/requirements_review.py#L119-L170)

<a name="q08"></a>

### Q08. 長い規程はどう扱いますか？

**初回整理では根拠が11,000文字または220箇所を超えると、原文番号を維持して区間に分けます。**

各区間は7,000文字・130箇所を目安にまとめ、区間ごとに検証した結果を統合します。案件の読取り1回では11,000文字・220箇所を上限とします。アップロードの容量上限は[Q09](#q09)のとおりです。

参照　[初回整理の実装](https://github.com/solidfdn/judgment-transfer-se100/blob/08109a18ac821d109fa4c9fb6c301f458f99b8a5/app/adapters/local_ov.py#L800-L869) · [構成と実装](ARCHITECTURE_ja.md)

<a name="evidence"></a>

## 原本から追跡できる情報を作る

<a name="q09"></a>

### Q09. どの資料を取り込めますか？ 取り込みの上限は？

**業務資料は30点・合計100 MiBまでです。案件資料は1案件10点・1回20 MiB、1業務100案件・合計100 MiBまでです。**

スキャンだけのPDFは、対象頁をPNGまたはJPEGとして登録できます。

| 種類 | 1ファイルの条件 |
| --- | --- |
| TXT | UTF-8・1 MiBまで |
| PDF | テキスト抽出可・暗号化なし・1〜100ページ・5 MiBまで |
| PNG／JPEG | 2 MiB・1,600万画素まで |
| MP4 | 映像トラック付き・60秒・10 MiBまで |

参照　[接続とバックアップ](README-SE100-Workspace-JA.md) · [構成と実装](ARCHITECTURE_ja.md)

<a name="q10"></a>

### Q10. 画像・録画・担当者の音声入力は、どこで処理しますか？

**画像の文字はTesseract、録画はFFmpegで映像と音声を取り出し、画面をOCR、発話をWhisperで読み取ります。**

録画は3秒間隔の画面に加え、毎秒4回の変化検出から最大12画面を補います。任意の視覚モデルは最大3画面を説明します。入力欄の音声入力はローカルのWhisper Baseで日英の発話を文字にし、担当者が確認して登録します。

参照　[構成と実装](ARCHITECTURE_ja.md) · [メディア取り込み](https://github.com/solidfdn/judgment-transfer-se100/blob/08109a18ac821d109fa4c9fb6c301f458f99b8a5/app/adapters/local_media.py) · [音声入力](https://github.com/solidfdn/judgment-transfer-se100/blob/08109a18ac821d109fa4c9fb6c301f458f99b8a5/app/local_voice.py)

<a name="q11"></a>

### Q11. モデルが選んだ引用が原本にあることをどう確かめますか？

**アプリが資料IDと位置を使って保存した原本から文面を取り出し、版のハッシュと一緒に返します。**

位置はTXTの行、PDFのページ、画像・録画なら原画像や時刻です。位置を解決できない確認結果は要確認に戻します。OCR・文字起こしの読み違いや、その記載が業務上の根拠になるかは、担当者が原画像・原映像・文脈を確認します。

参照　[原文・引用位置の解決](https://github.com/solidfdn/judgment-transfer-se100/blob/08109a18ac821d109fa4c9fb6c301f458f99b8a5/app/adapters/source_locations.py#L107) · [根拠を確かめる処理](https://github.com/solidfdn/judgment-transfer-se100/blob/08109a18ac821d109fa4c9fb6c301f458f99b8a5/app/requirements_review.py#L119-L170)

<a name="q12"></a>

### Q12. 実際に値がゼロの案件と、値が分からない案件は？

**原本に記載された0は数値として扱い、未記載・未確定は空欄として扱います。**

案件読取りは指定項目ごとに値と引用を候補として返します。同じ項目の値が資料間で異なる場合は原本を並べ、担当者が確認します。確認できない値は空欄のまま確定できます。承認済みの条件にその値が必要であれば保留します。

参照　[案件原本の読取り・確定](https://github.com/solidfdn/judgment-transfer-se100/blob/08109a18ac821d109fa4c9fb6c301f458f99b8a5/app/case_intake.py) · [優先順位と条件評価](https://github.com/solidfdn/judgment-transfer-se100/blob/08109a18ac821d109fa4c9fb6c301f458f99b8a5/app/core/models.py#L124-L182)

<a name="approval"></a>

## 条件案を確定し、同じ案件で試す

<a name="q13"></a>

### Q13. OpenVINOは、判断条件案の作成にも使いますか？

**使います。Qwenが必要な項目、次の対応、条件の組合せを、原文の参照とともに候補として返します。**

実装は項目の型、既知の処理先、条件式、引用位置を検査し、原文に結び付いた案を組み立てます。人が確認した後で、責任者にその版の承認を求めます。初回整理の質問と、実際に案件に適用できる判断条件案は別の出力です。

参照　[判断条件の起案](https://github.com/solidfdn/judgment-transfer-se100/blob/08109a18ac821d109fa4c9fb6c301f458f99b8a5/app/adapters/local_draft.py#L337) · [構成と実装](ARCHITECTURE_ja.md) · [責任者承認](https://github.com/solidfdn/judgment-transfer-se100/blob/08109a18ac821d109fa4c9fb6c301f458f99b8a5/app/responsible_approval.py)

<a name="q14"></a>

### Q14. 誰が何を確認・承認しますか？

**担当者が資料・案件の値・条件案を確認し、責任者が判断条件の版を承認します。**

出張経費デモでは、条件承認後に書類確認を終えた案件を上長へ回せることを示します。経費精算の可否は、引き続き上長が判断します。

参照　[責任者承認](https://github.com/solidfdn/judgment-transfer-se100/blob/08109a18ac821d109fa4c9fb6c301f458f99b8a5/app/responsible_approval.py) · [日本語ガイド](README_ja.md)

<a name="q15"></a>

### Q15. 承認後の判定は、毎回LLMに判断させますか？

**モデル呼び出しは0回です。確認済みの案件情報と開始状態を、承認済みの条件式に適用します。**

ルールを優先順に評価します。評価中の優先度で条件の真偽が不明なら保留し、同じ優先度で異なる処理先が該当しても保留します。合致した条件のID、根拠、処理先を記録し、保留理由は該当した状況とともに返します。

参照　[承認済み条件の実行](https://github.com/solidfdn/judgment-transfer-se100/blob/08109a18ac821d109fa4c9fb6c301f458f99b8a5/app/approved_execution.py) · [優先順位と条件評価](https://github.com/solidfdn/judgment-transfer-se100/blob/08109a18ac821d109fa4c9fb6c301f458f99b8a5/app/core/models.py#L124-L182)

<a name="q16"></a>

### Q16. 資料や条件を更新したら、過去の承認はどうなりますか？

**承認は条件案と根拠資料の版に結び付きます。変更後の条件を適用するには新しい版で承認します。**

承認時に業務の版、対象の条件案、資料IDとハッシュを照合します。承認操作中に前提が変わる場合も保存時に検出します。過去の判定では、当時の条件と原本、引用位置を履歴から開けます。

参照　[責任者承認](https://github.com/solidfdn/judgment-transfer-se100/blob/08109a18ac821d109fa4c9fb6c301f458f99b8a5/app/responsible_approval.py) · [資料改版の検証](https://github.com/solidfdn/judgment-transfer-se100/blob/08109a18ac821d109fa4c9fb6c301f458f99b8a5/verify-source-revision.py)

<a name="q17"></a>

### Q17. 承認前後の判断の差を、条件の差として説明できますか？

**同じ案件と入力データ、実行条件、元の原本の版を照合したうえで、補足前後を比較します。**

国内出張の最初の4件は申請額と元の資料を共通にします。補足を承認した比較の後で、支払明細の追加や申請額の変更を別の再判定として試します。

参照　[比較条件の照合](https://github.com/solidfdn/judgment-transfer-se100/blob/08109a18ac821d109fa4c9fb6c301f458f99b8a5/app/comparison.py) · [国内出張デモの処理](https://github.com/solidfdn/judgment-transfer-se100/blob/08109a18ac821d109fa4c9fb6c301f458f99b8a5/app/domestic_expense.py) · [開発機の検証記録 .40](verification/se100.40-local-checkout.json)

<a name="demo"></a>

## 4件の出張経費と業務委託料

<a name="q18"></a>

### Q18. 4人の案件に、同じ判断条件を適用すると何が変わりますか？

**4件の入力をそろえた比較では、麗 登さんだけが、経費担当者への確認から書類確認完了・上長承認待ちへ進みます。**

| 案件 | 申請額 | 補足・承認後の次の対応 |
| --- | --- | --- |
| 引 輝美 | 16,400円 | 会社宛て領収書。上長承認待ちを維持 |
| 麗 登 | 18,600円 | 本人の立替を確認。上長承認待ちへ |
| 永 愛 | 18,600円 | 本人支払の根拠が不足。支払明細を依頼 |
| 真紅 瑛士 | 21,600円 | 会社の前払いが含まれる。申請額の修正を依頼 |

参照　[日本語ガイド](README_ja.md) · [SE100実機ログ .39](verification/se100.39-device-summary.json) · [開発機の検証記録 .40](verification/se100.40-local-checkout.json)

<a name="q19"></a>

### Q19. 「機内AIで根拠の行を探す」で、誰が手順書の行を選びますか？

**OpenVINOは2人の明細から本人カードの支払額と決済完了の記載を抽出します。該当する手順書の行はアプリが確定します。**

Pythonは明細原文と案件情報に照合して元の手順を適用し、麗さんは6行目、永さんは4行目を版付きで返しました。照合できなければ `PASSAGE_UNVERIFIED` を返します。

参照　[宿泊明細と規程の照合](https://github.com/solidfdn/judgment-transfer-se100/blob/08109a18ac821d109fa4c9fb6c301f458f99b8a5/app/domestic_question.py) · [SE100実機ログ .39](verification/se100.39-device-summary.json)

<a name="q20"></a>

### Q20. 資料を足す場合と、申請額を1円だけ変える場合で何を試していますか？

**永さんの支払明細を追加すると保留が解け、麗さんの申請額を18,601円に変えると修正依頼になります。**

麗さんは原本の支払額18,600円を維持し、申請額だけを変えます。いずれも4件の承認前後比較（[Q18](#q18)）の後に行う再判定です。

参照　[国内出張デモの処理](https://github.com/solidfdn/judgment-transfer-se100/blob/08109a18ac821d109fa4c9fb6c301f458f99b8a5/app/domestic_expense.py) · [開発機の検証記録 .40](verification/se100.40-local-checkout.json)

<a name="q21"></a>

### Q21. 「申請額は」「保留した理由は」と聞くたびに推論しますか？

**保存済みの対象案件・申請額・保留理由に対応する質問は、保存記録を直接照会できます。**

その経路は応答の `method` が `record_lookup` で、モデルの呼び出しはありません。実機検証で測定した同梱記録への2問はこの経路です。新しい原本の読取りや、[Q19](#q19)の明細照合とは処理経路が異なります。

参照　[比較結果の照会](https://github.com/solidfdn/judgment-transfer-se100/blob/08109a18ac821d109fa4c9fb6c301f458f99b8a5/app/comparison_answer.py) · [検証結果と再現方法](VERIFICATION_ja.md)

<a name="q22"></a>

### Q22. 契約書の「日割り」から、税務・会計上の規則まで推定しますか？

**今回の契約で業務担当者が明示した計算方法と、金額不一致のときの扱いを要件として記録します。**

契約期間は2026年11月16日〜翌年4月30日。11月分は初日・末日を含む15日分で、90,000円×15日÷30日＝45,000円。1円未満は切り捨てます。不一致なら経理が根拠と差額を取引先に伝え、回答または訂正請求書を待ちます。

業務要件整理デモの収録時の例です（SE100版 `.36`）。

参照　[接続とバックアップ](README-SE100-Workspace-JA.md)

<a name="local-runtime"></a>

## SE100内で推論・保存・照会する

<a name="q23"></a>

### Q23. SE100で、どのモデルをどこで動かしていますか？

**OpenVINO GenAIのLLMPipelineを使い、Qwen2.5-7B-Instruct INT4をSE100のCPUで実行します。**

公開版はOpenVINO GenAI 2026.4.1.0を指定し、資料整理、情報抽出、条件案作成で機内推論を使います。実機構成はIntel Core Ultra 5 225H・メモリ32 GB、Ubuntu Server 24.04 LTSです。モデルと依存物は事前に配置します。

参照　[日本語ガイド](README_ja.md) · [OpenVINO推論ワーカー](https://github.com/solidfdn/judgment-transfer-se100/blob/08109a18ac821d109fa4c9fb6c301f458f99b8a5/app/adapters/local_ov.py#L559-L686) · [導入・更新手順](README-SE100-Application-JA.md)

<a name="q24"></a>

### Q24. ブラウザからモデルまでの通信経路は？

**Windowsのブラウザはループバックの8090番に接続し、OpenSSHの転送を経てSE100のUnixソケット上のアプリを開きます。**

SE100ではFlask・Gunicornをsystemdで起動し、サービスに `PrivateNetwork=yes` を設定します。サービスから見えるインターフェースが `lo` のみであることを起動時に確認します。モデル・依存物の準備後は、WindowsとSE100の間で利用を完結できます。

参照　[構成と実装](ARCHITECTURE_ja.md) · [接続とバックアップ](README-SE100-Workspace-JA.md)

<a name="q25"></a>

### Q25. 標準構成のSQLデータベースと、保存の一貫性はどうなっていますか？

**標準構成はローカルのファイル保存です。原本は `blobs/`、案件・条件の版・承認・判定の状態は `state.json` を使います。**

更新はファイルロックで直列化し、一時ファイルへ書き出して `fsync` 後に置き換えます。推論は状態更新のロック外で行います。既定のデータディレクトリは `~/.local/share/jt-se100-workspace/` です。

参照　[ローカル保存](https://github.com/solidfdn/judgment-transfer-se100/blob/08109a18ac821d109fa4c9fb6c301f458f99b8a5/app/storage/repository.py#L15-L74) · [構成と実装](ARCHITECTURE_ja.md)

<a name="q26"></a>

### Q26. 別のPCやブラウザでも、自分の保存済み業務は見えますか？

**保存済み業務の再開は、元の接続URLと同じブラウザプロファイルを使います。**

ワークスペースの所有者は署名済みのブラウザCookieで識別し、SSH接続はSE100のアカウントで認証します。バックアップにはサービス側の署名鍵が含まれます。Cookieはブラウザ側にあり、画面上で記録する承認者名は業務記録に使います。

参照　[接続とバックアップ](README-SE100-Workspace-JA.md) · [責任者承認](https://github.com/solidfdn/judgment-transfer-se100/blob/08109a18ac821d109fa4c9fb6c301f458f99b8a5/app/responsible_approval.py)

<a name="q27"></a>

### Q27. 推論が重なった場合と、タイムアウト時は？

**推論ワーカーは同時呼び出しを制御し、処理中の競合は `MODEL_BUSY` を返します。**

国内出張の根拠行を探す推論は、.39以降、初回のモデル起動を含めて約60秒の待機上限です。一般の機内推論は別の設定で、ワーカー呼出しの既定は175秒です。ワーカーが時間内に応答しなければ終了し、保存済みの資料から再試行できます。

参照　[OpenVINO推論ワーカー](https://github.com/solidfdn/judgment-transfer-se100/blob/08109a18ac821d109fa4c9fb6c301f458f99b8a5/app/adapters/local_ov.py#L559-L686) · [宿泊明細と規程の照合](https://github.com/solidfdn/judgment-transfer-se100/blob/08109a18ac821d109fa4c9fb6c301f458f99b8a5/app/domestic_question.py) · [資料整理ジョブ](https://github.com/solidfdn/judgment-transfer-se100/blob/08109a18ac821d109fa4c9fb6c301f458f99b8a5/app/review_jobs.py)

<a name="recovery"></a>

## 保存した原本・承認・判定を守る

<a name="q28"></a>

### Q28. 処理中に閉じたり、同じ資料で押し直したりしたら？

**資料整理の受付と処理状態を保存し、作業画面を開き直して同じ受付の進捗を確認できます。**

処理ワーカーは期限付きでジョブの実行権を取り、区間ごとの検証結果を保存します。同じ要求の再送は受付キーと入力内容を照合します。実行中に目的や資料の版が変わった場合は、古い結果で上書きできないよう確定時に検査します。

参照　[資料整理ジョブ](https://github.com/solidfdn/judgment-transfer-se100/blob/08109a18ac821d109fa4c9fb6c301f458f99b8a5/app/review_jobs.py)

<a name="q29"></a>

### Q29. 電源断の後、どこまで回復できたことを確認しましたか？

**SE100実機の .33 で、50件の判定確定後に電源断を起こし、再起動から作業を再開して100件を確定しました。**

業務資料30点・100 MiBと案件原本100点の計130点を復元し、承認記録を開き直しました。最終結果は承認に回せる案件50件・修正依頼50件で、受付番号は重複なく100件発行され、起動IDの変化も確認できました。

参照　[電源断試験 .33](verification/se100.33-power-cut.json)

<a name="q30"></a>

### Q30. 機器を交換した場合に、何をバックアップ・復元しますか？

**原本・承認・判定・署名鍵が入ったデータディレクトリを、サービスを止めてバックアップします。**

交換機に同じアプリ版とモデルを用意し、アーカイブをSHA-256で確認して復元します。元のブラウザプロファイルと同じ接続URLから、業務一覧、承認履歴、当時の原本を開いて確認します。独自の `JT_DATA` を指定している場合は、その実パスを対象にします。

参照　[接続とバックアップ](README-SE100-Workspace-JA.md)

<a name="q31"></a>

### Q31. 起動は通ったが、機内AIや音声入力の検証が落ちた場合は？

**公開 .40 の更新では、稼働版、機内AI、音声、ヘルプ、国内出張の判定まで検証し、失敗した場合は更新前のファイルとサービスを復元します。**

`readiness` で保存領域と依存物を確認し、実際の推論は `device_acceptance.py` で検証します。更新後の合否や版はスクリプト出力で確認します。起動自体を調べる場合は、サービスの状態と `journalctl` のログを確認します。

参照　[導入・更新手順](README-SE100-Application-JA.md) · [検証結果と再現方法](VERIFICATION_ja.md)

<a name="verification"></a>

## 性能と検証結果

<a name="q32"></a>

### Q32. 資料の読取りや保存記録の照会に、どのくらいかかりますか？

**SE100実機の `.39` では2件の明細照合に40.063秒、`.20` では保存記録の照会に91〜94 msでした。**

| 環境・版 | 測定した処理 | 時間 |
| --- | --- | --- |
| SE100・導入前 | CPUモデルの読込／短い回答の生成（上限80トークン） | 2.3秒／16.5秒 |
| SE100・.20 | 保存記録の保留理由／申請額（各1回、Unixソケット） | 94 ms／91 ms |
| SE100・.39 | 2人の明細を読む機内AI処理のトレース | 40.063秒 |
| Linux開発機・.40 | 同じ明細照合の機内AI処理（HTTPループバック） | 23.424秒 |

計測範囲は表に示した処理です。初回整理全体の所要時間は資料の読取りや推論する区間の数で変わります。

参照　[検証結果と再現方法](VERIFICATION_ja.md) · [SE100実機ログ .39](verification/se100.39-device-summary.json) · [開発機の検証記録 .40](verification/se100.40-local-checkout.json)

<a name="q33"></a>

### Q33. 別のSE100で同じ検証を再現するには？

**稼働版とコード識別値を照合し、同じ配布元の実機確認スクリプトを実行します。**

稼働中のアプリの配置先で次を実行すると、国内出張4件の判定、該当する規程の行、原本19点、日英の音声入力、ヘルプを検査します。出力の `version`、`code_hash`、`live_model.status` を検証記録と見比べます。

```bash
python3 device_acceptance.py . /run/jt-se100-workspace/jt.sock
```

参照　[実機確認スクリプト](https://github.com/solidfdn/judgment-transfer-se100/blob/08109a18ac821d109fa4c9fb6c301f458f99b8a5/device_acceptance.py) · [検証結果と再現方法](VERIFICATION_ja.md) · [公開版の CODE_HASH](https://github.com/solidfdn/judgment-transfer-se100/blob/08109a18ac821d109fa4c9fb6c301f458f99b8a5/CODE_HASH)

<a name="q34"></a>

### Q34. 版ごとに、どこまでの検証結果を示せますか？

**実機では .33 の電源断復旧と .39 の機内AI・日英音声・ヘルプを、公開 .40 ではLinux開発機での新規配置の再検証を示せます。**

公開 .40 のログには、4件の比較、追加明細による保留解除、変更額の差し戻し、承認・原本の再表示が記録されています。対象機の稼働状態は `version` と `code_hash` を含む検証出力で確認できます。

参照　[電源断試験 .33](verification/se100.33-power-cut.json) · [SE100実機ログ .39](verification/se100.39-device-summary.json) · [開発機の検証記録 .40](verification/se100.40-local-checkout.json)

<a name="q35"></a>

### Q35. 原本の読取りは、どんな正解データで確認しましたか？

**日英16件の原本を使い、記載のある74項目と記載のない6項目で、候補と空欄の扱いを確かめました。**

記載がある項目は4項目を自動入力し、70項目を引用付きの候補として提示しました。記載のない6項目は空欄を維持しました。初回の質問は、収録に使った業務で、回答を補足すると次の対応を明記できるかを確認しています（[Q07](#q07)・[Q22](#q22)）。

参照　[検証結果と再現方法](VERIFICATION_ja.md)
