This page gives a simple step by step guide on how to add words to your currently active Pitchi list through a text editor. [Notepad++](https://notepad-plus-plus.org/downloads/) is recommended.
# Basic Info - Read Before Editing!
Pitchi lists are nothing more than [INI](https://en.wikipedia.org/wiki/INI_file) files. If you are not familiar with how these files are formatted, please read this section to get a breakdown of how they work. If you are familiar with INI files, you can skip down to the guide below.
INI files have two basic parts: sections and options. Sections are defined with brackets. For example, if we wanted to create a section titled "Audio Settings" we would add:
```
[Audio Settings]
```
Brackets define this as a section, allowing it to be addressed by the name "Audio Settings". Options are then attached to these sections and given values. To add an option to a section, just define it with a name and then give it a value. For example, if we wanted to add three options to our section "Audio Settings" we would add:
```
main = 100
music = 85
voices = 50
```
This combined with the "Audio Settings" section would be:
```
[Audio Settings]
main = 100
music = 85
voices = 50
```
This ties the options "main", "music", and "voices" to the section "Audio Settings". Now to add multiple sections to the file, we just repeat the process:
```
[Audio Settings]
main = 100
music = 85
voices = 50

[Graphics Settings]
resolution = 1920x1080
detail = high
reflections = on
shadows = medium
```
You can even have the same options within different sections:
```
[Audio Settings]
main = 100
music = 85
voices = 50

[Graphics Settings]
resolution = 1920x1080
detail = high
reflections = on
shadows = medium

[Audio Settings Quiet Mode]
main = 50
music = 47
voices = 25
```
Even if multiple sections with the same options will not conflict with each other.
# Guide
## Reminder
Make sure that whatever list you want to add a word to is the list that is currently active. The currently active list can be seen in the upper left hand corner of the Pitchi window.
### Step 1
Open the text editor of your choice and create a new file.
### Step 2
At the top of your new file adding this block:
```
[Info]
word count = 0
```
You do not need to worry about updating the word count manually (although you can if you want to). Pitchi will automatically correct the word count as needed.
### Step 3
Move down in your file to add your first word entry. Make sure to leave a one line gap between entries. The formatting for word entries is as followed:
```
[word]
mora = 0
pap = 0
romaji = romaji
translation = translation 
notes = notes
```
Change the entry sections and option value to match your word and its associated information. The option names (ie. pap, notes) **cannot** be changed.
A completed word entry is as followed:
```
[ごちそうさまでした]
mora = 9
pap = 3
romaji = gochisōsamadeshita
translation = Thank you for this meal
notes = Used as a more polite variation of ごちそうさま.
```
You can then add additional entries, change the option values as needed. If you enter the same word multiple times, the list **will not load**. Remove any duplicate entries for words. This does not affect words that entered using different kanji yet have the same hiragana pronunciation. Your Pitchi list should now look like this:
```
[Info]
word count = 0

[ごちそうさまでした]
mora = 9
pap = 3
romaji = gochisōsamadeshita
translation = Thank you for this meal
notes = Used as a more polite variation of ごちそうさま.
```
### Step 4
Once you are done adding all of your words to your Pitchi list, save the file as "YOUR_LIST_NAME.lst". You **must** save the file with a ".lst" file extension or else it will not be read. You can save this file wherever you like, however, Pitchi loads the master list (located in the "Data" folder in the applications local directory) by default. It is recommended to save your lists in that same directory.