The first toolbar category is 'File', which houses all the functions that involve dealing with files.

Pressing the 'New' button will bring up a dialog box asking if you want to reset. Selecting 'Yes' will revert all codes back to 00000000 and unpunch all the holes.

![Reset Codes](https://github.com/SafetyFlux/SafetyFlux/blob/main/wikimg/captchalogue/ResetCodes.png)

The 'Save' dropdown gives three options: Main Code, Alchemy Code (Top), and Alchemy Code (Bottom). Each of these correspond to one of the codes. Once you select one of these, a dialog box first asks you for a filename. Once it has been set, whichever code you selected will be saved to a text file with the given name, under the 'saves' directory. If such a directory doesn't exist, it will be created automatically upon first saving a code.

![Save Code](https://github.com/SafetyFlux/SafetyFlux/blob/main/wikimg/captchalogue/SaveCode.png)

The 'Load' button brings up a file prompt in the 'saves' folder. However, it loads differently depending on whether alchemy is enabled or not. If it isn't, you're allowed to select one text file, which is loaded as the main code.

![Load One Code](https://github.com/SafetyFlux/SafetyFlux/blob/main/wikimg/captchalogue/LoadOneCode.png)

If alchemy is enabled, you can select multiple files.

![Load Two Codes](https://github.com/SafetyFlux/SafetyFlux/blob/main/wikimg/captchalogue/LoadTwoCodes.png)

Although the intent is for you to select two files, there's no limit to how many you can select in the prompt. If you select a number of files other than two, an error message will pop up and you'll be allowed to reselect your files. This essentially keeps the program from crashing if you don't know what you're doing. The file prompt filters only .txt files, so an incorrect filetype can't be loaded, either.