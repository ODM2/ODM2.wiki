ODM2 Documentation Index
========================

The next version of the Observations Data Model.

### ODM2 Architecture ###

ODM2 is organized with a "core" schema and multiple "extension" schemas that extend the functionality of the core. The following sections cover some overarching concepts for ODM2 and then focus on specific entities within the ODM2 Core schema and ODM2's extension schemas.

ODM2 inherits extensively from ODM 1.1.1, which was developed as part of the Consortium of Universities for the Advancement of Hydrologic Science, Inc. (CUAHSI) Hydrologic Information System (HIS) project ([Horsburgh et al., 2008; Horsburgh and Tarboton, 2008](https://github.com/ODM2/ODM2/wiki/References)). ODM2 also inherits features from the Open Geospatial Consortium (OGC) Observations & Measurements (O&M) standard ([Cox, 2007a; Cox 2007b; Cox 2011a; Cox 2011b](https://github.com/ODM2/ODM2/wiki/References)). 

### ODM2 Software Ecosystem ###
ODM2 is both an information model and a supporting software ecosystem. For more information about supporting software development for ODM2, visit the [ODM2 Metat Repository](https://github.com/ODM2/observations-data-model-2) that details all of the tools under development for ODM2.

### ODM2Core Entities ###
The following are entities in the [ODM2 Core schema](http://ODM2.github.io/ODM2/schemas/ODM2_Current/diagrams/ODM2Core.html):

* [Actions](https://github.com/ODM2/ODM2/blob/master/doc/ODM2Docs/core_actions.md) - Actions are performed by people and may have a result.
* [Datasets](https://github.com/ODM2/ODM2/blob/master/doc/ODM2Docs/core_datasets.md) - Enables grouping of results into a larger dataset.
* [FeatureActions](https://github.com/ODM2/ODM2/blob/master/doc/ODM2Docs/core_featureactions.md) - Provides flexible linkage between Actions and the SamplingFeatures on which or at which they were performed.
* [Methods](https://github.com/ODM2/ODM2/blob/master/doc/ODM2Docs/core_methods.md) - The procedure used to perform an action.
* [Organizations](https://github.com/ODM2/ODM2/blob/master/doc/ODM2Docs/core_organizations.md) - A group of people.
* [People](https://github.com/ODM2/ODM2/blob/master/doc/ODM2Docs/core_people.md) - Individuals that perform actions.
* [Processing Levels](https://github.com/ODM2/ODM2/blob/master/doc/ODM2Docs/core_processinglevels.md) - Levels to which data have been quality controlled.
* [Related Actions](https://github.com/ODM2/ODM2/blob/master/doc/ODM2Docs/core_relatedactions.md) - Enables specifying relationships among Actions (e.g., workflows, etc.)
* [Results](https://github.com/ODM2/ODM2/blob/master/doc/ODM2Docs/core_results.md) - The result of an action.
* [Sampling Features](https://github.com/ODM2/ODM2/blob/master/doc/ODM2Docs/core_samplingfeatures.md) - Where or on what an action was performed.
* [Taxonomic Classifiers](https://github.com/ODM2/ODM2/blob/master/doc/ODM2Docs/core_taxonomicclassifiers.md) - Terms for classifying results.
* [Units](https://github.com/ODM2/ODM2/blob/master/doc/ODM2Docs/core_units.md) - Units of measure.
* [Variables](https://github.com/ODM2/ODM2/blob/master/doc/ODM2Docs/core_variables.md) - What was observed.

### ODM2 Extensions ###
The following are extensions to the ODM2 Core:

* [Annotations](https://github.com/ODM2/ODM2/blob/master/doc/ODM2Docs/ext_annotations.md) ([Schema Diagram](http://ODM2.github.io/ODM2/schemas/ODM2_Current/diagrams/ODM2Annotations.html)) - Data qualifying comments and annotations on other entities.
* Controlled Vocabulary ([Schema Diagram](http://ODM2.github.io/ODM2/schemas/ODM2_Current/diagrams/ODM2CV.html)) - Entities for enforcing CVs.
* [Data Quality](https://github.com/ODM2/ODM2/blob/master/doc/ODM2Docs/ext_dataquality.md) ([Schema Diagram](http://ODM2.github.io/ODM2/schemas/ODM2_Current/diagrams/ODM2DataQuality.html)) - Information about the quality of observations.
* [Equipment](https://github.com/ODM2/ODM2/blob/master/doc/ODM2Docs/ext_equipment.md) ([Schema Diagram](http://ODM2.github.io/ODM2/schemas/ODM2_Current/diagrams/ODM2Equipment.html)) - Information for managing field sensors, sampling, or laboratory equipment.
* ExtensionProperties ([Schema Diagram](http://ODM2.github.io/ODM2/schemas/ODM2_Current/diagrams/ODM2ExtensionProperties.html)) - A general extensibility mechanism for ODM2 (adding new attributes).
* External Identifiers ([Schema Diagram](http://ODM2.github.io/ODM2/schemas/ODM2_Current/diagrams/ODM2ExternalIdentifers.html)) - Linking entities in ODM2 to external repositories.
* LabAnalyses ([Schema Diagram](http://ODM2.github.io/ODM2/schemas/ODM2_Current/diagrams/ODM2LabAnalyses.html)) - Information for managing ex situ, sample-based data.
* [Provenance](https://github.com/ODM2/ODM2/blob/master/doc/ODM2Docs/ext_provenance.md) ([Schema Diagram](http://ODM2.github.io/ODM2/schemas/ODM2_Current/diagrams/ODM2Provenance.html)) - Information about versions and provenance.
* [Results](https://github.com/ODM2/ODM2/blob/master/doc/ODM2Docs/ext_results.md) ([Schema Diagram](http://ODM2.github.io/ODM2/schemas/ODM2_Current/diagrams/ODM2Results.html)) - Values for observation results.
* [Sampling Features](https://github.com/ODM2/ODM2/blob/master/doc/ODM2Docs/ext_samplingfeatures.md) ([Schema Diagram](http://ODM2.github.io/ODM2/schemas/ODM2_Current/diagrams/ODM2SamplingFeatures.html)) - Information about sampling features on which observations are made.

### Additional Concepts ###
The following are additional concepts that are important.

* [Controlled Vocabularies: Approach, validation, web hosting](https://github.com/ODM2/ODM2/blob/master/doc/ODM2Docs/concept_controlledvocabs.md)
* Geography, location, and spatial offsets
* Support, Spacing, and Extent
* ...

### ODM2 Best Practices ###
The following are articles that describe best practices for using ODM2:

* [Preparing Site information](https://github.com/ODM2/ODM2/blob/master/doc/ODM2Docs/bp_preparingsiteinformation.md)
* [Preparing Variable information](https://github.com/ODM2/ODM2/blob/master/doc/ODM2Docs/bp_preparingvariableinformation.md)
* [Handling dates and times](https://github.com/ODM2/ODM2/blob/master/doc/ODM2Docs/bp_handlingdatesandtimes.md)
* [Use of NoData values](https://github.com/ODM2/ODM2/blob/master/doc/ODM2Docs/bp_nodatavalues.md)
* [Encode data reported as trace concentration](https://github.com/ODM2/ODM2/blob/master/doc/ODM2Docs/bp_traceconcentrations.md)
* [Encode data for co-located sensors](https://github.com/ODM2/ODM2/blob/master/doc/ODM2Docs/bp_co-locatedsensors.md)
* [Encode data for which the exact date is unknown](https://github.com/ODM2/ODM2/blob/master/doc/ODM2Docs/bp_unknowndates.md)

### New Features of ODM2 ###

We are compiling a brief description of new features of ODM2 to answer the question: ["What can I do now that I couldn't do with ODM 1.1.1?"](https://github.com/ODM2/ODM2/blob/master/doc/ODM2Docs/odm2_newfeatures.md)

### Project WIKI ###
For more information about the project, visit the [wiki](https://github.com/ODM2/ODM2/wiki). 

### View Diagrams of the ODM2 Schema ###
HTML-based diagrams for the current version of the ODM2 schema are at:

* [Current Version](http://ODM2.github.io/ODM2/schemas/ODM2_Current/)

### References ###

See a full list of [ODM2 related references](https://github.com/ODM2/ODM2/wiki/References).