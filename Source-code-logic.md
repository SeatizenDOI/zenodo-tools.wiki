# Source code architecture.

To better understand the architecture of the repository, I will explain the functionality of each file and the reason for their existence.

## Src Repository Architecture: 

```
.
├── darwincore 
├── models
├── seatizen_atlas
├── seatizen_session
├── sql_connector
├── utils
├── zenodo_api
└── zenodo_monitoring
```


## utils

The `utils` folder contains files that share values with other directories.

```
.
├── constants.py
└── lib_tools.py
```


* `constants.py` stores all constants for the program.
* `lib_tools.py` contains general functions and functions to parse command line options.

## seatizen_session

The `seatizen_session` folder includes classes related to managing a Seatizen session.

```
.
├── ss_manager.py
├── ss_metadata.py
├── ss_tools.py
└── ss_zipper.py
```

A Seatizen session has the following structure:
```
YYYYMMDD_COUNTRYCODE-optionalplace_device_session-number 
├── DCIM :  folder to store videos and photos depending on the media collected. 
├── GPS :  folder to store any positioning related file. If any kind of correction is possible on files (e.g. Post-Processed Kinematic thanks to rinex data) then the distinction between device data and base data is made. If, on the other hand, only device position data are present and the files cannot be corrected by post-processing techniques (e.g. gpx files), then the distinction between base and device is not made and the files are placed directly at the root of the GPS folder. 
│   ├── BASE :  files coming from rtk station or any static positioning instrument. 
│   └── DEVICE : files coming from the device. 
├── METADATA : folder with general information files about the session. 
├── PROCESSED_DATA : contain all the folders needed to store the results of the data processing of the current session. 
│   ├── BATHY :  output folder for bathymetry raw data extracted from mission logs. 
│   ├── FRAMES :  output folder for georeferenced frames extracted from DCIM videos. 
│   ├── IA :  destination folder for image recognition predictions. 
│   └── PHOTOGRAMMETRY :  destination folder for reconstructed models in photogrammetry. 
└── SENSORS : folder to store files coming from other sources (bathymetry data from the echosounder, log file from the autopilot,  mission plan etc.).
```

* `ss_manager.py`: Manages a Seatizen session, including functions to zip files based on requirements (raw data, processed data, or custom). It also extracts session information such as basic info (date, location) and advanced info (footprint, GPS info).
* `ss_metadata.py`: Constructs metadata to send to Zenodo. There are general operations and specific cases where custom descriptions can be added.
* `ss_tools.py`: Contains aliases for required fields in metadata JSON files. These aliases ensure that the metadata.json files include all necessary fields.
* `ss_zipper.py`: Zips a folder imposing a size limit. For example, if a folder has 50 GB of videos, it will add them one by one. If the zip file size limit (15 GB) is reached, it will create another zip file with a "_p{NB_file}.zip" suffix.



## zenodo_api

This folder contains functions to interface with the Zenodo API. You can interact with Zenodo in two ways: using a token for sensitive operations like publishing data on an account, or accessing public data without a token.
```
.
├── za_base_function.py
├── za_error.py
├── za_tokenless.py
└── za_token.py
```

* `za_base_function.py`: Contains functions for downloading/uploading data.
* `za_error.py`: Handles error codes returned by Zenodo.
* `za_tokenless.py`: Retrieves data from Zenodo without using a token.
* `za_token.py`: Interfaces with Zenodo using a token.


## models

To interact with the database, the code uses DTO (Data Transfer Object) and DAO (Data Access Object) concepts. DTO represents the database object in code. All relationships that are IDs in the database are objects in the code for easier data access. DAO creates queries for a specific table.

```
.
├── base_model.py
├── deposit_model.py
├── frame_model.py
├── ml_annotation_model.py
├── ml_label_model.py
├── ml_model_model.py
├── ml_predictions_model.py
└── statistic_model.py
```

* `base_model.py`: Contains an abstract class for DAOs. It requires the table name and an SQL connector.
* `deposit_model.py`: DepositDTO, DepositDAO, VersionDTO, VersionDAO.
* `frame_model.py`: FrameDTO, FrameDAO.
* `ml_annotation_model.py`: MultilabelAnnotationSessionDTO, MultilabelAnnotationDTO, MultilabelAnnotationSessionDAO, MultilabelAnnotationDAO.
* `ml_label_model.py`: MultilabelLabelDTO, MultilabelLabelDAO.
* `ml_model_model.py`: MultilabelModelDTO, MultilabelClassDTO, MultilabelModelDAO, MultilabelClassDAO.
* `ml_predictions_model.py`: MultilabelPredictionDTO, MultilabelPredictionDAO.
* `statistic_model.py`: StatisticSQLDAO, StatisticSQLDTO. Also contains the Benchmark class to display concise statistics between code segments.



## sql_connector

This folder contains the UML schema of the database and functions to create and manage the database.

```
.
├── base_database.sql
├── sc_connector.py
└── uml
    ├── uml.dia
    └── uml.svg
```

* `base_database.sql`: SQL script to generate the database with initial data.
* `sc_connector.py`: SQL connector to communicate with the database. The connector is created once as a singleton.


## seatizen_atlas

This folder contains files needed to create the GeoPackage that will serve as the database.

```
.
├── sa_exporter.py
├── sa_importer.py
├── sa_manager.py
├── sa_metadata.py
└── sa_tools.py
```

* `sa_exporter.py`: Contains methods to export the desired files.
    - `session_doi.csv`: Contains information about all deposits.
    - `metadata_image.csv`: Contains all frames metadata.
    - `metadata_multilabel_predictions.csv`: Contains all predictions with the latest multilabel model added to the database.
    - `metadata_multilabel_annotation.csv`: Contains all annotations from the database.
    - `darwincore_multilabel_annotation.zip`: DarwinCore archive with all annotations in DarwinCore format.
    - `global_footprint.gpkg`: GeoPackage with all footprints from each session.

* `sa_importer.py`: Imports a session by finding all associated versions and matching DOIs with each file. You can import predictions, annotations, and frames.
* `sa_manager.py`: Manages import, export, and upload to Zenodo. Also creates the storage location for data.
* `sa_metadata.py`:  Contains metadata for the Zenodo repository of Seatizen-Atlas.
* `sa_tools.py`: Determines the type of annotation being imported.


## darwincore

This folder contains files needed to create a DarwinCore archive, which will consist of at least four files.
* `eml.xml`: Metadata for the DarwinCore archive.
* `meta.xml`: Description of the headers of each CSV file.
* `dataset.csv`: Information about the annotation session.
* `occurence_n_anyfile.csv`: Pure annotation file containing all annotations and their relation to taxa.


```
.
├── base_eml.xml
├── base_meta.xml
├── d_manager.py
└── taxon_mapping.yaml
```

* `base_eml.xml`: Base file for metadata.
* `base_meta.xml`: Base file for header descriptions.
* `d_manager.py`: Manages the creation of the DarwinCore archive.
* `taxon_mapping.yaml`: Maps taxa to the names of our labels.



## zenodo_monitoring

Zenodo Monitoring is a Dash application using the GeoPackage as a data source.

```
.
├── zm_app_page.py
├── zm_exporter_page.py
├── zm_home_page.py
├── zm_monitoring_data.py
├── zm_settings_data.py
├── zm_settings_page.py
├── zm_statistic_data.py
└── zm_statistic_page.py
```

* `zm_app_page.py`: Manages all pages.
* `zm_exporter_page.py`: Export page.
* `zm_home_page.py`: Home page.
* `zm_monitoring_data.py`: Manages data for the export page, parsing user filters, and building the CSV.
* `zm_settings_data.py`: Manages data for the settings page, handling group classes.
* `zm_settings_page.py`: Page for managing group classes.
* `zm_statistic_data.py`: Manages data related to statistics.
* `zm_statistic_page.py`: Displays statistics.



