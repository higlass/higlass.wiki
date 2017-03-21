HiGlass is a web application for displaying genomic contact matrices.

## Demo

An online demo can be found at [higlass.io](http://higlass.io)

<p align="center">
<a href="http://higlass.io" ><img src="https://cloud.githubusercontent.com/assets/2143629/24154846/aa8ee1ac-0e28-11e7-817e-09e2fd0b70c9.png" align="middle" /></a>
</p>

## Running locally

HiGlass can also be run locally as a docker container. The [higlass-docker](https://github.com/hms-dbmi/higlass-docker) repository contains detailed information about how to set it up and run it.

The simple example below stops any running higlass containers, removes them, pulls the latest version and runs it.

```
docker stop higlass-container; 
docker rm higlass-container;

docker pull gehlenborglab/higlass # Ensure that you have the latest.

docker run --detach \
           --publish 8989:80 \
           --volume ~/hg-data:/data \
           --volume ~/tmp:/tmp \
           --name higlass-container \
           gehlenborglab/higlass
```

## Processing and importing data

Large datasets need to be converted to multiple resolutions so that they can be [tiled and displayed](Tiles-and-tiling) using higlass. Unfortunately, due to the variety of data types available there are different procedures for different starting file types.

### Cooler files

[Cooler files](https://github.com/mirnylab/cooler) store genome contact matrices as [HDF](https://support.hdfgroup.org/HDF5/) files. Normal cooler files store data at one resolution. To support zooming, they need to be converted to multi-resolution cooler files:

```
pip install cooler
cooler coarsegrain matrix.cool
```

This command will convert `matrix.cool` into a multires file and store the result as `matrix.multires.cool`. This can then be loaded into higlass:

```
docker exec higlass-container python higlass-server/manage.py \
  ingest_tileset \
  --filename /tmp/matrix.multires.cool \
  --filetype cooler \
  --datatype matrix
```
