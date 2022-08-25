# dsml4s8e
 = **d**ata **s**cience **m**achine **l**earning flow (**4**) standalone (**s8e**)
It's a python library for data science workflow organizing on cloud agnostic platforms. Cloud agnostic means that library separated from specific cloud API, it's use only numbers of libraries installed inside docker image. All workflow artifacts saves on mooted to container local disc. The capability of managing workflow and pipelines inside container we name "standalone".
# pipeline architecture
Pipeline is a sequence of components.
Component attributes:
*pipeline
*name
*set of modules each module is ipython notebook

A module:
* interface: resources urls to input data and artefacts, urls to output data. Interface link components into pipeline. 
* run parameters
* use abstract storage for data reading and writing during run
* each run has unique run_id. Run id  Module manages run ids
* get last resource urls by parsing list of component artefact urls.

Abstract storage interface.
Validate resource and artifacts urls, check availability of catalog on storage.
