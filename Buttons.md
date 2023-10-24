# Button Operations

All operations can be controlled by the rotary push button on the handle, this makes the image painter usable with one hand. Read about btn0 and btn1 below. The display shows the options and settings and filenames. The dial can be rotated left or right to choose items. The button is clicked to select the current item. A long press is used to access other options and is done by holding the button down for about a ½ second or longer. This long press time is also adjustable if a longer or shorter time is preferred. The system has two modes of operation. After booting the display shows the currently selected file. Rotating the dial left and right will move through the files on the SD card, or the internal patterns if they have been selected. Clicking the button starts the LED strip display. At this point the user walks around with the wand or waves it around depending on what effect is desired. The display shows the progress of the file and how much time is remaining. Settings are available to control the display speed, repeating the file, or even automatically skipping to the next file. The image can even be played twice, first forward and then backward for a mirror like effect. There is a chain option that will play all of the files from the current selection to the final file in the current folder. The brightness of the LEDs are of course also adjustable to balance the lighting with the rest of the scene.

To adjust settings a long press is used on the dial or a simple press on btn1 which will open the last menu that was used. A long press while in the menus returns to the normal play mode. Each menu except the main menu has also at least one entry to return to the previous menu.


## Dedicated Buttons – Button0(bn0) and Button1(btn1)

There are two dedicated buttons on the top left of the TTGO device. The top one is called btn0 and the bottom one is called btn1. Both these buttons support both clicking and long presses. A long press of both buttons will reboot the system. The function of these buttons depends on the current operating mode as described next. Common to all modes is that clicking btn1 will always emulate a long press of the dial button.

### btn0/btn1 During Run Mode 

btn0 will preview the current BMP file. This is easier than navigating to the menu entry that does the image preview.

Long btn0 rotates the display through all four possible positions. If the display is upside down, the image file will also be rotated upside down. This is useful when using a single strip and holding it high in the air. A long press on the lower button turns on the lightbar feature. These actions can be modified in the system menu.

### bnt0/btn1 During Menu Mode

btn0 returns to the previous menu. It does nothing if at the top menu. Long btn0 displays some help (if available) about the current menu item.

Long btn1 acts same as clicking the dial button.

### btn0/btn1 During Integer Entry

btn0 cycles through the allowed increment values. Long btn0 resets the value to the original value. btn1 or dial click saves the new value and closes the number entry.

### btn0/btn1 During Light Bar

btn0 cycles through the available increment values. Long btn0 increments the delay value which affects the auto cycle mode of the light bar. btn1 or dial click closes the light bar.

### Btn0/btn1 During Image Preview

Btn0 or btn1 exits preview mode. A long press of btn0 or clicking the dial will show the image information screen. A long press of btn1 toggles the dial rotation mode. The first mode is that the dial scrolls the image preview left and right, this is useful for longer images. The other mode will move through the image files on the SD card. This is used as a visual way to select the current file. Rotating one way previews the next file and the other direction previews the previous file. Folders are ignored. Each long press of btn0 will cycle the starting offset of the image between the values of 0, 5, and 9. This allows the entire 144 pixels to be viewed on the 135 pixel display by changing the start offset.

## File Control Settings

There are more details below in the section on menus but here is a quick list of the things that can be changed for controlling the image display.

1. LED brightness.

1. Color Balance. Set the white balance for special effects or to correct color casts.

1. Gamma Correction. Adjust the display to match closer to our color vision at different brightness levels.

1. Column time, how long each frame is displayed. Note that even when set to 0 there is a minimum time which is determined by the amount of time used to load the LED’s. See the menu section below for more details. Frame advance can also be set to manual so the frame only changes when the button is pressed, or the dial is rotated.

1. Fixed display time. It is also possible to have the system calculate the frame hold time. You just set how long in seconds you want the image to take and it will set the correct frame time based on the image size.

1. Reverse. This allows the user to walk from right to left or left to right.

1. Upside Down. This allows the user to hold the wand high in the air without modifying the image file.

1. Rotate 180. This handles image that were stored rotated by 180 degrees. When enabled this will rotate the images so they display correctly.

1. Pixel Double. This uses two pixels for each one so a 144 pixel images can be displayed on the entire 288 pixels when two strips are installed.

1. Scaling. This will reduce a 288-pixel image to 144 pixels.

1. Mirror. Plays the file twice, first forward, and then in reverse.

1. Chain. Plays all the files from the current file to the last file in the current folder. Files are always in alphabetical order.

1. Start Delay. A wait after pressing the button until the file starts. All delays are specified in 1/10 seconds.

1. Repeat Count. How many times to repeat a file.

1. Repeat Delay. A wait in between file repeats.

1. Chain Repeat. How many times to repeat a chain.

1. Chain Delay. A pause in between chain repeats.

1. Built-In or File. Choose files from the SD or from a set of built-in patterns.

1. Change settings for various built-in patterns.

1. Select Folder. Choose a folder on the SD card to look for BMP files.

1. Display Settings. Control some menu operations and display options.

1. MIW. Manages files that change settings for folders and files. These setting files are loaded when a folder is selected or when a file is run. The settings for a file revert to the original values after running the file. These files are also text and can be edited if desired for special operations. The file version will apply the settings when the named file is displayed. The folder version is loaded when a folder is selected.

1. Saved Settings. Change the settings that can be optionally loaded at boot time. It is also possible to save the current settings and manually load them when needed.

1. Macros. There are ten macro slots (0 to 9) available. Each of these can either load all of the settings or run a recorded sequence of operations. The record command records the images as they are played and the same sequence can then be played again using the run command. The save command stores the current settings which can then be restored with the load command.

1. A dedicated button on the TTGO is used to preview the BMP file on the display.

1. The other dedicated button performs the same operation as a long press on the dial button.

1. Reboot. This will reset the system. It can of course also be done by unplugging the battery from the power supply or including a power switch for the power.

## Rotating and Clicking Button
   
The handle button is rotated and clicked to select different files, menu items, and to change settings. In the menus, boolean values toggle with each click. Multiple selections cycle through all the available options. Integer values go to another screen that shows the minimum and maximum values. Rotating the dial right increases the value while rotating to the left decreases it by the increment amount. The increment amount can be changed by clicking the button which will cycle between different values. One of the values will be a reset to the original value, activated with a long press. A long press is also used to accept the new value and return to the menu. A \* indicates the active menu line. A + in front of the menu means another menu will be activated. The “Return…” menu goes back to the previous menu when clicked. A long press will return to file select/run mode. The current menu entry is remembered so that it will return to the same place when the long press is done from the select/home screen.

In select/run mode the current file is displayed on the top line. Optionally the next three files will be displayed below. Rotating the dial right moves the next file to the top line and rotating left moves the previous file back. By default, it will stop at the first and the last file. An option allows rollover, so going left from the first file moves to the last file and moving right at the last file will display the first file again. This option also causes menus to behave similarly.

When a file is running after clicking the button the top of the display will show the progress of the file. The current filename is displayed. The line under the file will show the remaining seconds for the file. The rest of the screen will show the various delays, repeats, and chain information when those options are activated.

### Button Menu Operations

* Left/ Right

  * Select menu 

  * Select file

  * Inc/ Dec integers

* Long press

  * Open menu system, goes to the remembered menu point

  * Return to run mode, the current menu point is remembered

  * Accept integer

* Click

* Run file when in run mode

  * Select menu item, including return to previous menu

  * Toggle booleans

  * Rotate through multiple selections
