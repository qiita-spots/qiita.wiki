# sample template

Required fields
---------------

| Field name | Format | Description | Notes |
|------------|--------|-------------|-------|
| ``sample_name`` | free text with restrictions | The primary key, must be unique. | :small_red_triangle_down: |
| ``sample_type`` | free text | Description of the type of sample. | |
| ``description`` | free text | Description of the sample. | |
| ``collection_timestamp`` | ``mm/dd/yy hh:mm`` | Date and time with time in 24-hour format. | :black_small_square: |
| ``has_physical_specimen`` | ``y`` or ``n`` | Is there still physical sample (e.g., soil, not DNA) available? | |
| ``has_extracted_data`` | ``y`` or ``n`` | Has DNA already been extracted for this sample? | |
| ``physical_location`` | free text | Where you would go to find physical sample or DNA, regardless of whether it is still available or not. | |
| ``latitude`` | [decimal degrees](http://en.wikipedia.org/wiki/Decimal_degrees)| Latitude where sample was collected. | :small_orange_diamond: |
| ``longitude``  | [decimal degrees](http://en.wikipedia.org/wiki/Decimal_degrees) | Longitude where sample was collected. | :small_orange_diamond: |
| ``host_subject_id`` | free text | An identifier for the "host". Should be specific to a host, and can be a one-to-many relationship with samples. If this is not a host-associated study, this can be an identifier for a replicate, or can be the same as ``sample_name``. | | 
| ``required_sample_info_status`` | ``in_preparation`` or ``received`` or ``running`` or ``completed`` | The current status of the sequencing: <br> ``in_preparation``: in the process of collecting samples or preparing samples for sequencing; <br> ``received``: samples have been received at the sequencing center; <br> ``running``: the sequencing run is in process; <br> ``completed``: sequencing has been completed. | |

# prep template

Required fields
---------------

| Field name | Format | Description | Notes |
|------------|--------|-------------|-------|
| ``sample_name`` | free text with restrictions | The primary key, must be unique. | :small_red_triangle_down: |
| ``barcode`` | IUPAC characters | The barcode sequence. | :small_red_triangle: |
| ``primer``  | IUPAC characters | The primer sequence (this is usually the forward primer). | :small_red_triangle: |
| ``linker``  | IUPAC characters | The linker sequence (the linker sequence associated with the ``primer`` entry above). | :small_red_triangle: |
| ``emp_status`` | ``EMP`` or ``NOT_EMP`` or ``EMP_Processed`` | Status of sample with respect to the [Earth Microbiome Project (EMP)](www.earthmicrobiome.org): <br> ``EMP``: samples are prepared and sequenced as part of the EMP; <br> ``NOT_EMP``: samples are not prepared and sequenced as part of the EMP; <br> ``EMP_Processed``: samples are not prepared and sequenced as part of the EMP, but did use the [EMP protocols for extraction and sequencing](http://www.earthmicrobiome.org/emp-standard-protocols/).  | :small_blue_diamond: |
| ``center_name`` | free text | Name of the sequencing facility. | |
| ``run_prefix`` | free text | Name of your sequence file without the suffix (for example, ``seqs.fna`` becomes ``seqs``, and ``my-data.fastq`` becomes ``my-data``). | :small_blue_diamond: |
| ``platform`` | ``Illumina`` or ``FLX`` or ``Titanium`` | The sequencing technology used in the study. <br> ``Illumina`` sequencing data was generated on an Illumina platform; <br> ``FLX`` sequencing data was generated with 454 FLX; <br> ``Titanium`` sequencing data was generated with 454 Titanium | |
| ``library_construction_protocol`` | free text | Brief description or reference to the protocol that was used for preparing this amplicon library starting from DNA, usually this includes what genomic region was targeted such as *16S*, *ITS*, *18S*, etc. | |
| ``experiment_design_description`` | free text|  High-level description of the study (for example, *A longitudinal study of the gut microbiome of two human subjects*). | |
| ``center_project_name`` | free text | The project name, as used by the sequencing center. | |

# Notes

:small_red_triangle_down: Allowed characters are alphabetic ``[A-Za-z]``, numeric ``[0-9]``, and periods ``.``.  

:black_small_square: This format may change, follow [issue #954](https://github.com/biocore/qiita/issues/954) for details.

:small_orange_diamond:  Currently, this must have a decimal point, so ``40.0`` is ok, but ``40`` is not ok. We may relax this restriction, follow [issue #938](https://github.com/biocore/qiita/issues/938) to track progress on this.

:small_blue_diamond: We may revisit having this as a required field. You can follow [issue #941](https://github.com/biocore/qiita/issues/941) for updates on this.

:small_red_triangle: For examples, see [Caporaso et al., (2012) Supplementary File 1](http://www.nature.com/ismej/journal/v6/n8/extref/ismej20128x2.txt).