
Data Harmonization - Input | Lead | Do | Measure
-- | -- | -- | --
Identify data variables for harmonization | Review level 0 data and purpose | Summarize what SoilDRaH vocabulary `of_variable` will be used and where the data elements in level 0 are. | Expert Review: Does this capture the data that needs to be harmonized?

Identify the data variables entails documenting the connection to the SoilDRaH [`of_variable`](https://github.com/ktoddbrown/SoilDRaH/blob/main/data/semantics/SoilDRaHVocabulary_of_variable.csv). 

To do this you 
  1) review both the level 0 data and the current SoilDRaH `of_variable`,
  2) create a list of the proposed `of_variable` that you expect to use. 
    + This will likely change when you start coding but we are looking for a starting point. 
    + Focus on variables that are relevant for the motivated data curation (e.g. [HiCSC](https://github.com/ktoddbrown/SoilDRaH/wiki/Hawaii-SOC))
    + Identify any new variables that you expect to need to describe the dataset
  3) create a new issue with this list and link it to the original data rescue issue.

Expert evaluation should check that
  1) the data rescue is complete and in the correct branch (`main` as of 2025-10)
  2) data elements identified in the original data rescue issue are included in the proposed `of_variable` list
  3) there are no obvious disconnects between the vocabularies in the data rescue and `of_variable`

To start this you should have a identified the original data rescue issue and a complete data rescue on the main branch located in a `data/rescue/AuthorYYYY` folder.

At the end of this you should have a plan for the data harmonization in the form of a new issue containing the variables you need to harmonize.