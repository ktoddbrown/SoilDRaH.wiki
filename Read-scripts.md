
-- | Read scripts
-- | --
Lead/prep | Understand the data model.
Do | Transform the dataset into a standardized id-variable-type-entry tuple.
Measure | Are the transformations that the data went through clear (good comments)?

The intent of this phrase of the work flow is to access the data and transform it into a common data model (or data structure).
While each read script is unique, there are three general phases:

  1) download the data and associated documentation,
  2) read the data into the environment,
  3) merge all the data into a single long table.

# Downloads

Data should be sourced from a publicly available archive with permanent URLs.
In the download phase the data is downloaded from the archive (generally using the `download.url` function in R) to a local folder identified by the user.
All associated tables and documentation in that data package should be downloaded if possible (and reasons for deviations from this noted in the comments).
For some particularly large files it is advisable to put a message before the download asking the user to manually download the data to the desired folder but generally a download command should still be included for clarity.

# Loading the data

Data should then be loaded into the R environment.
Currently this project uses the `readr::read_*` family of functions, and text strings should be read in whenever possible to avoid numerical error, mangled date strings, and other issues that will be taken care of in the QA/QC phase.
In addition, the data annotations for this data should be read in as well.

This collection of data frames is sometimes referred to as Level 0 data (following the Environmental Data Initiative's Thematic Standardization approach [https://edirepository.org/resources/thematic-standardization](https://edirepository.org/resources/thematic-standardization))

# Shoestring the data

Finally the data tables need to be joined into a single table and the pivoted to create an id-variable-type-entry tuple.
To do this, first identify the shared columns and any foreign keys connecting the individual tables.
Then use the appropriate `dplyr::*_join` function to cross reference these columns and merge the tables together.
Next take the annotations table and filter it for the rows that pertain to the column entry data (see [Annotations](https://github.com/ktoddbrown/SoilDRaH/wiki/Annotations)) and remove the `with_entry` column from the annotations to leave the `table_id`, `column_id`, `of_variable`, and `is_type`.
Add a row_number to the large table or otherwise keep track of the row id, and then `tidyr::pivot_longer` all columns except the row_number into a `column_id` and `with_entry` pairing.
You should now have three columns that make up this new shoestring or long data table: `row_number`, `column_id`, and `with_entry`.
Merge this with your annotations to populate the `of_variable` and `is_type` for your long data table.

Often `table_id` can be dropped but you may need find a solution if distinct variables are coded to the same column name across different tables.

# FAQ

## What is a data model?

A data model refers to the structure of the data.
Generally this includes the tables and their associated columns as well as any associated meta-data that is not in the primary tables.

## Why work with archived data?

Generally we strive to work only with data sets that are publicly available on an archive.
Data on public archives is stable and not going to change.
This stability means that work invested into annotations and working with the data tables will not need to be repeated as the orginal data model evolves.
