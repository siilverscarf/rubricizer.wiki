> _This is the second half of the Rubricizer; it operates mainly in the Rubric tab & cycles through students and saves the resulting rubric as a PDF._

Notes:
* Been ignoring errors that happen after the "completed pdf_izer" message is logged.


***
# Function Details
***

### "pdf_obtain_info"
**Parameters:** none

**Returns:**
1. Spreadsheet ID
2. Name of GDrive folder to save the PDF to
3. Name to save PDFs as

**Defaults:**
1. Folder Name: "rubric_download"
2. PDF Name: "STUDENTNAME_Rubric"

In the spreadsheet, puts pop-up prompts for the user to enter information in (where to save the files to, what to name the PDFs). Terminates program if user cancels/exits; they'll have to run the code again to re-enter info.

**Logs:** ssID, Folder name, PDF name.

***
### "pdf_izer"
**Parameters:**
1. Rubric tab (via .getsheetby__ function)

The main loop of the PDFizer. Iterates through students by way of changing the # in cell A1 of the Rubric tab (which has some GSheets lookup functions going on, and will autofill the grades of the student with that # as student ID), and calls createPDF for each.

**Logs:** begin/end messages, whether the function's already been run, & the name of the student.

***
### "pdf_createPDF"
**Function taken from here:** https://developers.google.com/apps-script/samples/automations/generate-pdfs

**Parameters:**
1. Spreadsheet ID
2. Rubric tab via .getsheetby
3. Name to save PDFs as
4. Name of GDrive folder to save the PDF to

The function that actually does everything. Creates the PDF by opening the URL of the spreadsheet with "/export" & print settings at the end, then saves a file of that to the GDrive folder given by "getFolderByName". Includes a retry-after-delay loop with a constant sleep time of 3000 milliseconds. to handle Error 429 "Too Many Requests"s.

**Logs:** begin/end messages, the range of cells captured in the PDF, if an error is caught by the retry-after-delay loop and how many times it's retried.

***
### "pdf_getFolderByName_"
**Function taken from here:** https://developers.google.com/apps-script/samples/automations/generate-pdfs

**Parameters:**
1. Name of GDrive folder to save the PDF to (doesn't have to exist yet)

**Returns:**
1. A GDrive folder named whatever you indicated

Returns a folder to save all the PDFs to. It uses the DriveApp to check the folder the rubric GSheet is stored in for a folder w/ the name you indicated in parameters, and returns that. If there isn't one, it'll make one for you.

**Logs:** nothing.

***
### "pdf_getFolderByName_confirmation"
**Function taken from here:** https://developers.google.com/apps-script/samples/automations/generate-pdfs

**Parameters:**
* Name of GDrive folder to save the PDF to

Literally just calls getFolderByName to check it's working.

**Logs:** folder name, ID, & description.
