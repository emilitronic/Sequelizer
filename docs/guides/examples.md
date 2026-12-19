---
layout: default
title: Examples
---
# Examples

## Consider making a shortcut

See [Getting Started](../getting-started.md) to learn how to build Sequelizer.  First, the build instructions leave you with a `sequelizer` binary in your `build` directory.  You might want to alias it for easier use:
```bash
some_dir $ alias sequelizer='<whatever_your_path_is>/build/sequelizer'
```
Now you can run Sequelizer commands with `sequelizer`.  The examples below assume you have done this.

## Sequelizer Examines Fast5's
You can use Sequelizer to analyze Fast5 files.  A mature file format that holds nanopore information, both raw DNA measurements and lots of useful metadata.  We (and you?) want circuits, computers, programs, networks working on this data to extract relevant genomic inisights anytime, anywhere.

To play around you'll want some Fast5 files on your system.  Here's how to download a sample dataset 
```bash
# Get some Fast5 files (this is ~2.4GB, with a 15MB/s download, it should take ~2.5 min)
some_dir $ wget https://ont-exd-int-s3-euwst1-epi2me-labs.s3-eu-west-1.amazonaws.com/fast5_tutorial/sample_fast5.tar
# Uncompress
some_dir $ tar -xvf sample_fast5.tar
# See what you got
some_dir $ ls
... sample_fast5/ ...
```
Now that you have some data in the `sample_fast5` directory, you can use Sequelizer to analyze the Fast5 files.  You do this using the package's `fast5` subcommand. Just point it to the directory with the `--recursive` flag to find all Fast5 files within:
```bash
# sequelize it
some_dir $ sequelizer fast5 sample_fast5 --recursive
Discovering Fast5 files...
Found 5 files, analyzing...
[[████████████████████████████████████████] 100% (5/5)

Sequelizer Fast5 Dataset Analysis Summary
=========================================
Files processed: 5/5 successful
Total file size: 2440.0 MB
Total reads: 20000
Signal statistics:
  Total samples: 679508454
  Average length: 33975 samples
  Range: 1978 - 1199785 samples
  Average bits per sample: 28.73
  Total duration: 2831.3 minutes
  Avg duration: 8.5 seconds
Processing time: 43.02 seconds
```
What happened?  Sequelizer scanned the Fast5 files, extracted some basic statistics about the raw signal data, and printed a summary report.  You can see how many reads were processed in the directory you scanned, their lengths, and other useful information.  Almost 30 bits per sample were used to store the raw signal data?  Awful if true.

If you want to know a little more about each read that was processed you could ask for a summary report to be made.
```bash
some_dir $ sequelizer fast5 sample_fast5 --recursive --summary
```
This will create a `sequelizer_summary.txt` file in your current directory with a line for each read processed, and some basic statistics about it.  For example:
```text
#sequelizer_summary_v1.0
filename	read_id	run_id	channel	start_time	translocation_time	num_samples	median_before
FAK42335_2bf4f211a2e2d04662e50f27448cfd99dafbd7ee_0.fast5	00058fe1-e555-4a64-a41b-7f58fb7d6d6b	2bf4f211a2e2d04662e50f27448cfd99dafbd7ee	 381	   52.1	   6.2	 24688	 204.58
FAK42335_2bf4f211a2e2d04662e50f27448cfd99dafbd7ee_0.fast5	000dd482-c0d5-4520-aa86-8ee8bb61fd58	2bf4f211a2e2d04662e50f27448cfd99dafbd7ee	 323	   12.3	   6.6	 26454	 219.28
FAK42335_2bf4f211a2e2d04662e50f27448cfd99dafbd7ee_0.fast5	00158d74-4b7f-445a-b0ac-e1606f6c09b7	2bf4f211a2e2d04662e50f27448cfd99dafbd7ee	 412	  111.4	   5.5	 21941	 162.95
FAK42335_2bf4f211a2e2d04662e50f27448cfd99dafbd7ee_0.fast5	004a0bd2-edcf-4c2c-89bc-009a232cdb6a	2bf4f211a2e2d04662e50f27448cfd99dafbd7ee	 477	  127.8	   6.6	 26345	 202.09
...
```
See [fast5 Command](../commands/fast5.md) for more details.


## Sequelizer Converts Fast5's
Sequelizer can also convert Fast5 files to other formats (well one format, for now).  For example, you can convert Fast5 files to txt using the `convert` subcommand:
```bash
some_dir $ sequelizer convert sample_fast5 --to raw -r  
[████████████████████████████████████████] 100% (5/5)
```
In this case, the `--to raw` flag tells Sequelizer to convert the Fast5 files to raw text files.  The `-r` flag tells it to search recursively through the `sample_fast5` directory for Fast5 files.  After running this command, you will find `.txt` files in `some_dir`.  If you want them to go in a different directory, say `some_dir/signals/` then also include the command-line argument `-o signals`.

For single-read Fast5 files the default file name takes the form `read_ch<channel num>_rd<read num>.txt`.  For multi-read Fast5 files the default file name takes the form `<original fast5 files name>_read_ch<channe _num>_rd<read num>.txt`.  In this example, the Fast5 files in `sample_fast5` are multi-read files, so you should see files like:
```bash
some_dir $ ls
FAK42335_2bf4f211a2e2d04662e50f27448cfd99dafbd7ee_0_read_ch323_rd17.txt
FAK42335_2bf4f211a2e2d04662e50f27448cfd99dafbd7ee_0_read_ch381_rd59.txt
FAK42335_2bf4f211a2e2d04662e50f27448cfd99dafbd7ee_0_read_ch412_rd172.txt
FAK42335_2bf4f211a2e2d04662e50f27448cfd99dafbd7ee_100_read_ch108_rd3140.txt
...
```
By default, `convert` only extracts the first three reads from each Fast5 file that it finds.  You can change this with the `--all` flag which tells Sequelizer to extract all reads from each Fast5 file.

What's inside each `.txt` file?  Behold:
```text
# Channel: 198
# Offset: 6.000000
# Range: 1440.801147
# Digitisation: 8192.000000
# Conversion: signal_pA = (raw_signal + offset) * range / digitisation
# Sample Rate: 4000.0
# Duration: 3846
# Read ID: 00213bd6-0b7d-4e96-862f-160852db369a
#
sample_index	raw_sample
0	441
1	465
2	484
3	455
...
```
The header contains metadata about the read, including channel number, offset, range, digitization, conversion formula, sample rate, and read ID.  Below the header is a two-column table with the sample index and the corresponding raw signal value.  See [convert Command](../commands/convert.md) for more details.

## Sequelizer Plots Signals
Sequelizer can also plot the raw signal data.  Once you have a set of `.txt` files (see above) you can use the `plot` subcommand to create plots of the signals.  For example:
```bash
some_dir $ sequelizer plot ./signals/FAK42335_2bf4f211a2e2d04662e50f27448cfd99dafbd7ee_100_read_ch198_rd2884.txt --title "RAW data"
```
Should produce a plot like this (if you were wondering what DNA looks like, is just a squiggly line):

<img src="../images/RAWdata_example.png" alt="Signal Plot" width="30%">

See [plot Command](../commands/plot.md) for more details.

## Sequelizer Makes Fake Signals

Sequelizer can also generate fake raw signal data from DNA sequences.  This is useful for testing and development purposes.  You can use the `seqgen` subcommand to create synthetic signals from DNA sequences in FASTA/FASTQ files or just generate random sequences yourself.

A nanopore's ionic current depends on several neighbouring bases occupying its sensing region. A **k-mer** is a string of `k` consecutive bases, and a **k-mer level table** is a lookup table giving the expected current level for each possible k-mer for a particular pore and sequencing chemistry. For example, a 5-mer table has 4^5 = 1024 entries for the possible combinations of A, C, G and T.  You can read more about k-mer level tables in [seqgen Command](../commands/seqgen.md).

`seqgen` slides a window of `k` bases along the input sequence, looking up the expected current level at each position. The default model, `rna_r9.4_180mv_70bps`, uses a 5-mer table (use `sequelizer seqgen -M` or `--list-models` to list the available models). For the first ten bases of the example read below (`CAGTGTACTT`), the first three windows are `CAGTG`, `AGTGT` and `GTGTA`. The model assigns them current levels of 1.482633, 0.705864 and 0.093573, respectively. Each step advances the window by one base, so a sequence of length `n` produces `n - k + 1` squiggle positions. The modern tables and legacy current models supplied with Sequelizer are in its `kmer_models/` directory.

To simulate signals from existing DNA sequences, try using a FASTA or FASTQ input. We have included [sequential_machines.fastq](../data/sequential_machines.fastq), a sample file containing basecalled DNA sequences. You can download it directly from the link or find it in `docs/data/` in your Sequelizer checkout. From the Sequelizer directory, run:
```bash
sequelizer $ sequelizer seqgen docs/data/sequential_machines.fastq --select 1 -o squiggle1.txt
seq length 2053
Average dwell time: 10.000000 (across 2049 positions and 20490 samples)
```
This command will create a synthetic signal for the first read (as directed by `--select 1`) in the specified FASTQ file and save it to `squiggle1.txt`.  It's reporting that it consumed 2053 letters (i.e., A's, C's, G's, and T's) and that it created a signal with 2049 signals that are distributed across 20490 samples (i.e., the samples that a nanopore's analog-to-digital converter would take to produce such a signal).  This is admittedly pretty artificial, if you explore the command you'll find more realistic options.  Here's what the inside of that file should look like:
```text
#6ea6609b-2962-4ac4-a792-5375fb9b2d23
     pos        base         current              sd           dwell
       0        C           1.482633        1.500000       10.000000
       1        A           0.705864        1.500000       10.000000
       2        G           0.093573        1.500000       10.000000
       3        T           1.183438        1.500000       10.000000
       4        G          -0.591415        1.500000       10.000000
...
```
The file contains a header with the read ID, followed by a table with five columns for position, base, expected current level, standard deviation, and dwell time (in terms of samples).  

With modern k-mer level tables (that includes the default model used here) the current levels are in **standardized units** (approximately zero mean and unit standard deviation), not in pA or integer ADC values. Legacy k-mer table current models give levels in pA. The sampled output uses floating-point values in the model's units; `seqgen` does not yet simulate integer ADC counts.

For modern k-mer models, Sequelizer uses a fixed default standard deviation of 1.5 standardized current units. Legacy models supply their own standard deviations for each K-mer.

Currently, every k-mer gets the same dwell time regardless of the selected pore model. There is no random variation in translocation speed.  The default setting assumes a translocation speed of 400 bases per second and a sampling rate of 4000 samples per second, that's why in the example above the dwell time is 10 samples (4000 / 400 = 10).  The dwell time is currently fixed by the model and sampling rate.

No input file is needed if you generate a random DNA sequence. For example, generate a 100-base sequence with a fixed random seed, save the DNA sequence as a reference FASTA file, and write its simulated squiggle:
```bash
some_dir $ sequelizer seqgen --generate --seq-length 100 --seed 42 --reference reference.fa -o squiggle.txt
```

Sequelizer's `plot` command recognizes the five-column squiggle format, but its squiggle plotting function is not yet implemented. For now, extract the position and expected-current columns into a two-column file and plot that:
```bash
some_dir $ awk 'NF == 5 && $1 ~ /^[0-9]+$/ {print $1 "\t" $3}' squiggle.txt > squiggle_current.txt
some_dir $ sequelizer plot squiggle_current.txt --title "Synthetic squiggle"
```

Here is an example of the expected current versus k-mer position, rendered with Gnuplot from the generated squiggle. The 100-base sequence gives 96 positions using the default 5-mer model. The exact waveform may vary across platforms even with the same seed.  Note that this is the classic squiggle shape, each sample represents an entire **event** (i.e., a k-mer), not a series of individual samples, and the dwell time is fixed at 10 samples per event and the waveform is in standardized units, not pA or integer ADC counts as noted above.

<img src="../images/seqgen_squiggle_example.png" alt="Expected current in standardized units for a generated 100-base sequence" width="80%">

But what if you are eager to see actual samples? Add `--event` to generate a sampled waveform without noise, or `--raw` to add Gaussian noise. To write the noisy samples to a FAST5 file, add `--raw --fast5` and use a `.fast5` output filename. For example, generate the noisy sampled signal from the same read using:
```bash
sequelizer $ sequelizer seqgen docs/data/sequential_machines.fastq --select 1 --raw --seed 42 -o raw1.txt
```

The output now has two columns, the sample index and the simulated current value. Here are the first 20 of the 20490 samples (the exact values may vary across platforms):

<pre style="max-height: 10rem; overflow: auto;" tabindex="0" aria-label="First 20 raw signal samples"><code>#6ea6609b-2962-4ac4-a792-5375fb9b2d23
sample_index    raw_value
           0     2.827246
           1     0.130761
           2     0.747400
           3    -0.321437
           4     2.147304
           5     1.499838
           6     1.797977
           7    -1.032934
           8     2.862720
           9     1.317346
          10    -0.521770
          11    -0.512033
          12    -0.800701
          13    -0.148008
          14     0.886693
          15     2.515959
          16     0.973345
          17     0.230003
          18     0.878119
          19    -0.923500
...</code></pre>

Samples 0 through 9 correspond to the first squiggle position (`CAGTG`), and samples 10 through 19 correspond to the second (`AGTGT`).

You can plot the sampled signal directly with Sequelizer:
```bash
sequelizer $ sequelizer plot raw1.txt --title "Synthetic raw signal"
```

The figure below shows the first 200 samples (50 ms at 4 kHz) of this raw signal, rendered with Gnuplot. Each point represents an individual noisy current sample in standardized units. The interactive plot displays the full read.

<img src="../images/seqgen_raw_example.png" alt="First 200 noisy current samples of the simulated raw signal" width="80%">

You can control the amount of noise with `--sd`, which overrides the model's standard deviation in its current units. For example, reduce the standard deviation from 1.5 to 0.1 and use the same random seed:
```bash
sequelizer $ sequelizer seqgen docs/data/sequential_machines.fastq --select 1 --raw --sd 0.1 --seed 42 -o raw_sd01.txt
```

With less noise, the current levels and their ten-sample dwell times become easier to see. Both plots use the same sample range and vertical scale for comparison.

<img src="../images/seqgen_raw_sd01_example.png" alt="First 200 raw samples with noise standard deviation reduced to 0.1" width="80%">

You can customize the output using various options provided by the `seqgen` command.  See [seqgen Command](../commands/seqgen.md) for more details.

## Before You Go
Please help Sequelizer development.  [Tell us](https://github.com/emilitronic/Sequelizer/issues) what else you'd like to see here!
