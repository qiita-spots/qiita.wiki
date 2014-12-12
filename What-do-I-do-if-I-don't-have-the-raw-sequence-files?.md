In order to ensure a direct comparability between studies, Qiita enforces the usage of raw data files as the main input file, that is of the sequence files as they come out of the sequencing instrument, however there are many reasons why this is not always possible and thus we've created the following guides to help you overcome this limitation and be able to use Qiita to process your data files.

**Please note that most of these guides assume you have a working [QIIME](http://www.qiime.org) installation and basic knowledge on the usage of the command line**.

# Per sample FASTQ files

In this example we assume we are working with 3 samples, each of which has a separate sequence file for the forward, reverse and index (or barcode) reads. Our samples are named `Sample_1`, `Sample_2` and `Sample_3`.

If the sequences you are trying to process come in per sample FASTQ files, first make sure you decompress them:

```bash
# assumes you are in a directory with *.tar.gz reads files
for i in `ls *.tar.gz`; do tar zxvf $i; done

# assmes you have per sample directories with the barcodes in each directory
for i in `ls Sample_*/*.bz2`; do bunzip2 $i; done
```

Next step is to extract the barcodes from the sequence files and store them in a per-sample location:

```bash
extract_barcodes.py -f Sample_1/10538_GACCGTAAACTC_L001_R1_001.fastq -c barcode_in_label --bc1_len 12 -o Sample_1/barcode

extract_barcodes.py -f Sample_2/4607_ACAAAGGCCCTG_L001_R1_001.fastq -c barcode_in_label --bc1_len 12 -o Sample_2/barcode

extract_barcodes.py -f Sample_3/11924_TGTAACGCCAAC_L001_R1_001.fastq -c barcode_in_label --bc1_len 12 -o Sample_3/barcode
```

Once we have all the barcode files we should concatenate them into a single `barcodes.fastq` file.

```bash
cat Sample_*/barcode/* > barcodes.fastq
```

To create the forward reads file `forward.fastq` and the reverse reads file `reverse.fastq`, we just need to concatenate the files that we decompressed in our initial step.

```bash
cat Sample_1/AG-10538_GACCGTAAACTC_L001_R1_001.fastq Sample_2/AG-4607_ACAAAGGCCCTG_L001_R1_001.fastq Sample_3/AG.11924_TGTAACGCCAAC_L001_R1_001.fastq > forward.fastq

cat Sample_1/AG-10538_GACCGTAAACTC_L001_R2_001.fastq Sample_2/AG-4607_ACAAAGGCCCTG_L001_R2_001.fastq Sample_3/AG.11924_TGTAACGCCAAC_L001_R2_001.fastq > reverse.fastq
```

While you don't have to compress the generated files, it will make data transfer and storage more convenient, the preferred compression format to use is `gzip`:

```bash
# this compress barcodes.fastq, forward.fastq and reverse.fastq and create
# new files, named barcodes.fastq.gz, forward.fastq.gz and revers.fastq.gz
gzip *.fastq
```
