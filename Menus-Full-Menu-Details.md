# Full Menu Details

Following is a detailed list of all the menu entries and what they do. Menu items that open another menu (a submenu) start with a ‘+’. Most submenus also have a first and last menu entry that returns to the menu above. Depending on the “menu choice” setting found in the menu settings of the system menu, either an ‘\*’ is shown in front of the active menu line or the menu line is highlighted. The top menu will have a small white triangle indicating that there are menu items that are not visible due to scrolling. Just keep rotating the knob to the left and they will appear. Similarly the last entry on the screen will have a small white triangle if there are more menu items below. Scroll right to make them visible as the ‘\*’ or highlight indicator moves down.

The submenu details are also described below after each menu item. Submenus have a ‘+’ at the start.

Some menu items may change depending on other selections. For example, chain options are not displayed unless chaining is enabled.

## Menu: Full

Select this to toggle between the simple and full menu systems. The simple menu only has a few entries that are commonly used, it is much quicker to navigate.

## Images: SD Card BMP | Built-In

Clicking this selection will toggle between running files from the SD card or using the built-in patterns.

## Preview BMP

This will display the currently selected BMP file on the screen. Note that the upper dedicated button (button 0) does the same operation. This menu item appears only when CD Card is selected. Since the images are 144 pixels and the display is only 135, 9 pixels total are trimmed from top and bottom of the image. The starting offset in the preview menu sets how many pixels are ignored at the top. Long press btn0 can be used to change this value while previewing. Each long press of btn0 cycles through the values of 0, 5, and 9 pixels. The image can be scrolled left and right using the dial if the image is longer than 240 columns. The sideways scroll amount defaults to 120 pixels, but the amount can be set in the system menu display settings menu A single click toggles between the image preview and a screen showing the width and height of the image. Pressing the upper preview button, or a long press on the dial, or the lower dedicated button exits the preview display.

The image preview has two modes for using the rotating dial. The default mode is to scroll the iamge sideways when possible. The other mode will scroll through the image files. This is a visual way to select the current file. The modes are toggled by a long press of btn1.

Clicking the dial button while previewing a file will display a screen with the size of the image in pixels, the length that should be walked for the correct aspect ratio, and how long the image will be displayed at the current column hold time.

There is a dedicated button on the top left that can also be used to preview the file. Pressing it again will return to the previous menu or file selection.

If the images are designed for the second LED strip then the images can be 288 pixels high. The preview function will then ignore every other pixel so the preview will fit in the display.

The preview can also be set to automatically scroll if it is long enough. The speed and amount of pixels to jump in this auto scroll mode are adjustable from the preview settings menu found in the system menu.

## +Image Settings

This submenu has the settings that control display attributes of the image files. The frame hold time is also used by some of the built-in image functions.

### Timing Type: Column | Image

This is a Boolean that switches between using a set frame hold time for each column of the image file or a calculated time based on the desired total display time. It is sometimes more convenient to set the total time that the image file is displayed. This mode will automatically calculate the frame hold time such that the image will display for the chosen time. It is possible to request a time that is too fast for the image painter. If the calculated frame hold is less than about 4 mS the software cannot read the SD card fast enough to keep up. The image painter will do the best it can, and the actual time will be displayed on the screen as the image plays.

### Column Time: 10mS

This selection shows and allows to be changed, the time in mSecs (see note below) that each line of information from the BMP file is displayed on the LED strip. It is commonly used to adjust the walking time while the file is being displayed. It is only applicable when Frame Advance is set to auto. The valid range is 0 to 500 mS.

**Note :** This time is actually added to the minimum time that it takes to update the LED’s in the strip. Each bit of information takes 1.2 uS and each LED needs 24 bits. If there are 144 LED’s then the total time to load the data is 1.2 uS x 24 x 144 = 4.32 mS. There is also a reset time at the end that loads the data into the LED’s of >50 uS. Some brands require up to 1 mS so it is safest to assume that the column update time is about 5 mS. This time is added to the time set in the frame hold value, I.E. a hold value of 0 will still have a 5 mS frame time. There might also be additional time required for reading slower SD cards. Also be aware that displaying the file in reverse will slow down due to reading the SD file in the reverse order. A 900 column image would in theory take about 3.9 S. In testing we have found that reading the SD card actually slows this down to about 6 Seconds. Work is being done to try and improve this.

### Stutter Time: (0 mS)

When set to a value this will cause a black or white line to appear before each line of real LED data. The line stays for the specified time. The effect looks like bars have been introduced into the image.

### Stutter B/W: (Black/White)

This selects the stutter line color.

### Image Time: 5 S

When image time is selected as described above in **Column Time** this menu item allows the time to be set in seconds that the image will be displayed. The necessary column time will be calculated and used while displaying the image file. This value will not be saved in the column time so if column time is selected again it will show the original value.

### Start Delay: 0.0 S

This value delays the image display after the start button is pressed. It can be set in 1/10 second increments.
### Fade I/O Columns: 0

This value is the number of columns (aka frames) that will be used for fading in and out during the display of an image file. It does not apply to the built-in patterns. For example, setting it to 20 will mean that the first 20 frames will start at a brightness of 0 and increase to the specified LED brightness. The last 20 frames will fade down to 0 on the last frame. This gives a softness to the starting and ending sides of the image. An option to have separate values for starting and ending has been considered but has not been implemented yet.

### Upside Down: No | Yes

When set, the image pixels will be reversed. This allows the LED bar to be held upside down without making the image upside down. Note that a long press on button 0 will also toggle this.

### Rotate 180: No | Yes

When enabled the image will be rotated 180 degrees on both the preview and the LED lights. This is to handle images that might have been stored rotated as they are for the MagiLight system.

### Running Dial: None | Brightness | Speed

This menu controls what the dial does during image display. The brightness or speed (column display time) can be changed during display by rotating the dial. This can be used to create more interesting image effects by rotating the dial while walking.

### Walk: Right-Left | Left-Right

This option changes the direction that the file is read for display. This allows the image to play forward or reverse. This allows the user to walk in the other direction or to simply reverse the image from left to right. The default is right to left, looking back at the camera. Right to left is usually best when recording a sequence of images into a macro. The images will then play back in the same order. If left to right is chosen, then the images recorded will play back in the reverse order. This is particularly important when spelling words with the individual letter image files during macro recording.

### Play Mirror Image: No | Yes

This plays the image twice, once forward and then in reverse. This creates a mirror like effect.

### Mirror Delay: 0.0 S

This is the delay before starting the mirror image display after the normal display is finished. I is used to create black space between the two parts of the image.

### Scale Height to Fit: No | Yes

If the image is taller than 144/288 this option will ignore some pixels so that only 144/288 are displayed. It does not do any fancy scaling like Photoshop by looking at adjacent pixels, it simply ignores half of them so the image will fit.

### Start Column: 0

This value sets the column that the LED display starts at. It defaults to 0, the start of the image. This is useful when only part of the image should be displayed. For example, some of the MagiLight files contain several image sections within an image and only part of the image should be displayed on the LED’s. The effect of setting the start and end column can be viewed by using the image preview button, or through the preview menu option.

### End Column: 0

This value sets the last column that will be displayed from the image file. If it is 0 and the start column is non-zero, this value will be automatically set to the end of the image file.

### 144 to 288 Pixels: No | Yes (only when 288 pixels is set)

This doubles every pixel so a 144-pixel image will fill all 288 pixels. Of course, there isn’t any increase in resolution, but it does fill two strips if you don’t have a 288-pixel image.

### Frame Advance: Auto | Step

In auto mode the frame hold time is used. In step mode each line is displayed until the button is pressed, the dial is rotated, or the frame (aka wheel) pulse counter closes the contact. If the frame pulse counter is zero then the dial is used to advance frames. Rotating to the right or clicking will display the next frame from the file. Rotating to the left will display the previous frame. This enables some creative uses of image by rotating the wheel left and right. Note that the mechanical wheel pulse counter has not been designed yet.

### Frame Counter: 0

This value is the number of wheel pulses that will advance to the next frame when manual frame advance is set. Note that this option is set to a non-zero number it disables using the rotary dial to advance frames.

## +Repeat/Chain Settings

This submenu contains settings that are used to repeat and chain images. Except for the chaining option it also applies to built-in images.

### Repeat Count: 1

This is the number of times to repeat an image.

### Repeat Delay: 0.0

When repeat count is greater than one this value will cause a delay before the image starts again. It is set in 1/10’s seconds.

### Chain Images: Off | On

When this option is on all the files from the current one to the end of the last file in the current folder will be displayed. Since filenames are always sorted alphabetically this option will show a sorted list of files. If some other order is desired it is also possible to use the macro command to record the file order for display.

### Chain Repeats: 1 (only when chain images on)

The entire chain will be repeated this many times.

### Chain Delay: 0.0 (only when chain images on)

This time value is applied before starting each chain repeat after the first one.

### Chain Wait Key: No | Yes (only when chain images on)

This is a Boolean setting that when true will wait for a key click or rotation after each file is displayed. You can then decide when to start showing the next file in the chain.

## +LED Strip Settings

This submenu has settings for the LED strip.

### Max Brightness: 25/255

This is the brightness from 1 to 255. Values above about 45 should not be used with the light bar unless the power supply can supply sufficient current. 255 white will use almost 7 amps! The version of the PCB with the onboard power supply can only supply 1.5A continuous. More than that will cause overheating and eventual destruction. High brightness values can be used for shorter image displays of course if there is some cool down time. A minute is usually sufficient for this. In practice it has been found that a brightness level of 15 to 25 is more than adequate for night photography. 7A would likely only be needed in a light bar used for studio lighting.

### LED Controllers: 1 | 2

This is set to “1” or “2” depending on whether you have the second strip installed. There is not any method to detect a strip connected to the second control lines so it must be manually selected. When this value is changed a reboot is necessary because the fastled LED library does not handle runtime changes very well.

### Controllers: LED1|LED2 First

This setting controls which PCB LED controller is considered the first one. It effectively swaps LED1 and LED2. If this is on and LED Controllers is set to 1, then LED2 will be the only active LED controller.

### Total LEDs: 144 | (up to maximum value) 512

This is a number specifying how many total LED’s are available. It can be set from 1 to 512. For example, if there are two 144 LED strips, then this should be set to 288.

### LED Wiring Mode: Middle | Serial | Outside

This option allows the wiring to the LED strips to be arranged in different ways to optimize the wand. Putting both LED inputs in the middle of the wand means shorter wires that do not have to extend to each end of the wand, but there will be a larger gap in the middle between the two strips since it is difficult to get the LED strips close with the power connecters there. Putting the bottom strip input on the bottom and connecting the output of the bottom to the input of the top LED allows for only one control wire but there will still be a black stripe in the middle due to the spacing needed for the wires. This is same problem as the first wiring situation. If the top strip has the data input at the top, then the gap in the middle can be eliminated. Make sure no electrical contact happens in the middle between the two LED strips. This approach does mean that it is necessary to run wires out to both ends of the wand, but in return there is no black stripe in the middle when using the wand.

- Middle - Both strips have data input in the middle.
- Serial - Bottom strip is fed data from the bottom and the middle has a connection through to the upper strip. This uses a single contoller while the others can use one or two controllers.
- Outside - The top strip is reversed and there is no connection between the strips in the middle. Both strips require long wires to the outer data feed locations.

### Gamma Correction: On | Off

This option modifies the displayed colors at different brightness levels to more closely match our eyes color perception.

### White Balance R: 255

This manually sets the strip Red brightness Values range from 0 to 255.

### White Balance G: 255

This manually sets the strip Green brightness.

### White Balance B: 255

This manually sets the strip Blue brightness.

### Show White Balance

Selecting this displays the before and after result of setting the RGB levels. It runs for about 5 seconds.

## +Various Built-In Settings

When built-ins are selected and the selected one has adjustable options the menu will appear here. More documentation may be added here later.

## +MIW File Operations

MIW files are files that can load settings and display images. They are text and can be modified by using any text editor on them. The extension is always MIW (Magic Image Wand). There are menu items to create, run and delete them. Depending on the name some of them are automatically run under certain conditions as documented below.

MIW files only control the settings for files, none of the built-in image settings are saved in these files.

### Save start.miw

This creates a file with the current settings. It is run whenever a folder is opened.

### Load start.miw

This will manually run the file in the current folder.

### Erase start.miw
This does just what it says: removes the start.miw file from the current folder.

### +Associated Files
These are command files just like the start.miw file above, but they have the same name as a BMP file, but with the .miw extension of course. The file is run (unless the Autoload is set to No, see below) when a BMP file is started for display. This allows specific settings to always be applied to a specified BMP file. The current wand image settings are saved and restored so nothing in the associated file has a permanent effect.

#### Save <filename>.miw

This saves the current settings for the currently selected BMP file.

#### Load <filename>.miw

This loads the settings for the currently selected BMP file. It can be used to verify that the settings are in fact correct. It can also be used to load the same settings for use with another image file.

#### Erase <filename>.miw

This command deletes the file associated the currently selected BMP file.

#### Autoload on Run: Yes | No

When this is set to Yes, the associated macro file (if it exists) will be executed before displaying the bmp file on the LED’s. The current wand settings are saved before running the file and they are restored after the bmp file has been displayed. When this option is set to No the associated file is ignored.

## +Macros

Macro files are a powerful feature that can be used to record and run a set of images. There are 10 macro files allowed. They are named from 0.miw to 9.miw on the SD card in the root folder. They can also be edited on a computer by using a text editor if necessary. The easiest way to create one is to use the record menu entry as shown below.

Descriptive names can be assigned as described in the information section below.

### Select Macro: #(0-9)

This selects the current macro number. It shows a list of all the macros along with information on whether it already exists or not. The user assigned name will be shown after the number. If no name has been assigned the name will show as either “Used” or “Empty”. Clicking on a line makes that macro # the active current macro # which is used by most of the following menu entries.

### Run Macro: #(0-9)

This will run the currently selected macro number.

### Override Settings: Off | On

This is used to override the image setttings that are stored in the macro file with each BMP file. An example using it would be if it was recorded with frame hold time that needs to be changed to a different value. Setting this to on will then use the current frame time instead of the one saved in the macro file.

### Record Macro: Off | On

When set to on, the settings and displayed images will be appended to the currently selected macro number. It should be turned off when all the actions have been recorded. Use the delete command first if a sequence is to be recorded without appending.

### Repeat Count: 1

This value repeats the macro run.

### Repeat Delay: 0.0 S

This is the delay between each run of the macro when repeat is on.

### Information: #(0-9)

This will display some information about the currently selected macro. 

- The macro name, “Empty”, “Used”, or a manually entered description
- Number of BMP files
- The total time for display
- The total number of horizontal pixels
- The total distance to walk to maintain the correct aspect ration

A long press exits the display.

Rotating the dial will show the list of all the BMP files in the macro. Rotating the dial again left or right will scroll through the list if it is longer than 7 files.

Clicking button 0 (top left on the TTGO) allows entry of the descriptive text for the current macro. A long press exits and saves the text. There is help on the screen for other button operations. The screen shows a list of available letters, numbers, and other symptoms. Rotating the dial selects a character and clicking the dial appends it to the end of the text. A long press on button 1 (bottom left on the TTGO) toggles between upper and lower case letters.

### Load: #(0-9)

This loads the settings in a macro file without running any image files contained in the file. If there are multiple settings the last one will be used.

### Save: #(0-9)

This saves the current settings in a macro file without saving any image files to run.

### Delete: #(0-9)

This erases the currently selected macro file. It is useful when a new sequence is to be recorded since the record action always appends new actions to the macro file.

### Delete: Macro JSON File

This is a file on the SD card that contains information about each macro. If it gets corrupted or something seems wrong just delete this file. It will automatically be recreated when the system boots. The times, sizes, and files are obtained from the macro files. The description text is contained only in the JSON file so it will be lost and must be entered again from the information menu.

## +Saved Settings

These settings are stored in the NVRAM section of the ESP32 and it is a useful way to set the defaults during boot time. The system settings are always automatically saved and loaded on startup. This means that LED strip, menu, and dial settings are effectively permanent, they will be saved and loaded automatically. Other settings can be loaded automatically by enabling the autoload switch.

There is a version number saved that will be compared when loading. A mismatch will force all settings to their default values. No message is displayed when this occurs.

### Autoload Saved

This flag causes the EEPROM (NVRAM) values to be loaded at boot time. If off, then the factory settings will be loaded instead. If factory settings are desired the button should be pressed during booting. This will ignore the setting of this flag.

### Save Current Settings

This saves the current settings. Built-in options settings are also saved. Note that MIW files do note save any of the built-in settings.

### Load Saved Settings

This manually loads the settings from EEPROM.

### Reset All Settings

This will reset everything to the factory values and erase the stored values in NVRAM.

### Format EEPROM

This clears the NVRAM and formats it for storing the values.

## +System Settings

Various system settings can be changed from this submenu. All these settings are automatically saved and are loaded automatically at boot time.

### +Display Settings

#### Display Rotation: 0 | 90 | 180 | 270

This rotates the display through the 4 positions so that it is readable when the wand is help upside down or sideways. This is particularly useful when using one LED strip and the wand should be held higher in the air. It is used in conjunction with setting the image also upside down. Using a long press on button 0 is the easiest way to do this since it adjusts both the image and the display upside down (for 180 only) at the same time.

#### Dimming Mode: None | Timer | Sensor

This is used to set the dimming mode for the display. When set to None the display will always have the bright setting. The Timer setting will dim the display to the dim value after the specified number of seconds, any button action will restore the display brightness to the bright value. The Sensor option uses the optional light sensor (LDR) to adjust the brightness between the bright and dim values.

The MIW will detect the presence of the light sensor during system initialization. If the sensor is not found it will not be selectable as a dimming mode. Note that this detection depends on some light hitting the sensor when first initialized. This means the MIW must not be factory reset in total darkness!

Some of the menu options will only appear for the mode setting where they are applicable.

#### Bright Value: 50%

This is the TFT display brightness from 1 to 100%. It is often desirable to lower it when working in darkness.

#### Display Dim Time: 0 S

When no buttons or dial rotations happen for this amount of time the display will dim to preserve power.

#### Dim Value: 30%

This is the value the display will dim to when the dim timer expires. This menu item is hidden when the dim time value is 0.

#### +Light Sensor

The settings in this menu will control how the display is controlled by the ambient light.

##### Read Light Sensor

This will continuously display the sensor value so that appropriate numbers can be chosen for the Dim and Bright value settings. Less light gives higher values, and more light gives lower values. A normal illuminated room should show 0 or very close to it. Remember that the MIW is designed to be used in dim lighting at night. Very low light can easily give a number over 4000. The display brightness will be adjusted depending on the sensor light reading between the Dim and Bright values.

##### Dim Value: number

This number is set to the value read in the lowest ambient light that is expected.

##### Bright Value: number

This number is set to the value read for the brightest ambient light expected.

#### Sideways Scroll Settings

When lines are too long for the display, they will scroll sideways so the entire line can be seen. The speeds can be adjusted using the following menu items.

##### Sideways Scroll Speed: 25 mS

This is how fast the line scrolls to the left. Smaller numbers are faster, since it is actually the pause time per pixel.

##### Sideways Scroll Pause: 20

This is the number of scroll speed times to wait at the end of each line before switching direction and scrolling again. For example, when the scroll speed is 25 mS and the pause is 20 the scrolling will pause for 25 x 20 = 500 mS at end of the scrolling.

##### Sideways Scroll Reverse: 3x

This is a speed multiplier, well actually a divider of the time, that controls the reverse scroll speed. 3x means it will scroll three times faster in reverse than it does going forward.

#### Menu Choice: Color | \*

This controls the indicator on menus for the current selection. Color means that the background and foreground colors are reversed. The ‘\*’ choice leaves the text colors the same and adds a ‘\*’ to the beginning of the active menu line.

#### Text Color

This sets the text color to various allowed values. The default is blue.

#### Menu Wrap: No | Yes

When this is off scrolling of both files and menu items is pinned at the top and bottom of the list. If wrap is on, then rotation the dial to the right when at the last entry will go to the first entry and rotation left from the first entry to move to the last entry.

### +Home Screen Settings

#### Show LEDs on LCD: No | Yes

This option displays the bmp on the display along with the LED display. As each column is displayed on the LED strip the same column will be displayed on the TFT screen. This gives you some visual feedback as the image is processed. When off the %, progress bar and other values like repeats will be displayed.

#### Current File: Color | Normal

This controls the display of the top line in wand run mode, which displays the current image file or the current built-in pattern. There are two choices.

- Color, displays the name in black letters with color background
- Normal, displays the name in color with black background

#### Show More Files: Yes | No

In run mode the top line always shows the file to be displayed. When this flag is on the following lines on the display will show the next few files in the current folder.

#### File on Top Line: No | Yes

When “Yes” the home screen shows the current file on the top line always. When “No” the cursor will move down and up just like it does during menu display.

#### Show Folder: Yes | No

The top line in run mode shows the current file to be run. If this flag is on it will include the folder path. It should be turned off if the folder path is too long.

#### Show File Index/Total: Yes|No

This shows the current selected file index and the total number of files. This makes it easier to see where you are when there are many files in the current folder. The format is current/total.

#### Progress Bar: On | Off

When a file is running the second line of the TFT display can show a progress bar. This option is used to turn it on or off.

### +Dial & Button Settings

#### Dial: Normal | Reverse

This sets the direction of the dial that moves forward or backward through choices.

#### Pulse Count: 1-5

It is sometimes desirable to reduce the sensitivity of the dial to rotation. Wearing gloves or shivering fingers is an example. This allows a counter to be set such that more than one click detent will be required to produce a dial motion. For example, setting this to 2 means that the dial must be moved two clicks before it would change the selection. Values from 1 to 5 are valid. This value works in conjunction with the pulse timer.

#### Pulse Timer: 500 mS

This is the amount of time that rotary pulses must follow to be counted. For example, if the pulse count is set to 2 then two pulses (dial clicks) must be within this amount of time in order to be counted as a dial pulse rotation. After a click, if the next click (pulse) is later than this time it will be ignored. This is designed to reduce the sensitivity of the dial. This can be useful when it is cold, and the hands are shaking!

#### Long Press Counts: 40

This value determines how long a long press is. Bigger numbers mean the button must be held down longer to be considered a long press.

#### Btn0 Long: DisplayRotation | LightBar

This is the action for a long press on the top left button. UpsideDown rotates the display and also shows the BMP reversed. LightBar runs the light bar function to use the wand as a light source. There will probably be more choices in the future.

#### Btn1 Long: LightBar | DisplayRotation

This is the action for a long press on the bottom left button. There will probably be more choices in the future.

#### Rotate Dial Type: Toggle | Pulse

There are two types (maybe more) of rotary dial encoding methods. Some pulse the A and B lines for each click of rotation while other just change to other state. The first kind always leaves A and B open and simply pulse A and B closed for a short period of time with each rotation click. This one is called “pulse”. The other kind changes between open and closed with each click. This is called “toggle”. The time relationship between the A and B contact closures determines the direction of rotation.

After a system reset to factory or the first time a new version of the software is loaded the software will try to determine which kind of rotary switch exists. If the rotary switch is the toggle kind, it might ask for the dial to be rotated one click in either direction. This happens when the dial is in the contacts open position since this is the normal position for the pulse dial type and the software can’t determine what the switch type is. Because the automatic detection works perfectly this menu option will rarely be needed.

If this option is set incorrectly the following symptoms will be noticed:

1. Each rotation click will move by two positions.
1. It takes two rotation clicks to move one position.

If the system has either of these symptoms, then try the other option. Alternatively use the reset to factory and let the automatic switch detection fix it.

### +Preview Settings

#### Scroll Mode: Sideways

This stores the preview option for the dial scrolling sideways or browsing the files on the SD card. It can be toggled here or during preview with a long press of btn1, the lower left button.

#### Top Start Offset: 5 px

This sets the starting point for the top of the image display.  Because most images are 144 and the display is only 135 pixels it is not possible to display all of the image height. The default value of 5 will remove the top 5 pixels on the preview display. This will result in 4 more pixels missing on the bottom of the image. The value can be set from 0 to 10 as desired.

#### Dial Scroll Pixels: 120 px

This is the number of pixel columns that the preview display of an image is scrolled with each increment of the rotary dial. The default value is half the screen width.

#### Auto Scroll Time: 0 mS

This is used to cause the preview to automatically scroll. The value is in mSeconds but due to the speed of reading the SD card and the display, values below 100 are about the same. The display resets to the beginning after it reaches the end.

#### Auto Scroll Pixels: 1 px

This is the number of pixels to scroll when auto scroll is enabled.

### +Battery Settings

This menu has all the battery related settings. This setting will not be shown if the software is compiled with the battery setting disabled.

**Battery Calibration:** The PCB is built with 10% tolerance components and battery voltages will differ slightly from different vendors. Because of this the most accurate battery charge indication will only be obtained after calibrating the high (100%) and low (0%) settings. The “Show Battery” menu entry is used to read the current battery level. For two cells this number will typically be in the 1000 to 1800 range.

Note that there are two main version of the PCB. One has an on-board power supply while the other requires an external power supply. The battery sensing line is separate for the latter one.

**Quick Battery Calibration**

- Fully charge the batteries
- Use “Show Battery” menu to obtain the high value number
- Put this number in “100% Battery”
- Multiple this number by 0.71 and put in “0% Battery”

**More Accurate 0% Battery Calibration**

For the most accurate 0% battery setting it will be necessary to use an adjustable voltage supply connected to the battery sense line (or the battery supply line on the on-board PCB). Set this voltage to 5.8 before connecting the power supply. You can also try lower voltages until the power supply (voltage regulator) does not supply 5V anymore. Do not go below 5.5V for two cells because a cell should never go below 2.75V. Next use “Read Battery” to obtain the value for the 0% setting.

#### Low Battery Sleep: Yes | No

When this is set to “Yes” the MIW will go to sleep when the current battery level value is below the 0% setting. The MIW will not turn on until the batteries are replaced or recharged.

#### Show Battery: Yes | No

This setting controls the display of the battery level on the main screen. When on it will use the bottom line to right of the display. It shows both a graphic value and text of the % value.

#### Read Battery

This will display the current value of the battery sense line on the PCB. It is useful to calibrate your batteries as described in the “Battery Settings” section above.

#### 100% Battery: high number

This is the full battery value. It should be set to the value from “Read Battery” obtained with fully charged batteries.

#### 0% Battery: low number

This is the lowest acceptable battery value. It is approximately 0.71 times the full value. LiIon batteries should never be discharged below 2.75 volts (5.5 v for two batteries), but the actual value may depend on the power supply used, which is often around 5.8 volts.

#### Battery Count: 1-4

This is set to the number of cells and will load default values for 100% and 0%. If set to 1, the power supply must of course be a boost regulator. Cells from 2 to 4 assume a buck regulator which lowers the output voltage to 5V.

### Sleep Time: 0 Min

If this is set to a non-zero value, the MIW will go to sleep mode if nothing is run or selected for that many minutes.

### Startup LED Test: On/Off

This switch controls the LED test that is performed when the system is booted. When on all the LED’s will flash red, green, and blue for about a ½ second. This gives a good indication that all of the LED’s are working. Turning it off avoids the flashing lights when booting the system.

### WiFi Settings

This menu entry leads to a menu with all of the DMX and web server settings. Some menu entries are hidden depending on the On/Off settings.

#### MIW Web Server: On/Off

Shows and controls if the web server is enabled. Changing the setting will cause a reboot.

#### MIW Net: MIW-…

This is local network name for the network server built into the MIW. Connect your phone or computer to this network in order to use the web interface. See Homepage below.

#### Home Page: 192.168.4.1

This is the address of the web page server built into the wand. It allows the MIW to be controlled from a web browser. It also has ability to change many settings as well as uploading and downloading image files. To use it first connect to the network with the name starting with MIW. The full name can be seen in the previous menu entry. Once connected start a browser and point it to this IP address. The network password is 12345678. There is a YouTube video on how to do this at: [(1) Magic Image Wand WiFi web browser control - YouTube](https://www.youtube.com/watch?v=zHQ8wTiX6ks&t=38s)

It is also possible to use an existing WiFi network. To do this start the DMX server using the network credentials entered in that menu section. Once connected the IP address to use will be displayed in the DMX menu. Just start a browser and enter this IP value in the address bar. See the Art-Net DMX menus above.

The advantage of using an existing network is that you don’t have to connect your phone/PC, you simply use the IP address in the DMX menu.

Of course, if there is no available local WiFi then the built-in WiFi server of the MIW is the only choice, and that is why it was designed that way.

The homepage allows for selecting and running image files and macros. Built-in patterns will be added in a future version.

##### Download Page

This page allows downloading to the PC/Phone of a selected image file from the MIW SD card.

##### Upload Page

This page is used to select image files from the local PC/Phone and upload the file to the MIW. Remember that it must be a BMP format file with the BMP file name extension.

##### Settings Page

Many of the MIW settings can be set from this page. The “Update MIW” button is pressed to send the settings to the MIW.

##### Utilities Page

This page has two buttons. Both of these buttons will ask for confirmation before performing the requested action.

- Delete the currently selected file. Go to the home page to change the selection.
- Reboot the MIW.

#### +Art-Net DMX: On/Off

This enables the Art-Net DMX receiver. Remember to set the network name and password also before enabling this. A restart is required after changing this.

The lamps within the universe are grouped as three lamps (channels) for each pixel. The color order is red, green, and blue. For example, data 255, 0, 0 will be red on the first pixel.

#### DMX Status: Stopped | Running

If the status is “Stopped” but enabled is “yes” then it is likely that the network credentials are incorrect. Check the network name and password. This field is set automatically on system start; it cannot be manually changed.

#### IP: 192.168.0.5 (example only)

This is the IP address to set in the DMX WiFi controller. It is set automatically and cannot be changed from the menu. Technically it is assigned by the router.

#### Name: MIW\_ARTNET\_DMX

This is the name of the device; it can be changed. It should be visible in DMX controllers.

#### Network: MyNetwork (example only)

This is the network that the DMX system connects to. It can be manually edited, but the next menu entry is easier since it shows the first 5 networks by signal strength and can be selected rather than by entering characters to form the name.

#### Choose Network

This displays the top 5 networks by signal strength. Rotate the dial to select one, this will usually be the first one in the list. Use a long press to select the network. A long press of B0 leaves the current selection. Note that the system must be restarted after changing the network, the password, or the Enable setting.

#### Password: abcdefgh (example only)

This selection allows the network password to be entered.

#### Universe Start: 0 | 1

Some DMX controllers use 0 as the first universe, while others use 1. Set as necessary for your controller. Please set the correct universe in the menu entry. With two LED strips there will be two universes, 0 and 1 or 1 and 2 depending on the starting universe setting. Universe 15 in DMX is special and is used to set the brightness of all the LED’s.

### New Version BIN File

This menu item will check the SD card for a file called MagicImageWand.bin. If found then the user is prompted to load it. After loading the user can delete the file or leave it. This is a convenient way to load new firmware versions which can be found on the GitHub site. The code does not need to be compiled again so this is especially good for users that don’t want to or can’t compile the source code.

### Reset All Settings

This resets all the values to factory settings. The same operation can be done by pressing the reset button on the TTGO while pressing the rotary dial.

## Light Bar

This selection turns the Image Wand into an adjustable LED light source. All the LEDs are turned on. The menu can then be used to change the Hue, saturation, and brightness levels. The number of LEDs that are lit can also be changed, along with starting at the end or the middle. The maximum brightness is limited by the strip brightness that is set in the strip menu.

The default allows setting the brightness, hue and saturation, but it can also be changed to use RGB values or Kelvin. The default increment unit is 10 for each click of the dial but that can be adjusted for finer resolution.

Btn0 is used to cycle the increment that the dial uses. The values are 1, 10, 100, 256. Pressing Btn0 selects the next choice.

A long press of Btn0 and Btn1 will increment or decrement the current delay value by the increment value. The delay value is in mSec and is used to slow down the stepping when the dial is rotated. For example: if the increment is set to 10 and the dial is rotated right one click with the current Hue of 5, the hue will step from 5 to 15 with the delay after each step. This can provide a smooth change of the Hue value over a time value determined by the increment times the delay. All of the other settings behave the same as Hue. Experiment to see how they work!

A long press is used to turn the light bar off again.

## +Light Bar Settings

This is a menu that sets the default values for the light bar option.

### Allow Rollover

Allows values to rollover as the dial is rotated instead of stopping at the min and max.

### Color Mode: HSV | RGB | Kelvin

HSL or RBG or Kelvin can be chosen. The choice will affect some of the following menu lines.

### Hue: 0

Adjusts this value.

### Saturation: 255

Adjusts this value. 0 is no color.

### Brightness: 255

Adjusts this value. It is relative to the maximum set in the system LED menu.

### Red: 255

Allows the red value to be adjusted.

### Green: 255

Allows the green value to be adjusted.

### Blue: 255

Allows the blue value to be adjusted.

### Pixels: 288

How many pixels to be displayed. It is from 1 to the total number of LED pixels.

### Temp: Candle 1900K

Various Kelvin equivalent choices are available.

### From: Middle | End

There are two choices, **Middle**, and **End**. This selects where lit LED pixels start when the above pixel value is less than the full strip length. The end can be changed using the LED strip reverse setting described earlier.

## Reboot

This resets the system. Pressing btn0 and btn1 for a long press time will do the same.

## Sleep

This puts the TTGO into a low power mode. Pressing the button will wake it up again. It is useful to save the battery while not losing any of the current settings. Alternatively the settings can be saved and then restored after rebooting the wand.
