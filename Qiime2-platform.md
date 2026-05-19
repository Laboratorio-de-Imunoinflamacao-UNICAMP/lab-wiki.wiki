# Qiime2 platform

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

The Interactive quality Plot tab is useful to decide which truncation parameters to use in dada2.

