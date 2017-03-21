The HiGlass server is capable of loading tile data from different file types. While they may physically store the data in different formats, they share the capability of being queried for data at a given zoom level and location.

## Multires cooler files

Multires cooler files are HDF5 files which store multiple contact matrices binned at different resolutions. Each individual contact matrix is stored using the standard [cooler](https://github.com/mirnylab/cooler) format. 

Regular cooler files can be turned into multires files using the `cooler coarsegrain` command. See the [Processing and importing data](wiki#cooler-files) section of the wiki for more information about the format.

## Hitile files