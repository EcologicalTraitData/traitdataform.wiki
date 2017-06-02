The package aims at beeing a universal tool of reading, editing and writing trait data. 

Trait data are stored in very heterogeneous formats, e.g. in author-defined xls tables which are designed for recording of raw data, in matrices that report average  trait values on species level, or in structured data sets for upload in semantic web databases. I will (hopefully with some help of a community) successively add functions for input from and output into these data forms. 

The package will facilitate the mapping of terms used in these datasets, e.g. for taxon names (scientificName) and trait definitions (measurementType), into widely accepted ontologies via [URIs](https://de.wikipedia.org/wiki/Uniform_Resource_Identifier). Part of that task is unit conversion (via package units) and factor level harmonization. For backwards compatibility and checking on the author side, the tools will always maintain the original data provided by the author along with the harmonized data.

The package will also handle a required set of metadata. 

# reading and writing trait data into darwin core archives

- The package [finch](https://github.com/ropensci/finch) provides a toolset for reading and writing darwin core archives (in xml format)
- The ecological metadata language is the accepted industry standard for metadata. The R package [EML](https://github.com/ropensci/EML) facilitates creating and reading these data from xml files. 

# accessing taxonomic standard terminology

The taxonomy spellchecking and mapping of synonyms will be done using the [taxize]()  package and by default will be referring to the GBIF taxonomic standard. 

# accessing traitdata standards

The `measurementType` of DWC suggests use of URIs. Many existing trait lists focus on a hierarchical structure, are incomplete or lack important detail definitions, e.g. of an expected unit or accepted factor levels. Few are published online in a format that can be referenced via URIs. As a fallback, the user may provide a traitlist table that can be distributed along with the dataset. 
