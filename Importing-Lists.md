# Changes In Manual List Creation Since Version 0.4

In an effort to keep Pitchi as lightweight as possible, we have moved away from using the INI file format for storing lists and adopted the HDF5 format. While this will cause list file sizes to be larger, they will be much faster to read and allow systems with low amounts of memory to load large lists. HDF5 files are more difficult to create for the general user, so we have implemented a built in method of converting lists created with the old INI format into lists with HDF5 format. This can be found in the settings menu under the File group. This means that you can still manually create lists in the INI format, you just have to convert to HDF5 them before they are usable. Themes still use the INI format since those are extremely small files.

Lists in the INI format will not load, nor will the be automatically converted.

A further explanation of the differences between INI and HDF5 can be found here.

***

This page gives a simple step by step guide on how to import a list into your currently active Pitchi list.

# **WARNING**

This will _**merge**_ the imported list with with your currently active list, importing _**every**_ word! If you're are wanting to just add individual words, please check out the [Add Word(s) Through GUI](https://github.com/ChoerrySoul/Pitchi/wiki/Add-Word(s)-Through-GUI) and [Add Words(s) Through Text Editor](https://github.com/ChoerrySoul/Pitchi/wiki/Add-Word(s)-Through-Text-Editor) pages.

# Guide
### Reminder
Make sure that whatever list you want to import into is the list that is currently active. The currently active list can be seen in the upper left hand corner of the Pitchi window.
### Step 1
Click the gear icon located just above the search bar.
### Step 2
_***The list you are opening is the list you want to add words from, not the list you adding words to!***_
Click the "Import...." button underneath the "File" section. Navigate to the list you wish to import and open it.
### Step 3
A window will pop up telling you how many words were added to your currently active list and how many words (if any) were not added since they were flagged as duplicates. 

If you are wanting to remove a certain word from your currently active list, please refer to the [What Are INI Files](https://github.com/ChoerrySoul/Pitchi/wiki/What-Are-INI-Files) and the [Add Word(s) Through Text Editor](https://github.com/ChoerrySoul/Pitchi/wiki/Add-Word(s)-Through-Text-Editor) pages for a breakdown of how Pitchi lists are structured and how to create/edit them.