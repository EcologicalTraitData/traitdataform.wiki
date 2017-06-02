The package aims at beeing a universal tool of reading, editing and writing trait data. 

Trait data are stored in very heterogeneous formats, e.g. in author-defined xls tables which are designed for recording of raw data, in matrices that report average  trait values on species level, or in structured data sets for upload in semantic web databases. I will (hopefully with some help of a community) successively add functions for input from and output into these data forms. 

The package will facilitate the mapping of terms used in these datasets, e.g. for taxon names (scientificName) and trait definitions (measurementType), into widely accepted ontologies. Part of that task is unit conversion and factor level harmonization. 

The package will also handle a required set of metadata. 

# reading and writing trait data into darwin core archives

- The package [finch](https://github.com/ropensci/finch) provides a toolset for reading and writing darwin core archives (in xml format)
- The ecological metadata language is the accepted industry standard for metadata. The R package [EML](https://github.com/ropensci/EML) facilitates creating and reading these data from xml files. 

 