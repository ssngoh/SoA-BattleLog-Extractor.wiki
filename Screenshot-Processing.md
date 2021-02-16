# Overview
This step processes the screenshot that was taken from BattleLogScreenshot.bat  
We process the screenshot because OCR reading does better when the screenshot is processed in a certain way  
https://tesseract-ocr.github.io/tessdoc/ImproveQuality  
1. [Image Processing Step by step run through](https://github.com/ssngoh/SoA-BattleLog-Extractor/wiki/Screenshot-Processing#image-processing-step-by-step-run-through)
2. [Joining Images](https://github.com/ssngoh/SoA-BattleLog-Extractor/wiki/Screenshot-Processing#joining-images)
3. [Joining Images - OCR Limitations](https://github.com/ssngoh/SoA-BattleLog-Extractor/wiki/Screenshot-Processing#joining-images---ocr-limitations)
4. [Joining Images - Error Margin](https://github.com/ssngoh/SoA-BattleLog-Extractor/wiki/Screenshot-Processing#joining-images---error-margin)

## Notes
1. If everything is setup properly, BattleLogScreenshot.bat will run ImageTrim.bat automatically once the screenshots have all been taken

## Scripts used
1. ImageTrim.bat

## Software needed
1. ImageMagick. (We'll be using its CLI functionality). To test if its working, open a cmd window and type magick -version

## How it works
1. We'll process the images first. (See image processing step by step run through)
2. Once that is done, we'll join the images together vertically. This will also ensure that cut off text due to screenshots are joined properly with one another.  (See joining images run through)
3. We'll run the OCR part automatically after this.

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
Change the image to black and white because OCR reading works better in those 2 colors.  
We'll start to join the images vertically after this.  
![](https://media.discordapp.net/attachments/810921371886157855/811123985340301322/0.png?width=486&height=560)

# Joining Images
Now that our images are all processed, its time to join them vertically. This is when you'll know if the values you used in the two commands are correct or wrong. If they are correct, the images should join seamlessly. 
 - magick convert %%~ni.png -gravity North -chop 0x383 +repage %%~ni.png
 - magick convert %%~ni.png -gravity South -chop 0x409 +repage %%~ni.png

## First Step
I'll use 2 images that have been processed as an example. These are the raw images    
![](https://media.discordapp.net/attachments/810921371886157855/811141074088755210/Screenshot_2021-02-16_154433.png?width=1035&height=560)  

## Second Step
The images are then processed as detailed in the section above.  
Note that there seems to be a problem because the text at the bottom is cut off. This is expected as there is no fixed place to completely screenshot the entire combat block.  
![](https://media.discordapp.net/attachments/810921371886157855/811141471210176553/Screenshot_2021-02-16_154617.png?width=1037&height=560)  

## Third Step
**magick convert -append !imagesStr! out.png**  
This combines the images vertically and outputs a combined image named out.png.  
By combining the images, we managed to fix the text cut off issue!  
This is when you know that the screenshot that you've taken is working properly or not. If combining messes up your text, it means either  
     a. You need to redo your getEvent values from the BattleLogScreenshot.bat  
     b. You may need to change the values on where to crop the images. (default is 383 and 409)  
![](https://media.discordapp.net/attachments/810921371886157855/811141637744754688/out.png?width=364&height=838)  

## Fourth Step
**magick convert out.png -bordercolor White -border 10x10 out.png**  
This just adds a white border for better OCR reading  
  
**magick convert out.png -alpha off out.png** 
Takes away alpha as we don't want any transparency  
  
**magick convert -units PixelsPerInch out.png -density 300 out.png** 
Sets the image to 300 DPI as recommended by the OCR  

## Fifth Step
**magick convert out.png -morphology erode diamond:1 out.png**  
https://legacy.imagemagick.org/Usage/morphology/#erode  -> If you are interested in how it works.  
As the text is quite faint, we'll be doing our first pass of sharpening here.  
Before on the left, after on the right  
![](https://media.discordapp.net/attachments/810921371886157855/811144381599186954/Screenshot_2021-02-16_155752.png?width=1037&height=560)

## Sixth Step
**magick convert out.png -sharpen 0x1 out.png**  
We'll be doing one more sharpening pass in case anything was missed out and we are done!  
Before on the left, after on the right   
![](https://media.discordapp.net/attachments/810921371886157855/811144939743739964/Screenshot_2021-02-16_160008.png?width=1037&height=560)

# Joining Images - OCR limitations
Because the OCR has a limit of reading images that has a dimension of 32767 either width or height, we can only join 26 images together or else we'll get an error.  
This is why we break each "Joined Image" to have only up to 26 images joined together  
  
(Reminder: We start from 0.png, not 1.png)  
**if %%~ni EQU 26 magick convert %%~ni.png -gravity South -chop 0x1104 +repage 26_1.png**  
**if !loop! LSS 26 set "imagesStr=!imagesStr! !loop!.png"**  
**if !loop! EQU 26 set "imagesStr=!imagesStr! 26_1.png"**   
What this code does is, at the 26th image, we take only the top part of the image and then append it to the first 26 images.  
This is done to prevent any potential loss of data from splitting the images as the end of the 25th image could be cut off like our example above.

# Joining Images - Error Margin
Note that the joined screenshot need not be perfect. The OCR reader has a certain amount of error tolerance that it can accept.  
![](https://media.discordapp.net/attachments/810921371886157855/811151243514478592/Screenshot_2021-02-16_152319.png)  
![](https://media.discordapp.net/attachments/810921371886157855/811151277677084732/out.png?width=364&height=838)  
The DEF down by 2,677 line is a bit pushed down, but that margin of error is mostly acceptable.