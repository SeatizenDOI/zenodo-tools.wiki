# Tools to download a seatizen session on zenodo.

The aim of this tools is to download a seatizen session from a zenodo deposit with a doi or a name.

The zenodo-download script is designed to facilitate the workflow of downloading raw and processed data with metadata. 

This script is intended for two types of users.

The first type of user is the one who has a Zenodo token for their account. This will allow them to download restricted data. They just need to provide a DOI that belongs to the deposit and choose what they want to download (raw data and/or processed data). All versions named as RAW_DATA are complete, so they will all be downloaded. However, for PROCESSED_DATA, the script will either download the latest version or the version that the DOI points to.

The second type of user is the one who does not have a token. They cannot download restricted data. For the script to work, they must provide the DOI they want or the session name.

## Run the script

To run the zenodo-download.py, navigate to the project root and execute:

```bash
python zenodo-download.py [OPTIONS]
```

Where `[OPTIONS]` can include:

### Input Parameters

The script allows you to select an input method from several mutually exclusive options:

* `-edoi`, `--enable_doi`: Use a DOI (Digital Object Identifier).
* `-ename`, `--enable_name`: Use a session name.
* `-ecsv`, `--enable_csv`: Use data from a CSV file.

### Input Path

You can specify the path to the CSV file to be used as input:

* `-pcsv`, `--path_csv_file`: Path to the CSV file containing the inputs. The header can be session_name or doi or both. Default: ./csv_inputs/download_example.csv.

### Output Path

You can specify the path to the folder where the downloaded sessions will be saved:

* `-pout`, `--path_folder_out`: Output folder to rebuild sessions. Default: /tmp/test_download.

### Data Types to Download

The script allows you to choose the type of data to download:

* `-dr`, `--download_rawdata`: Download raw data from a session.
* `-dp`, `--download_processed_data`: Download processed data from a session.

### Optional Arguments

The script also includes optional arguments to fine-tune its behavior:

* `-is`, `--index_start`: Choose the index from which to start. Default: 0.
