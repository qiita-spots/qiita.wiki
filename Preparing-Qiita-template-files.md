We define two sets of required fields for the *sample template* and *prep template* files. First the fields that are required for *standalone Qiita*, and second the fields that are required for *centralized Qiita* (i.e., what is required for depositing to our Qiita database). The requirements for *standalone Qiita* are designed to be minimally invasive: users can quickly get up and running with whatever they want, including effectively no sample metadata at all (though we of course don't recommend that, but this is running on a user's system, so it should be possible to provide only what is strictly necessary for Qiita to run). The requirements for *centralized Qiita* are largely driven by what is required for submission of data to EBI. 

We are in the process of relaxing our requirements and fixing some issues with the requirements for all of these fields. To facilitate using Qiita while these changes are being made, all entries in the tables below are annotated with notes, and many are linked to specific issues in the issue tracker that you can review to track progress on the changes. The abbreviations used are as follows:

* NC: name change (field name will be changed)
* D: deprecated requirement (will not be required for stand-alone Qiita any more, though may still be required for centralized Qiita)
* DE: deprecated existence (Qiita will not know about this field at all anymore)
* S: will still be required for stand-alone Qiita
* E: will still be required for centralized Qiita for and EBI submission in standalone Qiita
* F: a format change is being discussed or is planned

## Sample template

This file is used during diversity analysis and EBI submissions.

### Required fields

| Field name | Format | Description | Notes |
|------------|--------|-------------|-------|
| ``sample_name`` | free text with restrictions | The primary key, must be unique. Allowed characters are alphabetic ``[A-Za-z]``, numeric ``[0-9]``, and periods ``.``. | S, E, [NC-#941](https://github.com/biocore/qiita/issues/941) |
| ``sample_type`` | free text | Description of the type of sample. | [D-#941](https://github.com/biocore/qiita/issues/941) |
| ``description`` | free text | Description of the sample. | [D-#941](https://github.com/biocore/qiita/issues/941) |
| ``collection_timestamp`` | ``mm/dd/yy hh:mm`` | Date and time with time in 24-hour format. | E [F-#954](https://github.com/biocore/qiita/issues/954) |
| ``has_physical_specimen`` | ``y`` or ``n`` | Is there still physical sample (e.g., soil, not DNA) available? | [NC-#941](https://github.com/biocore/qiita/issues/941), [D-#941](https://github.com/biocore/qiita/issues/941) |
| ``has_extracted_data`` | ``y`` or ``n`` | Has DNA already been extracted for this sample? | [NC-#941](https://github.com/biocore/qiita/issues/941), [D-#941](https://github.com/biocore/qiita/issues/941) |
| ``physical_location`` | free text | Where you would go to find physical sample or DNA, regardless of whether it is still available or not.|  [NC-#941](https://github.com/biocore/qiita/issues/941), E |
| ``latitude`` | [decimal degrees](http://en.wikipedia.org/wiki/Decimal_degrees)| Latitude where sample was collected. | [F-#938](https://github.com/biocore/qiita/issues/938) |
| ``longitude``  | [decimal degrees](http://en.wikipedia.org/wiki/Decimal_degrees) | Longitude where sample was collected. | [F-#938](https://github.com/biocore/qiita/issues/938) |
| ``host_subject_id`` | free text | An identifier for the "host". Should be specific to a host, and can be a one-to-many relationship with samples. If this is not a host-associated study, this can be an identifier for a replicate, or can be the same as ``sample_name``. | [D-#941](https://github.com/biocore/qiita/issues/941) | 
| ``required_sample_info_status`` | ``in_preparation`` or ``received`` or ``running`` or ``completed`` | The current status of the sequencing: <br> ``in_preparation``: in the process of collecting samples or preparing samples for sequencing; <br> ``received``: samples have been received at the sequencing center; <br> ``running``: the sequencing run is in process; <br> ``completed``: sequencing has been completed. | [DE-#941](https://github.com/biocore/qiita/issues/941) |

## prep template

This file is used during demultiplexing and EBI submissions.

### Required fields

| Field name | Format | Description | Notes |
|------------|--------|-------------|-------|
| ``sample_name`` | free text with restrictions | The primary key, must be unique. Allowed characters are alphabetic ``[A-Za-z]``, numeric ``[0-9]``, and periods ``.``. | S, E, [NC-#941](https://github.com/biocore/qiita/issues/941) |
| ``barcode`` | IUPAC characters | The barcode sequence ([examples](http://www.nature.com/ismej/journal/v6/n8/extref/ismej20128x2.txt)). | [D-#941](https://github.com/biocore/qiita/issues/941) |
| ``primer``  | IUPAC characters | The primer sequence (this is usually the forward primer; [examples](http://www.nature.com/ismej/journal/v6/n8/extref/ismej20128x2.txt)). | E |
| ``linker``  | IUPAC characters | The linker sequence (the linker sequence associated with the ``primer`` entry above; [examples](http://www.nature.com/ismej/journal/v6/n8/extref/ismej20128x2.txt)). | [D-#941](https://github.com/biocore/qiita/issues/941) |
| ``emp_status`` | ``EMP`` or ``NOT_EMP`` or ``EMP_Processed`` | Status of sample with respect to the [Earth Microbiome Project (EMP)](www.earthmicrobiome.org): <br> ``EMP``: samples are prepared and sequenced as part of the EMP; <br> ``NOT_EMP``: samples are not prepared and sequenced as part of the EMP; <br> ``EMP_Processed``: samples are not prepared and sequenced as part of the EMP, but did use the [EMP protocols for extraction and sequencing](http://www.earthmicrobiome.org/emp-standard-protocols/). | [D-#941](https://github.com/biocore/qiita/issues/941) |
| ``center_name`` | free text | Name of the sequencing facility. | E |
| ``run_prefix`` | free text | Name of your sequence file without the suffix (for example, ``seqs.fna`` becomes ``seqs``, and ``my-data.fastq`` becomes ``my-data``). | [D-#941](https://github.com/biocore/qiita/issues/941) |
| ``platform`` | ``Illumina`` or ``FLX`` or ``Titanium`` | The sequencing technology used in the study. <br> ``Illumina`` sequencing data was generated on an Illumina platform; <br> ``FLX`` sequencing data was generated with 454 FLX; <br> ``Titanium`` sequencing data was generated with 454 Titanium | E |
| ``library_construction_protocol`` | free text | Brief description or reference to the protocol that was used for preparing this amplicon library starting from DNA, usually this includes what genomic region was targeted such as *16S*, *ITS*, *18S*, etc. | E |
| ``experiment_design_description`` | free text|  High-level description of the study (for example, *A longitudinal study of the gut microbiome of two human subjects*). | E |
| ``center_project_name`` | free text | The project name, as used by the sequencing center. | [DE-#941](https://github.com/biocore/qiita/issues/941) |


## Example files
You can download an example sample template and prep template from [here](ftp://ftp.microbio.me/pub/qiita/sample_prep_template_examples.tgz)