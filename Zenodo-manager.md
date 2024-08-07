# Tools to create and manage Seatizen Atlas

Seatizen atlas is a Zenodo deposit who contains information about all seatizen session. Informations are gathered in a sqlite database. The file format is a geopackage to benefit the spatial option.

## UML 

Here the UML of the database. As you can see, it is really simple to extand the uml with other type of predictions like segmentations or monolabel.

<div align="center">
  <img src="https://github.com/SeatizenDOI/zenodo-tools/blob/dev/seatizen-atlas/src/sql_connector/uml/uml.svg?raw=True" alt="uml">
</div>

## Workflow

The script will first create the geopackage. To add a session in the database, you need to have the session in local. The script will try to compare the data in local and on zenodo to found the correct DOI. This is the only way to match a prediction DOI to a frames folder DOI.

The script will first import all sessions.

If you provide a folder of file annotation or just a file annotation, he will try to add the annotations in the database if he found the frame.


To be convenient with all the users, the script export some data to csv file :

* `session_doi.csv`: CSV file to easily match a session_name and a doi.
* `global-map.gpkg`: A geopackage with the footprint of all the sessions in the database. It can be easily load into QGIS to get the session name at your desired location. 
* `metadata_images.csv`: Contains all frames metadata with the last multilabel predictions models.
* `metadata_annotation.csv`: Contains all frames annotations. If two annotations for a frame, get the newest.
* `darwincore_annotation.zip`: Zipped file with darwincore annotations.

## Run the script

To run the zenodo-manager.py, navigate to the project root and execute:

```bash
python zenodo-manager.py [OPTIONS]
```

Where `[OPTIONS]` can include:

### Input Parameters

The script allows you to select an input method from several mutually exclusive options:

* `-efol`, `--enable_folder`: Use data from a session folder.
* `-eses`, `--enable_session`: Use data from a single session.
* `-ecsv`, `--enable_csv`: Use data from a CSV file.
* `-eno`, `--enable_nothing`: Do not use a session; use with the clean parameter.

### Input Paths

You can specify the paths to the files or folders to be used as input:

* `-pfol`, `--path_folder`: Path to the session folder. Default: /home/bioeos/Documents/Bioeos/plancha-session.
* `-pses`, `--path_session`: Path to a specific session. Default: /media/bioeos/E/202309_plancha_session/20230926_REU-HERMITAGE_ASV-2_01/.
* `-pcsv`, `--path_csv_file`: Path to the CSV file containing the inputs. Default: ./csv_inputs/retry.csv.

### Mode

* `-ulo`, `--use_from_local`: Work from a local folder. Update if exists else Create. Default behaviour is to download data from zenodo.
* `-um`, `--update_metadata`: Update last version metadata
* `-la`, `--load_annotations`: If not none, try to load all annotations in path. Can be a file or a folder of files
* `-at`, `--annotation_type`: "Annotation type to parse. Default: multilabel.

### Seatizen atlas path

* `-psa`, `--path_seatizen_atlas_folder`: Folder to store data.
* `-pmj`, `--path_metadata_json`: Path to metadata file.

### Optional Arguments

The script also includes optional arguments to fine-tune its behavior:

* `-is`, `--index_start`: Choose the index from which to start. Default: 0.
* `-fr`, `--force_regenerate`: Regenerate gpkg file from scracth even if exist.
