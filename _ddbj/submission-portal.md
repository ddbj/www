---
layout: tabbed_indexed_content
title: Nucleotide Submission
service_name: DDBJ Annotated/Assembled Sequences
category: ddbj
current_tab: submission
lang: ja
related_pages:
  - title: 塩基配列の登録
    url: /ddbj/submission.html
  - title: MSS - Mass Submission System
    url: /ddbj/mss.html
  - title: NSSS (Web版塩基配列登録システム)
    url: /ddbj/web-submission.html
  - title: 登録ファイル形式
    url: /ddbj/file-format.html
  - title: DDBJ アカウント
    url: /ddbj-account.html
---

## 概要  {#outline}

DDBJ への塩基配列データの登録は、[Nucleotide Submission のページ]({{ site.nuc_portal_url }})で行います。新規登録は、ここから開始します。

- 作成済みの登録ファイル（アノテーションファイル（.ann）と FASTA 形式の配列ファイル）をアップロードして登録できます。これまでの [Mass Submission System (MSS)](/ddbj/mss.html) の申し込みフォーム（旧 MSS フォーム）に代わるものです。
- アノテーションなしの真核・原核生物ゲノムなど一部の登録区分では、登録ファイルを作成しなくても、塩基配列ファイル（FASTA）をアップロードし、必要事項を画面で入力するだけで登録手続きが行えます（以前の GGS の機能は、ここに統合されました）。
- 原核生物の自動アノテーションパイプライン [DFAST](https://dfast.ddbj.nig.ac.jp/) の結果を取り込んで登録できます。
- 少数の配列を登録する[NSSS (Web版塩基配列登録システム)](/ddbj/web-submission.html) にも、ここから進めます。

{% include nuc-portal-entry.html lang="ja" heading="Nucleotide Submission のページを開く" short=true %}

## 登録方法を選択する  {#choose}

Nucleotide Submission のページのトップで、お手元のデータに合わせて登録方法を選択します。

| お手元のデータ | トップで選択するもの | 内容 |
|---|---|---|
| 配列ファイル（FASTA）のみ | 「新規に塩基配列の登録を始める」で、登録する配列の種類を選択 | 種類に合ったツールが表示されます。FASTA ファイルをアップロードし、必要事項を入力すると、登録ファイルが作成されます |
| 登録ファイル（.ann と配列ファイル） | [「登録ファイルをアップロード / Mass Submission System (MSS)」]({{ site.nuc_portal_url }}#mss) | ブラウザからアップロードするか、SFTP サーバーに転送したファイルを「SFTP から取り込む」で取り込みます |
| DFAST の解析結果 | 「DFAST のジョブ結果を取り込む」 | DFAST のジョブ ID を指定して取り込みます |

上記に該当せず NSSS で小規模の塩基配列の登録を行う場合には[こちら](/ddbj/web-submission.html)をご参照ください。

「新規に塩基配列の登録を始める」で選択できる配列の種類は次のとおりです。

- 原核生物（細菌・古細菌）のゲノム・プラスミド配列
- 真核生物のゲノム・オルガネラ（葉緑体・ミトコンドリア等）配列
- ウイルス・ファージのゲノム
- 転写産物のアセンブリ配列（TSA）
- マーカー遺伝子（16S rRNA, ITS, COI, rbcL など）
- ヒト個体・ヒト由来配列
- その他の遺伝子（少数の配列）: [NSSS (Web版塩基配列登録システム)](/ddbj/web-submission.html) に進みます

アップロードできるファイルの大きさは、ブラウザからは合計 1 Gbyte まで、SFTP からの取り込みでは塩基配列ファイルが合計 20 Gbyte までです。詳しくは MSS の[登録ファイル送付方法](/ddbj/mss.html#sendfiles)をご覧ください。

## 始める前に準備するもの  {#prepare}

- **DDBJ アカウント**: ログインに必要です。お持ちでない場合は作成してください（[DDBJ アカウント](/ddbj-account.html)）。
- **BioProject ID と BioSample ID**: ゲノムなどの登録では、事前に [D-way](https://ddbj.nig.ac.jp/D-way) で BioProject と BioSample を登録し、ID を取得してください。アノテーションを記載する場合は、BioSample の登録時に locus_tag prefix も予約してください。要否は登録データの種類によって異なります（[BioProject/BioSample ID の要否](/ddbj/mss.html#mssprjtable)）。
- **配列ファイル（FASTA 形式）**、または登録ファイル（[登録ファイル形式](/ddbj/file-format.html)）。

## 登録の流れ  {#flow}

NSSS で登録する場合は、流れが異なります。[NSSS (Web版塩基配列登録システム)](/ddbj/web-submission.html) のページをご覧ください。

1. Nucleotide Submission のページで、目的にあったツールを選び登録ファイルを作成またはあらかじめ作成した登録ファイルをアップロードします。
2. 画面の手順に沿って、コンタクトパーソンと公開予定日の確定、検証結果の確認、登録の申請内容の入力を行い、Submit します。
3. 登録の受付番号（NSUB-ID）が発行され、受付のメールが届きます。
4. 提出されたファイルを査定者がチェックします。修正を依頼された場合は、Nucleotide Submission のページで、該当する Submission の画面から修正したファイルを提出してください。
5. 問題がなければアクセッション番号が発行され、コンタクトパーソンに通知されます。
6. 指定した公開予定日にデータが公開されます。

査定と公開の詳細は、MSS の[査定作業](/ddbj/mss.html#review)と[データ公開](/ddbj/mss.html#publication)をご覧ください。

## 1 回の申し込み（Submission）にまとめられるもの  {#submission}

コンタクトパーソン、データ種別、公開予定日のすべてが同じファイルは、1 つの Submission にまとめて申し込めます。いずれかが異なるファイルは、別々の Submission に分かれます（MSS の[同一 Submission での申し込み条件](/ddbj/mss.html#submission)と同じです）。Submit しないまま 30 日を過ぎたファイルは消去されます。

## DDBJ Validator によるファイルの検証  {#validator}

[DDBJ Validator (Beta)](https://github.com/ddbj/ddbj-validator) は、DDBJ (DNA Data Bank of Japan) に登録するアノテーションファイル（.ann）と塩基配列 FASTA ファイル（.fasta）の構文や整合性を検証・自動修正するためのコマンドラインツールです。
DDBJ の既存チェックツールである jParser による構文チェック、transChecker による CDS アミノ酸翻訳機能に加え、Taxonomy に依存した確認や INSDC Minimal Specifications で定められた要件を検証する機能を提供しています。

- [https://github.com/ddbj/ddbj-validator](https://github.com/ddbj/ddbj-validator)

登録ファイルは、Nucleotide Submission のページにアップロードしたときに自動で検証されます。[DDBJ Validator のレポジトリ](https://github.com/ddbj/ddbj-validator)の手順にしたがって、アップロードの前に手元で確かめることもできます。

## 使い方の手引き  {#guide}

画面の使い方と登録データの種類ごとの手引きは、Nucleotide Submission のページの[はじめての方へ]({{ site.nuc_portal_url }}guide/start)をご覧ください。

## お問い合わせ  {#contact}

- 登録内容（査定・公開・アクセッション番号など）に関するお問い合わせ: mass @ ddbj.nig.ac.jp
- Nucleotide Submission のページの使い方や不具合に関するお問い合わせ: dfast @ nig.ac.jp

NSUB-ID または画面の URL・Job ID など問い合わせ対象を判別できる情報を添えてご連絡ください。
