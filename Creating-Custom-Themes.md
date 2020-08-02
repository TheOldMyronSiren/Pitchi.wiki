This page gives an explanation on how to create custom themes for Pitchi. [Notepad++](https://notepad-plus-plus.org/downloads/) is recommended.
# Basic Info - Read Before Editing!
Pitchi uses [INI](https://en.wikipedia.org/wiki/INI_file) files for storing theme information. If you are not familiar with how these files are formatted, please read the [What Are INI Files](https://github.com/ChoerrySoul/Pitchi/wiki/What-Are-INI-Files) page to get a breakdown of how they work. If you are already familiar with INI files, you can skip down below.

# Guide
## Intro
Pitchi supports the usage of custom made themes. These themes let the user change the colours of various objects as well as the icons of several buttons. A default and dark theme are created the first time Pitchi is started and are recreated if they are ever missing. The default theme is used as a fallback as well for all custom themes, meaning, that if a colour/icon option is not provided in a custom theme, the default theme's colour/icon will be used instead. This means if all you want to do is change the colours of a few objects, then your new theme will consist of solely an INI file.
### Colours
There a quite a few variables that Pitchi uses to identify the colours for its content. These variables allow Pitchi to be customized to fit the users desired pallet. There variables are as followed:
* background
* title_bg
* title_fg
* header_bg
* top_menu_bg
* side_bar_bg
* text_bg
* text_fg
* result_fg
* pap_fg
* highlight_bg
* settings_bg
* tab_bg
* tab_fg
* button_bg
### Icons
Each one of these variables are stored in an theme.ini file within a theme folder. Along with this INI file there are also 7 PNG files that can be changed as well. These PNGs are used for various buttons and frames in Pitchi. They can replaced with any image so long as they are in a PNG format. They are scaled down when loaded into Pitchi to match the intended size. These icons are as followed:
* exit
* max
* mini
* search-bar
* search-button
* settings
* window
## Creating A New Theme
### Step 1
Navigate to your theme folder (located within the data folder in Pitchi's local directory) and create a new folder. The name of this folder will be the name of your new theme.
### Step 2
Inside of your newly created theme folder, create a new text file and open it. Alternatively, you could copy the theme.ini file from another theme and paste it into your new theme folder.
### Step 3
Paste into your text file the following:
```ini
[Theme]
background = #262626
title_bg = #303030
title_fg = #FFFFFF
header_bg = #3b3b3b
top_menu_bg = #474747
side_bar_bg = #3b3b3b
text_bg = #303030
text_fg = #FFFFFF
result_fg = #FFFFFF
pap_fg = #FFFFFF
highlight_bg = #ff5d97
settings_bg = #595959
tab_bg = #3b3b3b
tab_fg = #FFFFFF
button_bg = #3b3b3b
```
### Step 4
Configure your theme to your liking. 

**Note:** Each option needs be assigned a hexadecimal color codes. You can use [this Google colour picker](https://www.google.com/search?q=color+picker) to select your colours.

Once you are done, save the file with the .ini file extension.
### Step 5 (Optional)
You can further configure your theme while Pitchi is open to see your changes faster. The theme can be applied through the settings menu. 