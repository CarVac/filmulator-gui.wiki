# Overview

The user interface is always topped by five *tabs*, which are
* [Import](https://github.com/CarVac/filmulator-gui/wiki/Basic-guide-to-the-User-Interface#import)
* Organize
* Filmulate
* Output
* Settings

These control the overall mode of the program. You can switch between them at any time without losing work.

At the bottom, in all modes except for Settings, is the *Queue*. The Queue provides a place for images you want to work on.

Most buttons and tools will have thorough tooltips giving you useful information when you hover over the names; if you forget something these provide a quick reference.

# Import

The Import tab currently only has a list of sliders and text entry boxes on the left hand side.

* Set the *Camera UTC Offset* slider to tell the program what time zone the camera is set to. This is remembered across editing sessions so you don't have to change it unless you actually change it on your camera(s).
* Select a directory to import from. Either type it in, or click on the *Select a Directory* button to use a graphical dialog box. It will recursively search all subdirectories for raw photos.
* Set the *Local UTC Offset* slider to tell the program what time zone the *photos were taken in*. This does not refer to the time zone setting of the computer you're sitting at. This *only* affects what year/month/day filesystem folders the images are sorted into, in case you ever are accessing the photos using a normal file browser outside of Filmulator.
* Set the destination directory for the import. For example, you may want to set it to your Photos directory, or a subfolder of that if you want to have the root of your Photos directory clean. If the root directory doesn't exist (say if you typed it in), it will be created.
* Set an optional destination for a simultaneous backup of your raw files when you import. If this does not exist, (for example, if it's an external hard disk that's not connected) it will not be created and the files will not be backed up.
* Set the directory structure of the files. This has considerable flexibility. You can use date and time string descriptors (as shown in the below table) as long as they're separated by punctuation, and you can also use words and phrases in 'single quotes'.

| Expression | Output 
| ---------- | ------ |
| d | the day as a number without a leading zero (1 to 31) |
| dd | the day as a number with a leading zero (01 to 31) |
| ddd | the abbreviated localized day name ('Mon' to 'Sun') |
| dddd | the long localized day name ('Monday' to 'Sunday') |
| M | the month as a number without a leading zero (1 to 12) |
| MM | the month as a number with a leading zero (01 to 12) |
| MMM | the abbreviated localized month name ('Jan' to 'Dec') |
| MMMM | the long localized month name ('January to 'December') |
| yy | the year as a two-digit number (00 to 99) |
| yyyy | the year as a four digit number |
| h | the hour without a leading zero (0 to 23 or 1 to 12 if AM/PM display) |
| hh | the hour with a leading zero (00 to 23 or 01 to 12 if AM/PM display) |
| H | the hour without a leading zero (0 to 23, even if AM/PM display) |
| HH | the hour with a leading zero (00 to 23, even if AM/PM display) |
| m | the minute without a leading zero (0 to 59) |
| mm | the minute with a leading zero (00 to 59) |
| s | the second without a leading zero (0 to 59) |
| ss | the second with a leading zero (00 to 59) |
| AP or A | use AM/PM display. *AP* or *A* will be replaced by either 'AM' or 'PM'. |
| ap or a | use am/pm display. *ap* or *a* will be replaced by either 'am' or 'pm'. |

* Choose whether to enqueue each photo as it is imported, or to wait until later to enqueue them. If you only want to process a few out of a big import batch, turn this switch off.
* Import. Press this button to begin importing. Pressing it a second time does little harm; it'll scan through the same source directory a second time but it won't actually process the photos a second time.
* The progress bar. Hover your mouse over it for a numerical version of its progress.