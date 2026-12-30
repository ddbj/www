---
layout: tabbed_indexed_content
title: Finished level genomic sequences
service_name: DDBJ Annotated/Assembled Sequences
category: ddbj
current_tab: data_categories
lang: ja
related_pages:
  - title: Genome Project のデータ登録
    url: /ddbj/genome.html
  - title: Environmental sequence の登録
    url: /ddbj/environmental.html
  - title: Transcriptome Project のデータ登録
    url: /ddbj/transcriptome.html
  - title: Third Party Data (TPA)
    url: /ddbj/tpa.html
---

**Finished level genomic sequences (non-WGS)**

Finished level genomic sequences として登録可能な配列データ

* Finished level genomic sequences とは、ゲノムを構成する各[レプリコン](#replicon)の全長配列であり、[レプリコン](#replicon)につき、1エントリーであることが必要です。シーケンシングギャップが含まれていても構いません。一般的には、chromosome の全長配列を指します。
* 各chromosome のエントリは、一つながりの連続した配列です。Finished level genomic sequences にはchromosomeに加えて、オルガネラやプラスミドの配列も含めることができます。
* ゲノムを構成する各エントリは、chromosome、オルガネラ、プラスミドの何れかである必要があります。また、chromosome には、chromosome番号は決定しているが位置や向きが不明な配列（[unlocalized sequence](#unlocalized)）及びchromoosme 番号が不明な配列（[unplaced sequence](#unplaced)）も、Finished level genomic sequences セットの一部にエントリとして含めることができます。
* 原核生物およびウイルス／ファージでは、[レプリコン](#replicon)単位（ゲノム及びプラスミドまたはセグメント）の全長配列が読み取られていることが期待されます。
* 真核生物では、各chromosome の配列にシーケンシングギャップ（セントロメア、テロメア、繰り返し配列が連続する部分などの読み取りが困難な領域）を含む一つながりの配列を、Finished level として登録可能です。その場合は、シーケンシングギャップ領域のアノテーションが、必須です。


## データ登録の要点

* Finished level genomic sequences の登録は [Mass Submission System (MSS)](/ddbj/mss.html) からご登録ください。source と assembly_gap 以外の biological feature を記載しない場合は、FASTA 形式の配列ファイルから、[Nucleotide Submission のページ]({{ site.nuc_portal_url }})の Single Genome Submission で登録ファイルを作成できます。
* Finished level genomic sequences の登録に先立ち、[BioProject](https://www.ddbj.nig.ac.jp/bioproject/index.html) と [BioSample](https://www.ddbj.nig.ac.jp/biosample/index.html) への登録を完了し、それらアクセッション番号をFinished level genomic sequences エントリに記載をします。
* Raw read sequences は、[DDBJ Sequence Read Archive (DRA)](https://www.ddbj.nig.ac.jp/dra/index.html)に登録可能です。アセンブリの構築に使用した run data のアクセッション番号は、 Finished level genomic sequences エントリに記載をします。
* source以外のCDS、tRNA、rRNA等の biological feature を記載する場合には、[BioSample](https://www.ddbj.nig.ac.jp/biosample/index.html) の登録時に[locus_tag prefix](https://www.ddbj.nig.ac.jp/ddbj/locus_tag.html) を必ず取得して下さい。
* biological feature の記載は任意ですが、過去に登録例がない生物種のゲノムデータには、記載が必要です。
* chromosome 番号、オルガネラ名、プラスミド名、segment 番号は、 規定されたqualifier を用いてsource フィーチャに記載して下さい。[unlocalized 配列](#unlocalized)および[unplaced 配列](#unplaced)については、note にscafold 番号またはcontig 番号を記載してください。
* [unlocalized 配列](#unlocalized)および[unplaced 配列](#unplaced)を機械的につなげた、自然界に存在していない、生物学的に意味のない配列を、chromosome番号0（または99）などとして登録することはできません。それぞれのscafold 配列またはcontig 配列として登録してください。

以下のサイトも併せてご覧下さい。

* [Genome Project データの登録](https://www.ddbj.nig.ac.jp/ddbj/genome.html) 
* [INSDC standards for genome assembly submission](https://www.ddbj.nig.ac.jp/ddbj/assembly.html)

## 配列の構成

* 配列の構成要素は以下になります。
    * chromosome level assembly sequence (chromosome)
    * unlocalized sequence (scaffold およびcontig)
    * unplaced sequence　(scaffold およびcontig)
    * organelle genome sequence
    * plasmid sequence
    * segment sequence (for virus genome)  
   
* 構成例
    * 真核生物ゲノム
        * chromosome、unlocalized、unplaced、organelle
    * 原核生物ゲノム
        * chromosome、plasmid
    * ウイルス / ファージゲノム
        * chromosome、segment
    * 合成配列ゲノム
        * chromosome

## 用語説明

|<a id="replicon">レプリコン</a>|単一の複製起点から開始され、一連の制御因子によって連続的に複製される DNA または RNA の構造単位。|
|Chromosome|1本以上の染色体の配列で、ギャップの有無は問わない。Unlocalized 配列や Unplaced 配列が存在する場合がある。|
|<a id="unlocalized">Unlocalized 配列</a>|特定の染色体に属しているが、その染色体上で位置または方向を決定していない配列。|
|<a id="unplaced">Unplaced 配列</a>|どの染色体に属しているのか決定していない配列。|


## DDBJ フォーマットの例

**Finished level genomic sequences** 配列エントリの特徴

* [アクセッション番号](https://www.ddbj.nig.ac.jp/ddbj/wgs.html#AccessionA) はAccession prefix  2 文字と数字 6 桁 を基本とします。
* <span style="text-decoration:underline;">DEFINITION </span>行には以下の各項目が表示されます。
    * 原核生物では、chromosomeが1本で構成されるゲノム配列エントリの場合、全長ゲノム配列であることを示す “complete genome”が表示されます。
* 真核生物では、 一つながりの chromosomeの配列エントリにchromosome番号が表示されます。  
* <span style="text-decoration:underline;">COMMENT</span> ブロックには以下の各項目が表示されます。

|タグ名|値（内容）|
|Assembly Method|アセンブルに使用したアルゴリズムの名称とバージョン|
|Assembly Name|生物名を含まないゲノムアセンブリの名称・バージョン。真核生物ゲノムの場合は必須|
|Genome Coverage|ゲノム配列決定の深度、被覆度。ゲノム全体推定塩基の被覆率として算出|
|Sequencing Technology|配列解析に使用された sequencing platform 名|

* 原核生物ゲノムエントリのフラットファイルの例
    * Accession:[ AP025277-AP025279](https://getentry.ddbj.nig.ac.jp/getentry/na/AP025277-AP025279/?format=flatfile&filetype=html&trace=true&show_suppressed=false&limit=10)
    * Example: Aeromonas hydrophila strain; NUITM-VA1, chromosome and plasmid
* 真核生物ゲノムエントリのフラットファイルの例
    * Accession:[ AP023152-AP023171](https://getentry.ddbj.nig.ac.jp/getentry/na/AP023152-AP023171/?format=flatfile&filetype=html&trace=true&show_suppressed=false&limit=10)
    * Example: Felis catus, chromosome genome assemblies
    * [AP023152](https://getentry.ddbj.nig.ac.jp/getentry/na/AP023152/?format=flatfile&filetype=html&trace=true&show_suppressed=false&limit=10)  chromosome A1 エントリ
