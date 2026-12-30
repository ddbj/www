---
layout: tabbed_indexed_content
title: MSS - Mass Submission System
service_name: DDBJ Annotated/Assembled Sequences
category: ddbj
current_tab: submission
lang: ja
related_pages:
  - title: 登録ファイル形式
    url: /ddbj/file-format.html
  - title: MSS データファイル用チェックツール
    url: /ddbj/mss-tool.html
  - title: UME ユーザーマニュアル
    url: /ddbj/ume.html
  - title: Parser ユーザーマニュアル
    url: /ddbj/parser.html
  - title: transChecker ユーザーマニュアル
    url: /ddbj/transchecker.html
  - title: validator エラーメッセージ
    url: /ddbj/validator.html
---

<div class="attention" markdown="1">
<span class="red">ヒトを対象とした研究データの登録について</span>

ヒトを対象とした全ての研究において DDBJ に送付するデータの由来である個人 (研究対象者) の尊厳及び人権は、
適用されるべき法律、規定、登録者が所属している機関の方針に従い、登録者の責任において保護されている必要があります。
原則として、研究対象者を直接特定し得る参照情報は、登録データから取り除いてください。
ヒトを対象とした研究データを登録する場合は[「ヒトを対象とした研究データの登録について」](/policies.html#submission-of-human-data)をご覧ください。
</div>

{% include nuc-portal-entry.html lang="ja" body="新規登録を行う場合には、Nucleotide Submission のページに移動し、作成した登録ファイルをアップロードしてください。一部の登録区分では、自分で登録ファイルを作成しなくても、塩基配列ファイルをアップロードし必要事項をウェブフォームに入力するだけで登録手続きが行えます。" %}

## 概要  {#outline}

Mass Submission System (MSS) は、比較的大規模な塩基配列データ (reads ではない) をファイル送付により登録するサービスです。
<span class="red">以下の何れかに該当する場合</span>、[NSSS (Web版塩基配列登録システム)](/ddbj/web-submission.html) では対応できません。
MSS 経由で登録をお願いします。
件数の多寡、長さ以外の点もご確認ください。


#### a) 種別、または、量が以下に該当する配列データ
<div class="attention" markdown="1">
- NSSS が対応していない登録
   - [EST](/ddbj/est.html)、[TSA](/ddbj/tsa.html)、[HTC](/ddbj/htc.html)、[GSS](/ddbj/gss.html)、[HTG](/ddbj/htg.html)、[WGS](/ddbj/wgs.html)、[TLS](/ddbj/tls.html)、[TPA](/ddbj/tpa.html)
   - データ種別の詳細は、[登録データ種別](/insdc/data-categories.html#division)をご確認ください。
- １配列が長い場合、目安は 500 kb 以上
- １配列あたりに多数の Feature がある場合、目安は 30 以上
- 登録する配列の数が多い場合、総計 100 を超えるとき
</div>

#### b) finished/draft の別を問わずレプリコン全長規模相当の配列データ

<div class="attention" markdown="1">
 - (核) ゲノム
 - 染色体
 - オルガネラゲノム
 - ウイルス・ファージのゲノム/segment
 - プラスミド
</div>

#### c) DBLINK に BioProject, BioSample の記載が必要な配列データ

BioProject/BioSample との連携のために [DBLINK](/ddbj/flat-file.html#DBLINK) への記載を必要とする場合、
以下を含みますが、下記で全てを網羅している訳ではありません。

<div class="attention" markdown="1">
- メタゲノム的解析、環境プロファイル解析全般
- 標的遺伝子を限定した配列データを相互に関連付ける場合
- 登録予定、または、登録済みの全長規模ゲノム配列と同一菌株 (strain) に由来する配列データ
    - 原核生物 16S rRNA 配列の報告義務がある場合
    - 他の標的遺伝子・クラスター領域を先行発表する場合
</div>

- 上記に該当しない場合、[NSSS (Web版塩基配列登録システム)](/ddbj/web-submission.html) のご利用をお勧めしております。
- シークエンサからの出力配列 (reads) を登録する場合は [DRA: DDBJ Sequence Read Archive](/dra/index.html) をご参照ください。

## MSS 登録の流れ  {#flow}

<style type="text/css">
.mssflow, .mssflowend {position: relative; display: inline-block; margin: 5px 5px; padding: 0.2em 0.5em; border: solid 2px #FFC091; border-radius: 8px; box-shadow: 0 3px 4px rgba(0, 0, 0, 0.32);}
.mssflow::after {
  display: inline-block;
  margin: 0 0 0 -15px;
  border: 8px solid transparent;
  border-left-color: #FFC300;
  content: "";
  position: relative;
  top: 4px;
  left: 28px;
}
table tr:hover {
  background-color: #FEC091;
}
</style>

<div class="mssflow">登録ファイル作成</div>
<div class="mssflow"><a href="{{ site.nuc_portal_url }}">DDBJ アカウントで {{ site.nuc_portal_url }} にログイン</a></div>
<div class="mssflow">登録ファイルをアップロード</div>
<div class="mssflow">受付番号発行・自動応答メール送付</div>
<div class="mssflow">査定、質問・回答をメールでやりとり</div>
<div class="mssflow">アクセッション番号取得</div>
<div class="mssflowend">データ公開または公開日までhold</div>
<p></p>

<!-- <img src="/assets/images/ddbj/MSS-flow_20200916-jp.png" alt="MSS による登録の流れ" title="" class="">  -->

## 登録ファイルの作成  {#prep}
### 登録に必要なファイル  {#prep-1}
- 配列ファイル
  - 全登録データの配列を FASTA 形式で記述したテキストファイル。
    参照 [登録ファイル形式：配列ファイル](/ddbj/file-format.html#sequence)
- アノテーションファイル
  - 全登録データの登録者、REFERENCE、Feature/Qualifier の情報等を記述したタブ区切りテキストファイル。
    参照 [登録ファイル形式：アノテーションファイル](/ddbj/file-format.html#annotation)
  - 原核生物ゲノムの登録では、[DFAST(DDBJ Fast Annotation and Submission Tool) を利用し、遺伝子アノテーションを付与したアノテーションファイルを作成](/ddbj/mss.html#mssdfast)することができます。
  - 遺伝子アノテーションのないゲノムの登録では、[Nucleotide Submission のページのツールを利用し、アノテーションファイルを作成](/ddbj/mss.html#mssggs)することができます。
- AGP ファイル ([CON](/ddbj/con.html) エントリ登録時のみ必要)
  - <span class="red">**\[重要\] CON データの新規登録は受け付けを終了しました。**</span>
  - CON エントリを構築する際のピースエントリの順序、種類、方向等が記載された、9列からなるタブ区切りテキストファイル。
    AGP ファイルのみで配列が構築可能である場合は、配列ファイル送付は必要ありません。
    参照 [登録ファイル形式： AGP ファイル](/ddbj/file-format.html#agp)

### BioProject & BioSample ID の取得  {#prep-2}
- 登録種別に応じ、登録ファイル作成時には事前に [BioProject ID、BioSample ID (含 locus_tag prefix 予約)の取得)](https://ddbj.nig.ac.jp/D-way/)が必要です。
- 原則として取得した locus_tag prefix は変更できませんので、取得の際にはご注意ください。
- [対応表](#mssprjtable)を参照してください。

### サンプル、アノテーションファイルの説明  {#prep-3}
- [サンプルアノテーション](/ddbj/file-format.html#sample)
- [アノテーションファイルに関する説明](https://www.ddbj.nig.ac.jp/ddbj/file-format.html)
- 原核生物ゲノムのアノテーションファイル作成には、[**DFAST (DDBJ Fast Annotation and Submission Tool)**](https://dfast.ddbj.nig.ac.jp/) の利用を推奨しています。
  - [DFAST を利用した登録ファイルの作成](/ddbj/mss.html#mssdfast)をお読みいただき、登録ファイルを取得してください。
- [全長規模のゲノム配列](/ddbj/genome.html)で source と assembly_gap 以外の biological feature の記載を行わない場合のアノテーションファイルの作成には、[Nucleotide Submission のページ]({{ site.nuc_portal_url }}) のツールの利用を推奨しています。
  - [Nucleotide Submission のページの利用案内](/ddbj/submission-portal.html)をお読みください。
- [全長規模のゲノム配列](/ddbj/genome.html)では　source と assembly_gap 以外の biological feature の記載は任意ですが、過去に登録例がない新規性の高い種が対象の場合、最低でも１つのゲノムに代表としてアノテーションの記載が必要です。
- [全長規模のゲノム配列](/ddbj/genome.html)でアノテーションを記載する場合は、[BioSample](/biosample/index.html) の登録時に [locus_tag prefix](/ddbj/qualifiers.html#locus_tag) の取得が必要です。
- [TSA](/ddbj/tsa.html) では source と assembly_gap 以外の biological feature の記載は任意であり、基本的には不要です。
- [EST](/ddbj/est.html) には、source 以外の biological feature を記載できません。
- アノテーションが必要なデータ種別については、[対応表](#mssprjtable)を参照してください。

### ファイルチェックツール  {#prep-4}
登録ファイルは、Nucleotide Submission のページにアップロードしたときに自動で検証されます。アップロードの前に手元で確かめたい場合は、DDBJ が提供するデータファイル用チェックツールを利用できます。

- UME (Utilities for MSS file Error check)
[配列ファイル](/ddbj/file-format.html#sequence)と[アノテーションファイル](/ddbj/file-format.html#annotation)のフォーマットチェックと、それらファイルの記載を元に [CDS feature](/ddbj/cds.html) のアミノ酸翻訳チェックを行います。Parser と transChecker を内包しています。
OS: Windows, Linux/macOS
説明：[UME ユーザーマニュアル](/ddbj/ume.html)
- Parser
[配列ファイル](/ddbj/file-format.html#sequence)と[アノテーションファイル](/ddbj/file-format.html#annotation)のフォーマットチェックを行います。
OS: Linux
説明：[Parser ユーザーマニュアル](/ddbj/parser.html)
- transChecker
[配列ファイル](/ddbj/file-format.html#sequence)と[アノテーションファイル](/ddbj/file-format.html#annotation)の記載を元に [CDS feature](/ddbj/cds.html) のアミノ酸翻訳チェックを行います。
OS: Linux
説明：[transChecker ユーザーマニュアル](/ddbj/transchecker.html)
<div class="attention" markdown="1">
ダウンロード: [MSS データファイル用チェックツール](/ddbj/mss-tool.html)
</div>
- データファイル用チェックツールには登録用ファイルを作成する機能はありません。ご使用の PC で利用されているテキストエディタ、表計算ソフトなどでファイルの作成をして下さい。
- 未定義文字の使用やコントロールコードの混入等によるシンタックスエラーは、登録処理作業時に大きな障害となり、アクセッション番号の発行が大幅に遅れる原因となります。
- [Biological feature](/ddbj/file-format.html#biological_feature) として [CDS feature](/ddbj/cds.html) を含むデータのアミノ酸翻訳は、アップロード時の検証で確認されます。事前に確かめる場合は、UME または transChecker を利用してください。
- ツールのご利用前に[使用許諾](/ddbj/mss-tool.html#license)をご確認ください。

## アカウント作成  {#account}

- DDBJ アカウントをお持ちでない場合、アカウントを作成してください ([ヘルプ](/ddbj-account.html))。
- SCP/SFTP 転送を利用いただくには、[アカウントへの公開鍵の登録](/key.html#register-public-key)が必要です。ファイル転送手順につきましては、「[データのアップロード](/upload.html)」をご参照ください。

## 登録申し込み  {#submission}
[Nucleotide Submission のページ]({{ site.nuc_portal_url }}#mss) の「登録ファイルをアップロード / Mass Submission System (MSS)」から、登録ファイルをアップロードしてください。アップロードしたファイルの検証結果を確認し、必要事項を入力して Submit すると、申し込みが完了します。

単一の申し込み（Submission）にまとめられるのは、以下の条件を全て満たすエントリセットのみです。条件の異なるファイルをまとめてアップロードした場合は、条件ごとに別々の Submission に分かれます。

Submit が完了しますと、当該登録に対して受付番号（NSUB-ID）が発行されます。DDBJ から送信されますメールのヘッダーには NSUB-ID（[DDBJ:NSUB000001]）が表示されますので、返信される際には、メールヘッダの NSUB-ID を維持して下さい。

<span class="red">すでに旧 MSS フォームで申し込み済みの登録は、引き続き[旧 MSS フォーム](https://mss.ddbj.nig.ac.jp/)でファイルの追加・修正を行ってください（旧 MSS フォームでは、新規の申し込みはできません）。</span>

同一Submissionでの申し込み条件
: ・[コンタクトパーソン](/ddbj/submission.html#contact)が同一
: ・[データ種別](/ddbj/data-categories.html)が同一
: ・[公開予定日](/ddbj/submission.html#holddate)が同一

- 同じSubmissionでの申し込み可能な例
  - バクテリア20菌株のドラフトゲノム → WGS: Whole Genome Shotgun
  - Finished level genome sequence 3個体の真核生物ゲノム → GNM: Finished Level Genome sequence, non-WGS
  - 生物種ごとにアセンブルした転写物配列、複数生物種由来の複数セット → TSA: Transcriptome Shotgun Assembly

### 複数回に分けての申し込みが必要な例  {#submission-1}

a. 単一のバクテリア菌株のchromosomeのドラフトゲノムとプラスミド全長配列（1個または複数個）
: 2回に分けて申し込んでください
- ドラフトゲノム → WGS: Whole Genome Shotgun
- プラスミド全長配列 → MISC: Sequences that are not included in above types

b. 単一真核生物個体の chromosome ドラフトゲノムとオルガネラゲノムの全長
: 2回に分けて申し込んでください
- Chromosomeのドラフトゲノム → WGS: Whole Genome Shotgun
- オルガネラゲノムの全長 → MISC: Sequences that are not included in above types

c. 単一真核生物個体の chromosome ドラフトゲノムとアセンブルした大規模転写物配列
: 2回に分けて申し込んでください
- Chromosomeのドラフトゲノム → WGS: Whole Genome Shotgun
- アセンブルした大規模転写物配列 → TSA: Transcriptome Shotgun Assembly

## 登録ファイル送付方法  {#sendfiles}

登録ファイルは、Nucleotide Submission のページから以下のいずれかの方法で送付できます。
- ブラウザ上でアップロード（合計 1 Gbyte まで）
- [DFAST](https://dfast.ddbj.nig.ac.jp/) の job ID を指定して取り込む
  - DFAST にて、登録ファイルを作成済みの場合
- SFTP サーバーに転送済みの登録ファイルを取り込む
  - ファイルサイズが合計で 1 Gbyte を超える場合は、[公開鍵と秘密鍵](/ddbj-account.html#generate-key-pair)を用いた SCP/SFTP によるファイル転送を選択してください（塩基配列ファイルは合計 20 Gbyte まで）。アカウントに[認証用公開鍵を登録](/account.html#register-public-key)後、「[データのアップロード](/upload.html)」に従い転送してください。
  - 以下の説明をお読みください。
- Nucleotide Submission のページのツールで登録ファイルを作成した場合は、ツールの画面からそのまま Submit できます。

<div class="attention" markdown="1">
＜お願い＞ 特に理由のない限り、電子メール添付による登録ファイル送付はおやめください。
</div>

### SFTP サーバーに設置する登録ファイルの形式 {#sftpmss}

- 登録ファイルは、SFTP サーバーの mass ディレクトリ（~/mass）、またはその配下のサブディレクトリに設置してください。Nucleotide Submission のページの「SFTP から取り込む」で、取り込むディレクトリを選択します。
- 選択したディレクトリの直下にあるファイルのみを取り込みます。サブディレクトリの中のファイルは取り込みませんので、登録ファイルは 1 つのディレクトリにまとめて設置してください。
- 登録ファイル名には次の制約があります。
    - アノテーションファイルの拡張子が <span style="background-color: #e8e8e8;">.ann</span> であること。
    - 塩基配列ファイルの拡張子が <span style="background-color: #e8e8e8;">.fasta</span>、<span style="background-color: #e8e8e8;">.fa</span>、<span style="background-color: #e8e8e8;">.fna</span>、<span style="background-color: #e8e8e8;">.fsa</span>、<span style="background-color: #e8e8e8;">.seq</span> のいずれかであること。
    - アノテーションファイルと塩基配列ファイルがペアになっていること。拡張子を除いたファイル名称が同一なファイルがペアになります。
    - ファイル名には、半角英数字、ハイフン（-）、アンダースコア（_）、ピリオド（.）を使用してください。スペースと次の記号は使用できません: <code>/ \ : * ? " &lt; &gt; | $ &#96; ; &amp; ' ( ) [ ] { } ! # % ^ ~</code>。日本語のようなマルチバイト文字は使用しないでください
- gzip（<span style="background-color: #e8e8e8;">.gz</span>）または bzip2（<span style="background-color: #e8e8e8;">.bz2</span>）で圧縮したファイルは、そのまま取り込めます。tar や zip などで複数のファイルをまとめたアーカイブには対応していませんので、ファイルごとに圧縮してください（例: genome1.ann と genome1.fasta.gz）。
- 取り込めるファイルサイズは、アノテーションファイルが合計 1 Gbyte まで、塩基配列ファイルが合計 20 Gbyte まで（いずれも展開後のサイズ）です。

## 査定作業  {#review}
配列ファイルとアノテーションファイルを [Nucleotide Submission のページにアップロード](/ddbj/mss.html#sendfiles)し、検証結果を確認のうえ Submit してください。

送付された全データを DDBJ で査定し、修正依頼や疑問等があれば通知します。ファイルの内容に問題がなければ、データ登録作業を行い、Contact person のメールアドレス、または登録担当者宛に、アクセッション番号通知メールを送信します。

*全ファイルを送付する前に、登録予定データの一部（数 entry 分）をテストデータとして登録ファイルを送付し、DDBJ に確認を依頼することが可能です（このステップは省略可能です）。*

## データ公開  {#publication}
登録時に即日公開を希望した場合は、可能な限り速やかに公開します。 [公開予定日 (hold_date)](/ddbj/submission.html#hold-date)を指定した場合は、[公開原則](/data-release-policy.html)に基づいて公開します。
登録された塩基配列データは、DDBJ の定める方法で塩基配列ファイルとアノテーションファイルの内容に基づき変換を行い、[フラットファイル (flat file)](/ddbj/flat-file.html)形式として公開されます。
[アノテーションファイルとフラットファイルの対応関係](https://docs.google.com/spreadsheets/d/15gLGL5FMV8gRt46ezc2Gmb-R1NbYsIGMssB0MyHkcwE/edit#gid=961825804)をご参照ください。

## BioProject/BioSample ID の要否 {#mssprjtable}
- Genome

| Your submission | BioProject | BioSample | Annotation with<br> biological feature | locus_tag | Need DRA | You should select |
|---|
| Draft genome w/ annotation | M | M | M | M | OPT | WGS |
| Draft genome w/o annotation | M | M | NR | NR | OPT | WGS |
| Finished level genome sequence, non-WGS<br>(incl. plasmids / organelles) w/ annotation | M | M | M | M | OPT | GNM |
| Finished level genome sequence, non-WGS<br>(incl. plasmids / organelles) w/o annotation | M | M | NR | NR | OPT | GNM |
| Metagenome-Assembled Genome w/ annotation | M | M | M | M | M | MAG |
| Metagenome-Assembled Genome w/o annotation | M | M | NR | NR | M | MAG |
| Single Amplified Genome w/ annotation | M | M | M | M | OPT | SAG |
| Single Amplified Genome w/o annotation | M | M | NR | NR | OPT | SAG |
| High Throughput Genomic Sequences | M | M | OPT | NR | OPT | HTG |
| Transcriptome Shotgun Assembly | M | M | OPT | NR | M | TSA |
| High Throughput cDNA Sequences | M | M | OPT | NR | OPT | HTC |
| Expressed Sequence Tags | M | M | NR | NR | OPT | EST |
| Virus/Phage genome | NR | NR | OPT | NR | OPT | MISC |
| Plasmid genome only | NR | NR | OPT | NR | OPT | MISC |
| Organelle genome only | NR | NR | OPT | NR | OPT | MISC |

M, Mandatory; NR, Not required; OPT, Optional

染色体の配列とプラスミドやオルガネラの配列は、一つの登録ファイルにまとめて登録できます。その場合は GNM を選択してください。  
プラスミドまたはオルガネラの配列のみを登録する場合は、一般のデータ（MISC）として登録します。KEYWORD などの記載は不要です。

- Transcriptome

| Your submission | BioProject | BioSample | Annotation with<br> biological feature | locus_tag | Need DRA | You should select |
|---|
| Transcriptome Shotgun Assembly | M | M | OPT | NR | M | TSA |
| High Throughput cDNA Sequences | M | M | OPT | NR | OPT | HTC |
| Expressed Sequence Tags | M | M | NR | NR | OPT | EST |

M, Mandatory; NR, Not required; OPT, Optional

- Targeted Locus Study

| Your submission | BioProject | BioSample | Annotation with<br> biological feature | locus_tag | Need DRA | You should select |
|---|
| Targeted Locus Study | M | M | M | NR | OPT | TLS |

M, Mandatory; NR, Not required; OPT, Optional

## DFAST: 原核生物ゲノムの登録  {#mssdfast}
### DFAST（DDBJ Fast Annotation and Submission Tool）  {#mssdfast-1}
[DFAST](https://dfast.ddbj.nig.ac.jp/) は、原核生物ゲノムの高速自動アノテーションパイプラインで、DDBJ に直接登録可能なアノテーションファイルを取得できます。Annotated/Assembled Sequences database へ原核生物ゲノムを登録する際には、[DFAST](https://dfast.ddbj.nig.ac.jp/) の利用を強く推奨しています。

### 原核生物ゲノムの登録の手順  {#mssdfast-2}
1. [DFAST](https://dfast.ddbj.nig.ac.jp/) で解析した原核生物ゲノムを Annotated/Assembled Sequences database に登録するには、事前に[BioProject](https://www.ddbj.nig.ac.jp/bioproject/index.html)、[BioSample](https://www.ddbj.nig.ac.jp/biosample/index.html)、[locus_tag prefix](https://www.ddbj.nig.ac.jp/ddbj/locus_tag.html)（Biological feature を記載する場合）の登録が必要です。
1. [DDBJ アカウント](/ddbj-account.html)で [DFAST](https://dfast.ddbj.nig.ac.jp/) にログインすると 、[解析（job）の履歴管理](https://dfast.ddbj.nig.ac.jp/help_login)ができます。アカウントを持っていない場合には[アカウントの作成方法](/account.html#account-for-bioproject-biosample-submissions)をご一読下さい。

### DFAST のデータを Submit するには  {#mssdfast-3}
1. [DFAST](https://dfast.ddbj.nig.ac.jp/) にアクセスし、[DDBJ アカウント](/ddbj-account.html)でログインします。ジョブ投入画面において塩基配列ファイルをアップロードすると、解析が始まり job ID が発行されます。job 終了後、”DDBJ submission”  タブをクリックします。DDBJ への登録に必要な項目（BioProject ID、BioSample ID、locus_tag prefix、その他のメタ情報）を入力すると、MSS 登録ファイルが作成されます。（注１）
最後に Format Check をクリックして、書式チェックを行ってください。
1. DFAST の job ID で submit する場合
    1. job ID (<span style="font-family:Arial;">########-####-####-####-############</span> 書式のID)をコピーします。
1. DFAST からダウンロードしたファイルを submit する場合
    1. 実行したjobの[履歴管理画面](https://dfast.ddbj.nig.ac.jp/help_login)にて登録を希望する job ID をチェックして選択状態にします。
    1. ファイル形式に"MSS"を選択し"DOWNLOAD"ボタンをクリックしてファイルをダウンロードしてください。このとき入力されたメタ情報のチェックを行います。警告が出た場合には入力した情報を確認してください（注２）。ファイルダウンロード後にテキストエディタ等で開いて修正をすることも可能です。
1. [Nucleotide Submission のページ]({{ site.nuc_portal_url }}) の「DFAST のジョブ結果を取り込む」で job ID を指定してください。ダウンロードしたファイルの場合は、「登録ファイルをアップロード / Mass Submission System (MSS)」からアップロードしてください。

注１）ログインしていない状態でも DFAST を使ってゲノムアノテーションをすることは可能です。その場合には、履歴管理画面で job ID を指定して実行済みのjobを履歴に取り込むことができます。

注２）メタ情報のチェックは簡易的なものですのでキュレーターによる査定時に修正が必要になることもあります。

## 遺伝子アノテーションのないゲノムの登録  {#mssggs}
遺伝子アノテーションを行わないゲノム配列の登録用サポートツールとして提供されていた GGS（Genome/gene Submission Tool）は、[Nucleotide Submission のページ]({{ site.nuc_portal_url }})に統合されました。塩基配列ファイルをアップロードし、必要事項をウェブフォームで入力するだけで登録手続きが行えます。

登録には、事前に [BioProject](/bioproject/index.html)、[BioSample](/biosample/index.html) の登録が必要です。
