# Qiime2 platform

⚠️ If you are not familiar to Unix command-line, check links in the [Guide-to-Unix-Shell-(command‐line-interface)](https://github.com/Laboratorio-de-Imunoinflamacao-UNICAMP/lab-wiki/wiki/Guide-to-Unix-Shell-(command%E2%80%90line-interface)).

Quality check following the [Moving Pictures tutorial](https://amplicon-docs.qiime2.org/en/stable/tutorials/moving-pictures/).

## Quality check

```bash
conda activate rachis-qiime2-2026.4
```

Running DEMUX:

```bash
qiime demux summarize --i-data paired-end_helder_2026.qza --o-visualization paired-end_helder_2026_demux.qzv
```

Use the Qiime2 viewer (`https://view.qiime2.org/`) to upload the QZV artifact and inpect the quality of single or paired-end reads.

The Interactive quality Plot tab is useful to decide which truncation parameters to use in dada2 (used by the Nextflow Ampliseq workflow).

We also recommend inspect each problematic samples (e.g., which have a very low number of reads after nextflow run with default settings) to see if their quality is low. You can use FastQC for this task (Ampliseq also runs FastQC).
