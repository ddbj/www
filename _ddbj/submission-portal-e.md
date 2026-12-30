---
layout: tabbed_indexed_content
title: Nucleotide Submission
service_name: DDBJ Annotated/Assembled Sequences
category: ddbj
current_tab: submission
lang: en
related_pages:
  - title: Nucleotide Sequence Submission
    url: /ddbj/submission-e.html
  - title: MSS - Mass Submission System
    url: /ddbj/mss-e.html
  - title: NSSS (DDBJ Nucleotide Sequence Submission System)
    url: /ddbj/web-submission-e.html
  - title: Submission File Format
    url: /ddbj/file-format-e.html
  - title: DDBJ account
    url: /ddbj-account-e.html
---

## Overview  {#outline}

Nucleotide sequence data are submitted to DDBJ on the [Nucleotide Submission page]({{ site.nuc_portal_url }}). New submissions start here.

- You can submit by uploading the submission files you have prepared (an annotation file (.ann) and a sequence file in FASTA format). It replaces the application form of the [Mass Submission System (MSS)](/ddbj/mss-e.html) (the previous MSS form).
- For some submission categories, such as eukaryotic and prokaryotic genomes without annotation, you can complete the submission without preparing submission files, just by uploading sequence files (FASTA) and entering the required information on the screens (the former GGS has been integrated here).
- You can import and submit the results of [DFAST](https://dfast.ddbj.nig.ac.jp/), the automatic annotation pipeline for prokaryotes.
- You can also proceed from here to [NSSS (DDBJ Nucleotide Sequence Submission System)](/ddbj/web-submission-e.html), which is for a small number of sequences.

{% include nuc-portal-entry.html lang="en" heading="Open the Nucleotide Submission page" short=true %}

## Choose how to submit  {#choose}

At the top of the Nucleotide Submission page, choose how to submit according to the data you have.

| Data you have | What to choose at the top of the page | What happens |
|---|---|---|
| Sequence files (FASTA) only | "Start a new nucleotide submission", then the kind of sequences | A tool for that kind is shown. Upload your FASTA file and enter the required information, and the submission files are created |
| Submission files (.ann and a sequence file) | ["Upload submission files / Mass Submission System (MSS)"]({{ site.nuc_portal_url }}#mss) | Upload them from the browser, or transfer them to the SFTP server and import them with "Import from SFTP" |
| DFAST results | "Import DFAST job results" | Specify the DFAST job IDs to import |

If none of the above applies and you submit a small number of sequences with NSSS, see [NSSS (DDBJ Nucleotide Sequence Submission System)](/ddbj/web-submission-e.html).

The kinds of sequences you can choose under "Start a new nucleotide submission" are:

- Prokaryotic (bacterial / archaeal) genome or plasmid sequences
- Eukaryotic genome or organelle (chloroplast, mitochondrion, etc.) sequences
- Viral or phage genome
- Transcriptome assembly (TSA)
- Marker gene (e.g. 16S rRNA, ITS, COI, rbcL)
- Human individuals and human-derived sequences
- Other genes (a few sequences): you proceed to [NSSS (DDBJ Nucleotide Sequence Submission System)](/ddbj/web-submission-e.html)

Uploading from the browser is limited to 1 Gbyte in total. Importing from SFTP accepts up to 20 Gbyte of sequence files in total. See [How to upload the submission files](/ddbj/mss-e.html#sendfiles) of MSS for details.

## What to prepare before you start  {#prepare}

- **DDBJ account**: needed to log in. If you do not have one, please create it ([DDBJ account](/ddbj-account-e.html)).
- **BioProject ID and BioSample ID**: for genomes and some other kinds of data, register a BioProject and a BioSample in [D-way](https://ddbj.nig.ac.jp/D-way) and obtain their IDs beforehand. If you describe annotation, also reserve a locus_tag prefix when you register the BioSample. Whether they are required depends on the kind of data ([Requirement of BioProject, BioSample ID](/ddbj/mss-e.html#mssprjtable)).
- **Sequence files (FASTA format)**, or submission files ([Submission File Format](/ddbj/file-format-e.html)).

## Submission flow  {#flow}

The flow is different when you submit with NSSS. See the page of [NSSS (DDBJ Nucleotide Sequence Submission System)](/ddbj/web-submission-e.html).

1. On the Nucleotide Submission page, choose the tool that suits your purpose and create the submission files, or upload the submission files you have prepared beforehand.
2. Follow the steps on the screen: confirm the contact person and the hold date, check the validation results, enter the application details, and Submit.
3. An NSUB-ID (the submission receipt number) is issued, and you receive an acknowledgement email.
4. Annotators check the submitted files. If you are asked to correct them, submit the corrected files from the screen of that Submission on the Nucleotide Submission page.
5. If there are no problems, accession numbers are issued and sent to the contact person.
6. The data are released on the hold date you specified.

For details of the review and the release, see [Review of the submission files](/ddbj/mss-e.html#review) and [Publication of the data](/ddbj/mss-e.html#publication) of MSS.

## What goes into one application (Submission)  {#submission}

Files whose contact person, data type and hold date are all the same can be applied for together as one Submission. Files that differ in any of them are split into separate Submissions (the same rule as [MSS](/ddbj/mss-e.html#submission)). Files not Submitted within 30 days are deleted.

## Validating files with DDBJ Validator  {#validator}

[DDBJ Validator (Beta)](https://github.com/ddbj/ddbj-validator) is a command-line tool that validates, and automatically corrects, the syntax and consistency of the annotation file (.ann) and the nucleotide sequence FASTA file (.fasta) to be submitted to DDBJ (DNA Data Bank of Japan).
In addition to the syntax check of jParser and the CDS amino acid translation of transChecker, the existing check tools of DDBJ, it provides checks that depend on the Taxonomy and checks of the requirements defined in the INSDC Minimal Specifications.

- [https://github.com/ddbj/ddbj-validator](https://github.com/ddbj/ddbj-validator)

The submission files are validated automatically when you upload them on the Nucleotide Submission page. You can also check the files on your computer before uploading, by following the instructions in the [DDBJ Validator repository](https://github.com/ddbj/ddbj-validator).

## Guides  {#guide}

For how to use the screens and guides for each kind of data, see [Getting started]({{ site.nuc_portal_url }}guide/start) on the Nucleotide Submission page.

## Contact  {#contact}

- Questions about the submitted data (review, release, accession numbers, etc.): mass @ ddbj.nig.ac.jp
- Questions about using the Nucleotide Submission page, and error reports: dfast @ nig.ac.jp

Please include information that identifies what you are asking about, such as the NSUB-ID, the URL of the page, or the Job ID.
