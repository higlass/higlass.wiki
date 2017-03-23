The HiGlass project consists of the following components:

* The [higlass client](https://github.com/hms-dbmi/higlass): A javascript application that can render tiled data. It can be instantiated independently.
* The [higlass server](https://github.com/hms-dbmi/higlass-server): A django server which reads [specialized file formats](Home#processing-and-importing-data) and responds to tile requests
* The [higlass website](https://github.com/hms-dbmi/higlass-website): The website for our hosted public-facing higlass instance
* The [higlass docker container](http://github.com/hms-dbmi/higlass-docker): A docker container which integrates the previous three repositories into a fully functioning self contained higlass application