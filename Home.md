# Welcome to the SoA-BattleLog-Extractor wiki!

## There are 2 projects in this repository.
1. Sinoalice Battlelog extractor and parser
2. Using a discord bot to display queries from SQL.

## Notes
1. If you don't have any programming experience, its going to be hard to do the one time initial setup as well as understanding how to fix certain errors
2. The one time initial setup for this will take a while to do (Depending on how many features you want)
3. The values in the scripts provided are working with the hardware that I am using. You may require different values.
4. I've only tested this using my own phone that is not rooted or anything suspicious (Samsumg Galaxy S7 Edge)
5. This has not been tested on an emulator, so I don't know what will happen if you try it there.

## Caveats 
We are using OCR to read the screenshots. However, OCR itself has a lot of limitations
1. We are not able to differentiate between players with the same name.
    a. Eg, if everyone in the guild is called Alice, we won't know who is who since the battlelog will only show Alice  
2. OCR does very badly when multiple languages are used  
    a. If half the guild has non English names, the OCR will probably output quite a bit of rubbish which will take a long time to clean
3. The training data that the OCR uses doesn't contain special characters and the trained font is different from SoA's font.  
    a. Special characters like a heart, arrow or some other non alphabetical characters will show up as some weird text after the OCR reads it, but as long as its not too extreme, you can edit the parser to take care of that.  
    b. Since the trained data font is different from SoA's font, there will be a few mistranslations, especially regarding names. At this point, we'll require manual fixing for that in the parser step.  
    c. Another way is to use a trained data file that matches the font that SoA is using and manually add in those special characters. However, this is out of the scope of this project for now.  
4. The parser portion only works if the language setting of the game is set to English  
   a. It is possible to make it work in other languages with a bit of work, but I've never actually tried it.


## Software used
1. Visual Studio
2. Android Studio (adb is required)
3. MySQL Workbench (Only for the 2nd project)
4. ImageMagick https://imagemagick.org/script/download.php#windows
5. pytesseract (You can also use pip to install this) https://pypi.org/project/pytesseract/

## Languages
1. C#
2. Python 3.8.7 (3 and above should be okay)
3. Windows Batch scripting
4. MySQL

# Battlelog Extractor 
## Overview
The Battlelog Extractor is done by taking screenshots from the battlelog and then the images are sent to be processed so that the OCR can read them better. After that, we parse the images and output csv/excel files. 

Note that the Extractor is around ~90-95% accurate, but that should be enough to get a feel of the other guild.
## Extraction Steps
1. Screenshot automation
2. Screenshot Processing
3. OCR reading
4. Parser
5. Output to CSV/Excel
### Optional Steps
1. (After step 5 is done) Inserts the output csv/excel data into MySQL and show them using discord bot
2. (This is an optional part of step 5). Setup google drive API to download google sheets so that we can use the values inside there to populate what we need for advanced features in the parser. (Without this we can also do it by putting in the values locally but its more troublesome as you'll need to do it alone)
