# Changes In Manual List Creation Since Version 0.4
In an effort to keep Pitchi as lightweight as possible, we have moved away from using the INI file format for storing lists and adopted the HDF5 format. While this will cause list file sizes to be larger, they will be much faster to read and allow systems with low amounts of memory to load large lists. HDF5 files are more difficult to create for the general user, so we have implemented a built in method of converting lists created with the old INI format into lists with HDF5 format. This can be found in the settings menu under the File group. This means that you can still manually create lists in the INI format, you just have to convert to HDF5 them before they are usable. Themes still use the INI format since those are extremely small files.

_Lists in the INI format will not load, nor will the be automatically converted._ 

A further explanation of the differences between INI and HDF5 can be found [here.](ChoerrySoul)

***

This page gives a step by step guide on how to remove words from a Pitchi list through a text editor. [Notepad++](https://notepad-plus-plus.org/downloads/) is recommended.
# Basic Info - Read Before Editing!
Pitchi lists are nothing more than [INI](https://en.wikipedia.org/wiki/INI_file) files. If you are not familiar with how these files are formatted, please read the [What Are INI Files](https://github.com/ChoerrySoul/Pitchi/wiki/What-Are-INI-Files) page to get a breakdown of how they work. If you are already familiar with INI files, you can skip down to the guide below.

# Guide
### Step 1
Open the Pitchi list you want to remove a word from in your text editor of choice.
### Step 2
Find the section in the list that corresponds to the words you want to remove. It should look like this:
```
[WORD]
mora = 4
pap = 0
romaji = word
translation = translation
notes = Usage notes
```
### Step 3
Delete the section along with its 5 options.
### Step 4
Save the edited Pitchi list over itself or save it as a new list. Lists **must** be saved with the ".lst" file extension!
