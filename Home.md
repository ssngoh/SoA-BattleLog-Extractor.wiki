# Welcome to the SoA-BattleLog-Extractor wiki!

## There are 2 projects in this repository.
1. Sinoalice Battlelog extractor and parser
2. Using a discord bot to display queries from SQL.

## Notes
1. If you don't have any programming experience, its going to be hard to do the one time initial setup as well as understanding how to fix certain errors
2. The one time initial setup for this will take at least a while to do (Depending on how many features you want)
3. The values in the scripts provided are working with the hardware that I am using. You may require different values.
4. This only works for an android phone as well as the windows OS.

## Software used
1. Visual Studio
2. Android Studio (adb is required)
3. MySQL Workbench
4. ImageMagick https://imagemagick.org/script/download.php#windows
5. pytesseract (You can use pip to install this)

## Languages
1. C#
2. Python 3.8.7 (3 and above should be okay)
3. Batch scripting

# Battlelog Extractor 
## Overview
The Battlelog Extractor is done by taking screenshots from the battlelog and then the images are sent to be processed so that the OCR can read them better.
After that, we parse the images and output csv/excel files.
Note that the Extractor is not 100% accurate. Its around ~90-95% accurate, but that should be enough to get a feel of the other guild.
## Extraction Steps
1. Screenshot automation
2. Screenshot Processing
3. OCR reading
4. Parser
5. Output to CSV/Excel


### 1. Screenshot Automation
