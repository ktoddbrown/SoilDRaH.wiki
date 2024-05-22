
--| annotations |
---|---|
Lead/prep |Read though documentation.|
Do|Annotate the dataset with id-variable-type-entry tuple.|
Measure|Do the annotations match the data? Are the level of method descriptions clear?|

## Definitions and examples

Annotations, or metadata, refers to information about the data.
This can include long names or descriptions of columns, units associated with those columns, control vocabularies, or methods.
Sometimes this also includes context that is applicable to the entire dataset that would be known within the orginal publication but might be lost when moving the data out of that context.
Sample time, location or soil type are examples of data that is often in methods sections or introductions of a report or publication rather then inside a data table, that may be lost when that data is integrated into a larger collection.

While there are many forms that an annotation can take we have settled on a 4 part tuple: (`id`, `of_variable`, `is_type`, `with_entry`)
An id are the column identifiers and often consists of a `table_id` and a `column_id`.
The `table_id` is generally the base name of the csv/tsv file that is associated with the `column_id`, which is an exact match for the names of the columns in the associated tables.
All `column_id` must be associated with a `table_id` but information may be associated with a `table_id` and not a specific column.

**TODO:** described of_variable, is_type, and with_entry. Give examples of one-to-many and many-to-one column-variable matches. Describe control vocabulary annotations. Self define the annotation table.

## Read the documentation

Gathering the information to create an annotation requires reading the contextual information provided with the data.
This can include reading associated publications or reports, reviewing metadata on archives, or talking with a point of contact familiar with the data.
Documentation resources will generally fall into structured machine readable formats (ie EML metadata on an archive), unstructured machine readable (ie text tables or structured lists in pdf documents), and human driven (ie paragraph embedded information or correspondence with other researchers).
While it is possible to create an annotation entirely by hand, often times text processing scripts can help reduce errors when working with machine readable text.
If you do use text processing, documenting that text processing at the end of a integration report is good practice to ensure transparency.
In all cases, running checks on your data annotation structure (described below) will reduce frustrations down the line.

Generally you are looking to identify human readable descriptions of what the columns names refer to, associated units or methods, location, collection time information, and control vocabulary.

## Checking the annotations