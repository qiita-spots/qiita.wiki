# sample template

Required fields
---------------

| Field name | Format | Description |
|------------|--------|-------------|
| ``sample_name`` | free text with restrictions :small_red_triangle_down: | the primary key, must be unique |
| ``sample_type`` | free text | description of the type of sample |
| ``description`` | free text | description of the sample |
| ``collection_timestamp`` | ``mm/dd/yy hh:mm`` :black_small_square: | date and time with time in 24-hour format |
| ``has_physical_specimen`` | ``y`` or ``n`` | is there still physical sample (e.g., soil, not DNA) available? |
| ``has_extracted_data`` | ``y`` or ``n`` | has DNA already been extracted for this sample? |
| ``physical_location`` | free text | where you would go to find physical sample or DNA, regardless of whether it is still available or not |
| ``latitude`` | [decimal degrees](http://en.wikipedia.org/wiki/Decimal_degrees) :small_orange_diamond: | latitude where sample was collected |
| ``longitude``  | [decimal degrees](http://en.wikipedia.org/wiki/Decimal_degrees) :small_orange_diamond: | longitude where sample was collected |(http://mapserver.org/mapfile/grid.html#example1-grid-displaying-degrees) |
| ``host_subject_id`` | free text | an identifier for the "host"; should be specific to a host, and can be a one-to-many relationship with samples. If this is not a host-associated study, this can be an identifier for a replicate, or can be the same as ``sample_name`` |
| ``required_sample_info_status`` | ``in_preparation`` or ``received`` or ``running`` or ``completed`` | the current status of the sequencing: *in_preparation*: in the process of collecting samples; *received*: samples have been received at the sequencing center; *running*: the sequencing run is in process; *completed*: sequencing has been completed |

# prep template

Required fields
---------------

| Field name | Format | Description |
|------------|--------|-------------|
| ``sample_name`` | free text with restrictions :small_red_triangle_down: | the primary key, must be unique |
| ``barcode`` | IUPAC characters | The barcode sequence :small_red_triangle: |
| ``primer``  | IUPAC characters | The primer sequence (this is usually the forward primer) :small_red_triangle: |
| ``linker``  | IUPAC characters | The linker sequence (the linker sequence associated with the ``primer`` entry above) :small_red_triangle: |
| ``emp_status`` | ``EMP`` or ``NOT_EMP`` or ``EMP_Processed`` | ``EMP``: samples are prepared and sequenced as part of the [Earth Microbiome Project (EMP)](www.earthmicrobiome.org); ``NOT_EMP``: samples are not prepared and sequenced as part of the EMP; ``EMP_Processed``: samples are not prepared and sequenced as part of the EMP, but did use the [EMP protocols for extraction and sequencing](http://www.earthmicrobiome.org/emp-standard-protocols/).  :small_blue_diamond: |
| ``center_name`` | free text | name of sequencing facility |
| ``run_prefix`` | free text | name of your sequence file without the suffix (for example, ``seqs.fna`` becomes ``seqs``, and ``my-data.fastq`` becomes ``my-data``) :small_blue_diamond: |
| ``platform`` | ``Illumina`` or ``FLX`` or ``Titanium`` | ``Illumina`` sequencing data was generated on an Illumina platform; ``FLX`` sequencing data was generated with 454 FLX; ``Titanium`` sequencing data was generated with 454 Titanium |
| ``library_construction_protocol`` | free text | brief description or reference to the protocol that was used for preparing this amplicon library starting from DNA, usually this includes what genomic region was targeted such as *16S*, *ITS*, *18S*, etc. |
| ``experiment_design_description`` | free text|  High-level description of the study (for example, *A longitudinal study of the gut microbiome of two human subjects*) |
| ``center_project_name`` | free text | The project name, as used by the sequencing center. |

# Footnotes

:small_red_triangle_down: Allowed characters are alphabetic ``[A-Za-z]``, numeric ``[0-9]``, and periods ``.``.  

:black_small_square: This format may change, follow [issue #954](https://github.com/biocore/qiita/issues/954) for details.

:small_orange_diamond:  Currently, this must have a decimal point, so ``40.0`` is ok, but ``40`` is not ok. We may relax this restriction, follow [issue #938](https://github.com/biocore/qiita/issues/938) to track progress on this.

:small_blue_diamond: We may revisit having this as a required field. You can follow [issue #941](https://github.com/biocore/qiita/issues/941) for updates on this.

:small_red_triangle: For examples, see [Caporaso et al., (2012) Supplementary File 1](http://www.nature.com/ismej/journal/v6/n8/extref/ismej20128x2.txt)