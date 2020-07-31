[Home](https://github.com/wizden/Searcher/wiki)

## Usage
### Searching
* On first run, the program asks if it should create a preferences file. This is an XML file used to record the last 10 searches. The file also allows customisation of the user interface. It is saved in the same location as the executable.

* To search, ensure that the _Directory_, _Find What_ and _Filters_ are provided with the location, text and file extensions are provided. To search in multiple locations for multiple text values, separate each item by using the semi-colon ( ; ) character. If the preferences file is used, the separation character can be changed by altering the _SeparatorCharacter_ element.

* When searching for multiple text, if "all" items must exist in each file being searched, set the dropdown next to the _Find What_ textbox to "All", otherwise leave it at "Any".

* If no file extensions are provided, the default is set as . for all files. This can lead to slower searches depending on the number of files. To improve performance, provide the extensions if known - e.g. .txt; .docx - to search text and Word documents.

* If certain files/directories are to be excluded from searching, after performing the search, right-click the file and select either _Always exclude file from search_ or _Exclude directory from search_ menu option.

* To quickly view the current line and the nearby text/lines, double-click the line to open a popup window.

* Regular expressions (with multi-line) can be used for the text being searched.

* In the progressbar, you may occasionally see "Processed Files (n of n) - Found x matches in y files", where "n" is smaller than "y". This as it stands is correct. The "n" is smaller as it only counts the zip/archive file as a single file, where as "y" counts the contents within the archive as well.

* To see the list of files that were searched in the current criteria, click the progress bar. This lists the excluded files/directories as well, which can be re-included.

* The preferences file can be used to:
    * Alter background and highlight colour using HEX colour codes (See https://htmlcolorcodes.com/)
    * Increase the number of historical searches stored
    * Modify the default separator character ( ; ) to another value

[Home](https://github.com/wizden/Searcher/wiki)