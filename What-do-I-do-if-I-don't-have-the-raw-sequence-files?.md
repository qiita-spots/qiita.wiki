In order to ensure a direct comparability between studies, Qiita enforces the usage of raw data files as the main input file, that is of the sequence files as they come out of the sequencing instrument, however there are many reasons why this is not always possible and thus we've created the following guides to help you overcome this limitation and be able to use Qiita to process your data files.

**Please note that most of these guides assume you have a working [QIIME](http://www.qiime.org) installation and basic knowledge on the usage of the command line**.

# Per sample FASTQ files

In this example we assume we are working with 3 samples, each of which has a separate sequence file for the forward, reverse and index (or barcode) reads. Our samples are named `Sample_1`, `Sample_2` and `Sample_3`.

We need the files to be single sample uncompressed FASTQs, and all of them should be in a single folder, for example `fastqs`. The following steps assume you are inside `fastqs`.

First thing is to extract the barcodes from the sequence files and store them in a per-sample location:

```bash
for i in `ls fastqs/*.fastq`; do extract_barcodes.py -f ${i} -c barcode_in_label --bc1_len "length_of_your_barcode" -o barcodes/${i}; done
```

Once we have all the barcode files we should concatenate them into a single `barcodes.fastq` file.

```bash
cat barcode/*/* > barcodes.fastq
```

To create the forward reads file `forward.fastq` and the reverse reads file `reverse.fastq`, we just need to concatenate the files. In the following example we assume all of our forward reads are in a folder named `forward` and all of our reverse reads are in a folder named `reverse`:

```bash
cat forward/*.fastq > forward.fastq
cat reverse/*.fastq > reverse.fastq
```

While you don't have to compress the generated files, it will make data transfer and storage more convenient, the preferred compression program to use is `gzip`:

```bash
# this compress barcodes.fastq, forward.fastq and reverse.fastq and create
# new files, named barcodes.fastq.gz, forward.fastq.gz and revers.fastq.gz
gzip *.fastq
```
