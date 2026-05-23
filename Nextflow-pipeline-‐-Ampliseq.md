# Nextflow pipeline - Ampliseq

⚠️ If you are not familiar to Unix command-line, check links in the [Guide-to-Unix-Shell-(command‐line-interface)](https://github.com/Laboratorio-de-Imunoinflamacao-UNICAMP/lab-wiki/wiki/Guide-to-Unix-Shell-(command%E2%80%90line-interface)).

Our lab currently employs the [Ampliseq Nextflow workflow](https://github.com/nf-core/ampliseq) for 16S microbiome analyses.

## Running the Ampliseq pipeline for 16S microbiome analysis

Currently, our lab is using `v2.11.0`, which is associated with `nextflow v23.10.1`:

Files that are required:

 * `params.yaml` - several definitions to define the behavior of Ampliseq (e.g., we are currently setting `skip_cutadapt` to `true`; `trunclenf` and `trunclenr`are also important to define positions that FW and RV reads must be truncated after quality check)
 * `metadata.tsv` - a TSV file with sample name in the first column and additional columns for factors considered in the experiment (e.g., treatment)
 * `samplesheet.tsv` - a TSV file with three columns (sampleID, forwardReads, reverseReads) (or two columns in single-end data)

### Actual Ampliseq run

Assumming `nextflow v.23.10.1` is active:

`nextflow run nf-core/ampliseq -params-file params.yaml -profile docker -r 2.11.0`


## Changing nextflow version

To update `nextflow` to the most recent version:

`nextflow self-update`

Alternatively, we can select a particular version (e.g., 23.10.1):

`nextflow self-update 23.10.1`


## Pages to support Ampliseq execution and critical analysis

* [Qiime2 and quality check with demux](https://github.com/Laboratorio-de-Imunoinflamacao-UNICAMP/lab-wiki/wiki/Qiime2-platform)

