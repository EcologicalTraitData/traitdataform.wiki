Manual for traitdataform package
================================

This package assists in handling functional trait data from different sources by moulding them into a unified format. 

The toolset of the package includes

- matching of species names into GBIF Backbone Taxonomy (taxonomic ontology server)
- matching of trait names into a user-provided traitlist, i.e. a thesaurus of traits
- unifying trait values into target unit format and legit factor levels
- saving trait dataset into a desired format using templates (for BExIS)
- merging multiple datasets into one 


The typical way of working with this package is 

1. loading an own dataset (e.g. from csv file), 
2. provide a mapping table for trait names and column names (including factor levels and additional general information), 
3. provide a traitlist or trait thesaurus
4. chose a template (for setting order and value of output columns)
5. call the `as.traitdata()` function to compile a trait-dataset
6. save traitdataset as unified table. 

This manual guides you through these steps and explains options and different use cases along the way. 

# 1. loading a dataset to R

Trait data can be stored in different formats. 

For literature data or data colated from different sources, most people use a **matrix format**, where species names correspond to rows and trait names correspond to columns, or vice versa. Usually, only one layer of information is provided in such tables, i.e. the average trait value of a given species. Intra-specific variation or repeated measures are not reported. Additional information, e.g. about the source of the data, the variance or the unit of measurement, would be stored in additional tables. 

Alternatively, **table formats** will report several layers of trait information for a single observation in each row.  Thus, each row usually corresponds to a species or taxon (i.e. values are averaged or generalized to species level)  or a single observation (in case multiple specimens of a species have been measured). The columns correspond to multiple trait values, e.g. several morphometric metrics, as well  as additional information about the specimens, e.g. where the specimen was sampled. This format is often used for measured data. 

A **long-table format** (one row per trait measurement) is the most versatile format for computational tasks and is what the package produces as an output: Here, each row corresponds to a single measurement of a trait value, i.e. there is at least one column specifying the species or taxon, another column specifying the trait measured plus a third column containing the trait value. The measurements referring to a single specimen -- e.g. length and width measurements of a single leaf or different body measures of a single insect -- are linked via a unique specimenID. Many more columns can be provided, specifying information about this particular measurement, e.g. which specimen it belongs to, where the specimen came from, or which method was applied to get this measurement. Averaging trait values across each species can be used to produce a trait matrix. 

Whichever format your data are, the R-package was designed to convert them into a standardised long-table format and provides some functions for handling them. 

# 2. provide mapping tables

The mapping of column names and trait names and species names to a standardised set of names is essential for comparing traits across datasets.  

## standardisation of column names

The **columns** handled by the package can be found in the traitdata standard vignette. The column definitions build upon the  Darwin Core Standard and the MeasurementOrFact Extension. Further columns can be added that are not defined by the core set of columns, e.g. for a project specific plot ID or other information. The write.traitdata() function, however, will only save those columns that are specified by the core template or another output template (see section §5). 

A column map is provided as a list of the format

```r
columnmap <- list(
    scientificName_user = "spec",
    specimenID = "nr",
    ExploratoriesPlotID = "EP",
    locationID = "bz",
    sex = "sex",
    age = "age",
    measurementDeterminedBy = "name"
  )
```

where the list entry names (left of `=`) are the column names as accepted by the core traitdata standard, and the values are character strings of the column names as provided in the original data. (additional column names can be added, too). 

## standardisation of taxon names

The package standardises **species names** provided by the user to accepted species names according to the GBIF Backbone Taxonomy. Other taxonomic services can be selected, but GBIF is by far the most complete. 

## standardisation of trait names

The traits handled by the package will correspond to a standardised traitlist, as discussed in §3. The package will need to know which trait names of the user correspond to which traits on the traitlist, and will help to convert the factor levels and units provided against the ones expected by the traitlist. 

A traitmap will require the format

```
traitmap1 = list(
  pronotum_length = list(traitName_user = c("pronl1", "pronl2"), measurementUnit_user = "mm", basisOfRecord = "PreservedSpecimen", basisOfRecordDescription = "dry sample"),
  pronotum_width = list(traitName_user = c("pronw1", "pronw2"), measurementUnit_user = "mm", basisOfRecord = "PreservedSpecimen", basisOfRecordDescription = "dry sample"),     ovipositor_length = list(traitName_user = c("ov1", "ov2"), measurementUnit_user = "mm", basisOfRecord = "PreservedSpecimen", basisOfRecordDescription = "dry sample"),
  hind_femur_length = list(traitName_user = c("femurleft2", "femurright2", "femurleft1", "femurright1"), measurementUnit_user = "mm", basisOfRecord = "PreservedSpecimen", basisOfRecordDescription = "dry sample"),
  front_wing_length = list(traitName_user = c("forewingleft1", "forewingright1", "forewingleft2", "forewingright2"), measurementUnit_user = "mm", basisOfRecord = "PreservedSpecimen", basisOfRecordDescription = "dry sample")
)
```


# 3. provide a traitlist or trait thesaurus



 (including factor levels and additional general information), 