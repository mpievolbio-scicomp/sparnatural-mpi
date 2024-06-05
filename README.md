## How to use this repository

This server is set-up to run with an aggregation of OMERO and PFLU databases.

In order to query the data, one needs to serve it.

One way of serving it is through `fuseki-server` that can be configured for different OSs.

In order to start the server simply type `fuseki-server`.

`mpi.html` contains the aggregated databases references and ontologies from OMERO and PFLU.

## Rebuilding the data

In case you need to rebuild the data follow the intrusctions:

To load the data to serve refer to the [omero-rdf-to-sparnatural](https://gitlab.gwdg.de/mpievolbio-scicomp/nfdi/omero-rdf-to-sparnatural) documentation.

One needs to have their triplets converted from `.rdfa` to `ttl` through the [schacl](https://github.com/sparna-git/shacl-play) library.

Once the data gets converted it may be used within the `.html` file and the triplets may be used in the `fuseki-server`.