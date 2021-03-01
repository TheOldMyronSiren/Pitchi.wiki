# Changes In Manual List Creation Since Version 0.4
In an effort to keep Pitchi as lightweight as possible, we have moved away from using the INI file format for storing lists and adopted the HDF5 format. While this will cause list file sizes to be larger, they will be much faster to read and allow systems with low amounts of memory to load large lists. HDF5 files are more difficult to create for the general user, so we have implemented a built in method of converting lists created with the old INI format into lists with HDF5 format. This can be found in the settings menu under the File group. This means that you can still manually create lists in the INI format, you just have to convert to HDF5 them before they are usable. Themes still use the INI format since those are extremely small files.

_Lists in the INI format will not load, nor will the be automatically converted._ 

A further explanation of the differences between INI and HDF5 can be found [here.](ChoerrySoul)


***

This page gives a simple step by step guide on how to add words to your currently active Pitchi list through a text editor. [Notepad++](https://notepad-plus-plus.org/downloads/) is recommended.


# Basic Info - Read Before Editing!
Pitchi lists are nothing more than [INI](https://en.wikipedia.org/wiki/INI_file) files. If you are not familiar with how these files are formatted, please read the [What Are INI Files](https://github.com/ChoerrySoul/Pitchi/wiki/What-Are-INI-Files) page to get a breakdown of how they work. If you are already familiar with INI files, you can skip down to the guide below.

# Guide
## Reminder
Make sure that whatever list you want to add a word to is the list that is currently active. The currently active list can be seen in the upper left hand corner of the Pitchi window.
### Step 1
Open the text editor of your choice and create a new file.
### Step 2
Move down in your file to add your first word entry. Make sure to leave a one line gap between entries. The formatting for word entries is as followed:
```
[word]
hira = the words hiragana
mora = the words mora count
pap = the words pitch accent pattern
romaji = the words romaji
translation = the words translation 
notes = word usage notes
```
Change the entry sections and option value to match your word and its associated information. The option names (ie. pap, notes) **cannot** be changed.
A completed word entry is as followed:
```
[ごちそうさまでした]
hira = ごちそうさまでした
romaji = gochisōsamadeshita
mora = 9
pap = 3
translation = Thank you for this meal
notes = Used as a more polite variation of ごちそうさま.
```
You can then add additional entries, change the option values as needed. If you enter the same word multiple times, the list **will not load properly**. Remove any duplicate entries for words. This does not affect words that entered using different kanji yet have the same hiragana pronunciation. Your Pitchi list should now look like this:
```
[ごちそうさまでした]
mora = 9
pap = 3
romaji = gochisōsamadeshita
translation = Thank you for this meal
notes = Used as a more polite variation of ごちそうさま.
```
### Step 3
Once you are done adding all of your words to your Pitchi list, save the file as "YOUR_LIST_NAME.lst". You **must** save the file with a ".lst" file extension or else it will not be read. You can save this file wherever you like, however, Pitchi loads the master list (located in the "data" folder in the applications local directory) by default. It is recommended to save your lists in that same directory.