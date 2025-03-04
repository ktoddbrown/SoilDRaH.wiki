
Lead | Do | Measure |
-- | -- | -- |
Prep the spreadsheets and any figure capture software | Transcribe data from text, tables, and figures | Compare and reconcile data from second transcriber |

Transcribing data is probably the first thing that comes to mind with data rescue.
Here we are looking to bring data from a PDF or other format into a more structured machine readable format.
Yes, technically a PDF is machine readable in many cases however there are several issues with PDFs that make this a non-ideal format.
In the end it's often more work to try to automate this portion then it is to go in and transcribe the data via manual entry.

Issues around optical character recognition, special characters, common formatting (like supper/sub scripts), header/footer information, table structures, and figure images; all contribute to a need for a highly manual transcription of PDF documents.
Older PDFs often rely on character recognition to translate the text image into a [ASCII](https://en.wikipedia.org/wiki/ASCII) like text character.
More modern PDFs will often have special characters or formatting which may or may not be correctly read by scripts.
Information like page number or headers/footers will also be read in sequentially with the primary text.
Tables will often have unclear column splits (as far as a text reader is concerned) and sub-tables may require additional considerations.
Finally figures like graphs are completely cryptic to text readers.

# Prep documents

Generally you will have three types of data capture files: a [Markdown](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) for the methods section, a spreadsheet for the table and figure captures, and software for the figure x-y captures.

## Methods

Method sections are critical reference in the curation phase when deciding what measurements are equivalent for a given purpose and important for future data discovery.
Thus the entire methods section should be transcribed, regardless of the specific data needs of the purpose.
In addition, analysis of the cited articles in the methods section can provide key incites when developing vocabularies and ontologies.

With these two motivations in mind, here are some general practices to follow when creating your methods section:

1) Copy and paste the text. This will miss the formatting but, in many cases, reduce typos.
2) Separate paragraphs and headers with an empty line. This will increase the structure of the text file and make it easier to parse in the read function.
3) Capture the formatting of the text using [Markdown](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) with special attention to sections and [mathematics](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/writing-mathematical-expressions).
4) Check your characters. There are common optical recognition errors (0O and l1 for example) that happen when you copy/paste. Do a read through and correct any errors here.
5) Pull the references in the methods section. This includes generating a new [BibTex](https://www.bibtex.org/) file that is separate from the reference for the source. Right now we are putting the reference to the bib entry at the end of the line where it is references with a `@AuthorYear` tag that corresponds to the bib label. This may change in the future (as of spring 2025).

When in doubt, try something. Then bring it to a [SoilDRaH meeting](https://github.com/ktoddbrown/SoilDRaH/discussions) or make a common on the issue associated with the data rescue.

## Tables

Tables in manuscripts are often formatted in such a way that they read well to humans but not to machines.
The challenge with rescuing tables is to balance preservation of the original data model, which has information in it's structure about how the original authors saw their system, with ensuring that it is machine readable.
This balance is subjective and may require discussion between both data transcribers and the reviewer to determine what is best for the particular paper.
When in doubt, try something.

With this in mind, here are some general practices:

1) Use a spreadsheet software for the data entry then export it later to a csv-file that you can archive. Spreadsheets are generally much easier to work with columns in then flat text files, but old spreadsheet files are not always readable by modern software.
2) Be sure to set your spreadsheet to text entries. Spreadsheets try to be clever and guess what type of data you are entering. Numbers are often truncated if they end in a zero, but this looses significant digits. Treat everything as a text when you are transcribing.
3) Use the first row to copy the caption. This will ensure that the table and it's caption are always together. The compromise here is that you have to skip the first row when reading the final csv, no ideal but also not difficult.
4) Sub-table headers may new columns or multi column entires should be repeated. While spreadsheets will merge cells for you, it does not export nicely to csv tables. You should strive to preserve the structure of the data by repeating entries either in the header or as a new column.
