# Changes In Manual List Creation Since Version 0.4
In an effort to keep Pitchi as lightweight as possible, we have moved away from using the INI file format for storing lists and adopted the HDF5 format. While this will cause list file sizes to be larger, they will be much faster to read and allow systems with low amounts of memory to load large lists. HDF5 files are more difficult to create for the general user, so we have implemented a built in method of converting lists created with the old INI format into lists with HDF5 format. This can be found in the settings menu under the File group. This means that you can still manually create lists in the INI format, you just have to convert to HDF5 them before they are usable. Themes still use the INI format since those are extremely small files.

_Lists in the INI format will not load, nor will the be automatically converted._ 

A further explanation of the differences between INI and HDF5 can be found [here.](ChoerrySoul)


***


# Why Do I Need To Know INI Files?
Pitchi uses the INI files to store its list and theme information. While the system itself only consists of two parts, it can be intimidating if you have never edited config files before. This page will explain how they work and their structure so that you can create your own Pitchi lists and themes manually.

## What Are INI Files?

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