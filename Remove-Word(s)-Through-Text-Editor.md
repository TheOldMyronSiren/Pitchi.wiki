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
