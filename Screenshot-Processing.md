# Overview
This step processes the screenshot that was taken from BattleLogScreenshot.bat  
We process the screenshot because OCR reading does better when the screenshot is processed in a certain way  
https://tesseract-ocr.github.io/tessdoc/ImproveQuality

## Notes
1. If everything is setup properly, BattleLogScreenshot.bat will run ImageTrim.bat automatically once the screenshots have all been taken

## Scripts used
1. ImageTrim.bat

## Software needed
1. ImageMagick. (We'll be using its CLI functionality). To test if its working, open a cmd window and type magick -version

## How it works
1. We'll process the images first. (See image processing step by step run through)
2. Once that is done, we'll join the images together vertically. This will also ensure that cut off text due to screenshots are joined properly with one another.  (See joining images run through)

## Basic Setup
1. You'll need to have the screenshots from the BattleLogScreenshots.bat 
2. For the values used in -gravity North and South (383 and 409 respectively), they are working for the default getEvent value in BattleLogScreenshot.bat.  
   a. If you are using different values from the default, you may need to change the values for those 2 lines

# Image processing step by step run through
## Original Image  
![](https://media.discordapp.net/attachments/810921371886157855/811120924295954442/0.png?width=315&height=560)
## First Step
**magick convert %%~ni.png -gravity North -chop 0x383 +repage %%~ni.png**   
This cuts the top part of the image as we don't want to send the information at the top to the OCR  
![](https://media.discordapp.net/attachments/810921371886157855/811121905818009660/0.png?width=393&height=559)
## Second Step
**magick convert %%~ni.png -gravity South -chop 0x409 +repage %%~ni.png**  
This cuts the bottom part of the image as we don't want to send the information at the top to the OCR  
Note that we do not cut at the bottom line because there is a slightly black overlay there  
![](https://media.discordapp.net/attachments/810921371886157855/811122776483561482/0.png?width=536&height=560)
## Third Step
**magick convert %%~ni.png -gravity East -chop 100x0 +repage %%~ni.png**  
Take away the scroll  
![](https://media.discordapp.net/attachments/810921371886157855/811123747938631742/0.png?width=486&height=560)
## Fourth Step
**magick convert %%~ni.png -fuzz 40%% -fill white +opaque black %%~ni.png**  
Change the image to black and white because OCR reading works better in those 2 colors   
![](https://media.discordapp.net/attachments/810921371886157855/811123985340301322/0.png?width=486&height=560)
## Fifth Step
**magick convert %%~ni.png -sharpen 0x10 %%~ni.png**    
Sharpen the text as it has became a bit faded due to the previous step.    
![](https://media.discordapp.net/attachments/810921371886157855/811124574555996170/0.png?width=486&height=560)
## Sixth Step
**magick convert %%~ni.png -morphology erode diamond:1.6 %%~ni.png**    
2nd pass for sharpening. We'll start to join the images vertically after this.     
![](https://media.discordapp.net/attachments/810921371886157855/811125029151571978/0.png?width=486&height=560)
