## Description
This utility is intended to help in search/grep for multiple content in multiple locations for multiple file types. It mainly supports the ASCII and UNICODE file formats.

## Main features
* Search multiple directories for multiple content based on multiple file extensions.
* Allows searching in Word (docx), Excel (xlsx), Powerpoint (pptx) and PDF (pdf) documents.
* Allow searching in archives - .zip, .7z, .rar, .tar and .gz
* Page numbers in Word (docx) may not be exact using OpenXML(see http://officeopenxml.com/WPsection.php)
* Search using regular expressions.
* Shows list of files that were searched.
* Exclude files/directories from being searched in the current session or always.
* Open text files in preferred editor.
* Navigate to file location in explorer.
* Quickly view file content in a popup.
* Advanced configuration allows changing backcolour and displaying search execution times.
* Customise the UI based on settings in the preferences file (if set)
* No installer. Setup / installation not required.

## Usage
### Searching
* On first run, the program asks if it should create a preferences file. This is an XML file is used to record the last 10 searches. The file also allows customisation of the user interface. It is saved in the same location as the executable.

* To search, ensure that the _Directory_, _Find What_ and _Filters_ are provided with the location, text and file extensions are provided. To search in multiple locations for multiple text values, separate each item by using the semi-colon ( ; ) character. If the preferences file is used, the separation character can be changed by altering the _SeparatorCharacter_ element.

* When searching for multiple text, if "all" items must exist in each file being searched, set the dropdown next to the _Find What_ textbox to "All", otherwise leave it at "Any".

* If certain files/directories are to be excluded from searching, after performing the search, right-click the file and select either _Always exclude file from search_ or _Exclude directory from search_ menu option.

* To quickly view the current line and the nearby text/lines, double-click the line to open a popup window.

* Regular expressions (with multi-line) can be used for the text being searched.

* To see the list of files that were searched in the current criteria, click the progress bar.