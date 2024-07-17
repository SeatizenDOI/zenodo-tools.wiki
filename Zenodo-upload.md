# Tools to upload a seatizen session on Zenodo

The zenodo-upload script is designed to facilitate the workflow of uploading raw and processed data with metadata. You can use various options to specify inputs and the types of data to upload.

## Explanatation


To quickly summarize, a seatizen session is broken down into two parts: raw data and processed data.

Voici l'achitecture d'une session seatizen : 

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

The concept of seatizen session is linked to the concept of deposit on Zenodo. On Zenodo, a deposit is made up of versions. Each version has a DOI and the deposit also has a DOI which points to the last published version.

This code can do multiple things. The design workflow is to first upload raw data and after processed data. Or use custom processed data if you want to change the order.

With the `src/utils/constants.py` you can configure all variable like the max size allow per deposit on zenodo or the max size of each file.  

- **Upload RAW DATA**

Uploading raw data will create a deposit. If the raw data are heavier than the zenodo limit, the script will split in multiple raw data version. If you see a deposit with multiple raw data version like [20230913_REU-BOUCAN_ASV-1_01](https://zenodo.org/records/11410380), you need to download the two version to get all raw data. If you set the limit size of a file under the zenodo limit size and you total amount of file size is greater than the limit size, you will get file suffix with _p{number} to represent the different packet like [20230927_REU-HERMITAGE_ASV-2_01 ](https://zenodo.org/records/11204735).

- **Upload PROCESSED DATA**

You can choose which folder to upload between PROCESSED_DATA/IA, PROCESSED_DATA/BATHY, PROCESSED_DATA/FRAMES, METADATA, GPS.
Each processed data version are independant.
We have an option in the code to avoid send multiple processed data session for the same deposit. Will be remove in the future.

- **Upload CUSTOM DATA**

If you want to upload custom session like [20150807_REU-LaSaline_scuba ](https://zenodo.org/records/11409003) with raw data in open access and a custom description.

- **Update metadata**

Update metadata will go on each version and change the metadata without removing the files. 

/!\ WARNING /!\ Updating a session after a long time and without all file will change the metadata.

- **Remove draft deposit**

Remove all deposit in draft without metadata and published version. Sometimes, the script failed when uploading data on zenodo and leave draft version.


## Run the script

To run the zenodo-upload.py, navigate to the project root and execute:

```bash
python zenodo-upload.py [OPTIONS]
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

### Data Types to Upload

The script allows you to choose the type of data to upload:

* `-ur`, `--upload-rawdata`: Upload raw data from a session.
* `-up`, `--upload-processeddata`: Specify the folder to upload. Use f for FRAMES, m for METADATA, b for BATHY, g for GPS, i for IA. For example, -up fi to upload frames and IA.
* `-um`, `--update-metadata`: Update metadata from a session.
* `-uc`, `--upload-custom`: Upload a custom data from a session.


### Optional Arguments

The script also includes optional arguments to fine-tune its behavior:

* `-is`, `--index_start`: Choose the index from which to start. Default: 0.
* `-cd`, `--clean_draft`: Clean all drafts with no published version.
* `-pmj`, `--path_metadata_json`: Path to metadata json file.


## File format

### Metadata file

Here all mandatory keys to be present in metadata file.

* `image_type`: **String**. Type of image. Ex: Underwater, Aerial
* `platform`: **Dict**. Contains abreviation use in session Name for platform. Ex. `{ "ASV": "Autonomous Surface Vehicle", "SCUBA": "Scuba diving" } `
* `project_name`: **String**. Name of the Project.
* `csv_session_name_name_abbr_path`: **String**. Path to csv file for suivi_session. See [suivi_session format](#csv-suivi-session-format)
* `csv_contributors_path`: **String**. Path to csv file for contributors. See [contributors format](#csv-contributors-format)
* `related_identifiers`: **Dict**. Related identifiers to join. See [zenodo documentation](https://developers.zenodo.org/#representation)
* `access_right`: **String**. Access right for public. Ex: open, restricted, embargo, closed.
* `license`: **String**. License to bind. Ex: cc-by-4.0 
* `keywords`: **List of String**. All keywords to show. Ex: ["Coral Reef"]
* `workflow-link`: **String**. Link to plancha-workflow package.
* `inference-link`: **String**. Link to plancha-inference package.
* `zenodo-link`: **String**. Link to zenodo-tools repository.
* `software-link`: **String**. Link to the software.
* `fundings`: **List of String**. Fundings of the project. Ex: ["Internal found."]
* `communities`: **List of String**. Communities to bind to session. Ex: ["umr-marbec"]

### CSV contributors format

Contains all contributors for the session.

* `id`: **String**. Name abbreviation. Ex: VI
* `name`: **String**. Name of the contributor. Ex: Victor Illien
* `affiliation`: **String**. Organization of the contributor. Ex: Ifremer
* `orcid`: **String**. Orcid number. Ex: 0009-0007-2143-8027

### CSV suivi_session format

Link all contributors to the session_name.

Mandatory columns are `session_name` and `Creators`. You can add all column name present in this list as you wish: `ContactPerson, DataCollector, DataCurator, DataManager,Distributor, Editor, HostingInstitution, Producer, ProjectLeader, ProjectManager, ProjectMember, RegistrationAgency, RegistrationAuthority, RelatedPerson, Researcher, ResearchGroup, RightsHolder,Supervisor, Sponsor, WorkPackageLeader, Other`. If one contributor is not present in this file, he will be add as a ProjectMember.
The data is the id value of the contributors csv file separated by comma.

Example:


| session_name                  | Creators          | DataManager | DataCollector | ProjectMember |
|-------------------------------|-------------------|-------------|---------------|---------------|
| 20150611_REU-SaintGilles_scuba| PM, TB, MR, LM    | VI          |               |               |
| 20150615_REU-LaSaline_scuba   | PM, TB, MR, LM    | VI          |               |               |
| 20150616_REU-LaSaline_scuba   | PM, TB, MR, LM    | VI          |               |               |
| 20150617_REU-SaintLeu_scuba   | PM, TB, MR, LM    | VI          |               |               |
| 20150619_REU-SaintGilles_scuba| PM, TB, MR, LM    | VI          |               |               |
