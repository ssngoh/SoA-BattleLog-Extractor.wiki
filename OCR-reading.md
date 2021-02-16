# Overview
This is the easiest step of all since there is little that you'll need to configure
## Notes
1. If everything is setup properly, ImageTrim.bat automatically run this once the screenshots are processed

## Scripts used
1. LogReader.py

## Software needed
1. pytesseract library
2. Python version 3+ (I tested this on 3.8.7)

## How it works
1. This goes through all the image folder and finds the "out.png" files and does OCR on them. It outputs a text file inside the folder itself.

## Basic Setup
1. Make sure imgPath= is set to where your Image folder is
2. Make sure pytesseract.pytesseract.tesseract_cmd = is set to where your tesseract executable is
3. While it is possible to do tesseract on multiple languages, I recommend you stick to one as the output will be quite unpredictable  

## Output to text comparison
This is what you should get if its done right.  
  
Note the highlighted portion in the right image. This is what happens if you try to translate Korean using only English in the OCR. If there are limited Korean characters, we'll handle this in the parser section instead of the OCR section as its better to just translate one language. 
   
Besides the highlighted words, there are some other weird characters as well. These will all be handled in the parser section.  
The reason is because there are no such characters in the tesseract's English trained data.  
![](https://media.discordapp.net/attachments/810921371886157855/811155112361066516/Screenshot_2021-02-16_164021.png?width=1033&height=560)


## Playing around with ImageMagick
(Recommended) You can try commenting out any of the image processing steps in ImageTrim.bat and see the difference the OCR outputs.   
The default one is the best that I can come out with, but since I am not anywhere close to proficient in image manipulation, you may be able to find something that suits the OCR better than the default settings.



