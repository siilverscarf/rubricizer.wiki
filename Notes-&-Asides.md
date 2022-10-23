Currently, only the PDFizer half of the Rubricizer is implemented.

My client is technically Rob (Zomber) but feel free to ask any teacher because it's applicable to them as well (presumably).


***

* This code was created specifically referencing Rob's Newbric Template GSheet for Intro to Fab.
* GApp Scripts' Particulars:
> * Don't forget to save your work; unlike other Google products, I do not think Scripts auto-saves.
> * You will also have to save before running (otherwise it'll run the version at last save).
> * You can highlight and drag text like in a GDoc.
* There may be comments/function descriptions in the code w/ duplicative information. That info should(?) match up to the documentation, so pick whichever one reads easier to you. If it doesn't, please refer to the documentation.
* Most functions don't return anything – they just do stuff to the spreadsheet/print to the execution log.
* "Print" and "log" may be used interchangeably.
* Make copies of your GSheets! The changes made by the Apps Script can't be CTRL+Z'ed (reversion in Document History might be possible; I don't remember if I checked that).
* You might notice that functions run twice if you define it and then call it separately (I think) and I'm not sure if that's intended behavior.
* Link to playlist of various Google Apps Script tutorials: https://youtube.com/playlist?list=PLv9Pf9aNgemv62NNC5bXLR0CzeaIj5bcw.
* I didn't actually get around to making any unit tests. Please just run & see if the output is expected.
> * This may help, should you decide you wanted some tests: https://medium.com/geekculture/taking-away-the-pain-from-unit-testing-in-google-apps-script-98f2feee281d.

***
## Notes From Client(s) (mostly Rob)
* Make the setup instructions for teachers easier.
* Regarding the reformatter, many teachers will be changing their formats next semester/year because they're just trying out a lot of things; said to me to disregard the reformatter for now. Feel free to check back in with him, or make the reformatter work with Alexa's format (which has Canvas Outcomes properly set up).
* Wes said integration with mynueva page not possible for students to work on.
> * However, the Tech Office/equiv. was working on something that would integrate, using his rubric format as template. (Thus he said to prioritize compatibility with other teachers' rubrics' quirks.)

