---
layout: default
title: seqgen Command
---
#  seqgen Command

Sequelizer's `seqgen` subcommand creates physical signals from textual DNA sequences. 

 It can read sequences from FASTA/FASTQ files or generate random sequences (i.e., ACGT strings), and simulate the nanopore signals that would be produced when those sequences are processed by a nanopore sensor.  You might have seen a basic example in [Examples](../guides/examples.md).

## Selecting reads
Use the `--select` option to pick out the reads that you want to generate on (you only need quotes if you use special characters like spaces and *).
  1. Name pattern: `--select "6ea6609b"` or `--select 6ea6609b`
  2. Multiple names: `--select "6ea6609b,7b02d4c4"` or `--select 6ea6609b,7b02d4c4`
  3. Single index: `--select "1"` or `--select 1`
  4. Full range: `--select "101:110"` or `--select 101:110`
  5. Open-ended: `--select "10:"` or `--select 10:`
  6. Start range: `--select ":12"`or `--select :12`
  7. Multiple selections: `--select "1,3,5"` or `--select 1,3,5`
  8. Mixed: `--select "1:2,8:12"` or `--select 1:2,8:12`

## Selecting models

Sequelizer includes k-mer models in its `kmer_models/` directory. Each model provides the expected current level for a particular combination of adjacent bases. To list the models available in your installation, run:

```bash
sequelizer seqgen --list-models
```

The short form is `sequelizer seqgen -M`. The following tables are currently supplied with Sequelizer and can be selected with `--model` (or `-m`).

### Modern k-mer level tables

These tables provide expected current levels in standardized units (approximately zero mean and unit standard deviation). The default noise standard deviation is 1.5 in these units.

| Model name | Native k-mer size | Entries |
| --- | ---: | ---: |
| `rna_r9.4_180mv_70bps` (default) | 5 | 1,024 |
| `dna_r10.4.1_e8.2_260bps` | 9 | 262,144 |
| `dna_r10.4.1_e8.2_400bps` | 9 | 262,144 |
| `rna004` | 9 | 262,144 |

### Legacy current models

These models provide expected current levels and standard deviations in pA.

| Model name | Native k-mer size | Entries |
| --- | ---: | ---: |
| `legacy/legacy_r9.2_180mv_250bps_6mer` | 6 | 4,096 |
| `legacy/legacy_r9.4_180mv_450bps_6mer` | 6 | 4,096 |
| `legacy/legacy_r9.4_180mv_70bps_5mer_RNA` | 5 | 1,024 |
| `legacy/legacy_r9.4_200mv_70bps_5mer_RNA` | 5 | 1,024 |

The R9.2 legacy directory also contains two complement tables (`complement_median68pA_pop1.model` and `complement_median68pA_pop2.model`). Currently, the legacy model loader selects the template table in each directory.

### Using a model

The default `--kmer-size` is 5 regardless of the selected model. To use a table at its native size, specify that size explicitly. A smaller k-mer size averages groups of entries from the larger table. Sizes larger than the native table are unsupported.

For example, generate a noisy raw signal using the full R10 9-mer table:

```bash
sequelizer seqgen docs/data/sequential_machines.fastq --select 1 \
  --model dna_r10.4.1_e8.2_400bps --kmer-size 9 --raw -o raw.txt
```

Use `--models-dir PATH` to select a different directory of model tables. The model names identify the sequencing conditions for the source tables. Currently, signal generation assumes a fixed translocation speed of 400 bases per second for all models.
