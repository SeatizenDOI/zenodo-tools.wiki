# Vizualizer to filter and get metadata and predictions on all data on zenodo.

Zenodo monitoring allows users to visualize the data contained in the geopackage created with zenodo-manager.

There are 4 pages:

* A homepage with all the project information.
* A page to filter and download the desired data.
* A statistics page to quickly view the amount of data.
* A settings page to create custom classes. It is possible to export the created classes or import a file created by another user.


## Run the script

To run the zenodo-monitoring.py, navigate to the project root and execute:

```bash
python zenodo-monitoring.py [OPTIONS]
```

Where `[OPTIONS]` can include:

### Input Parameters

* `-ulo`, `--use_from_local`: Work from a local folder. Default behaviour is to download data from zenodo.
* `-psa`, `--path_seatizen_atlas_folder`: Folder to store data.
