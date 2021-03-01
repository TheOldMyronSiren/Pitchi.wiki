# Change In Manual List Creation Since Version 0.4
In an effort to keep Pitchi as lightweight as possible, we have moved away from using the INI file format for storing lists and adopted the HDF5 format. The information below is still relevant to how INI files work, however, Pitchi does not support lists created in INI. They can be converted using the tool under the File group in settings.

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