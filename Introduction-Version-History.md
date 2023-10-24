## Version history

This is the software version of the MIW code. Changes are described below.

**Version 2.90**

- Fixed the file count display on the bottom, it was messing up the last menu line. It should only be displayed when the files were displayed.

**Version 2.89**

- Added an optional display on the bottom of the screen showing the current file index and the total number of files/folders that are in the current folder. This makes it easier to see where the current selection is when the list is long. Changed “Run Screen” to “Home Screen”.

**Version 2.88**

- Added a stutter effect. This adds a black or white column between each real line on the LEDs during display. It is not shown in the preview though, I haven’t figured out how to do that yet, it may be added later.

**Version 2.87**

- Added start and end column display options to restrict the display to only part of the image file. Another option was added to disable the automatic running of associated macro files. The rotary dial debouncing has been improved, some switch acted erratically and would often appear to do multiple pulses even when just rotating one click.

**Version 2.86**

- Fixed the left to right walk setting so it works correctly for 180 rotated images.

**Version 2.85**

- Added image option to handle images that were rotated 180. This can happen if you use images that were created for the MagiLight for example.

**Version 2.84**

- Added the upside-down option to the simple menu. Modified the bmp preview function so it honors the upside-down flag and shows the image in the correct orientation.

**Version 2.83**

- Just added a type cast to 64 bits due to a compiler warning. It wasn’t likely a problem, but it is always good to get rid of compiler warnings.

**Version 2.82**

- Added HTML slider command, but it isn’t complete and isn’t used on the web page. This will probably be used in the future.

**Version 2.81**

- Improved the HTML web page code.

**Version 2.80**

- Improved the web built-in settings to show the text for toggles to make it easier to see what checkboxes control. Also fixed the menu to html code so it can handle nested if/else/endif blocks.

**Version 2.79**

- Added built-in menus to the web server pages. They are called by a button on the homepage when the selected built-in has any settings.

**Version 2.78**

- Fixed a preview problem when the LED pixel count was not 144/288.

**Version 2.77**

- Fixed bug in ToggleBool() that was calling with -1 flag that should have been 0. This resulted in some code being called twice with -1 instead of 0, -1. Added a new menu that allows the LED1 and LED2 ports to be swapped.

**Version 2.76**

- Moved the settings page variables for image chaining away from the repeat section and into the image section. Makes more sense to be there.

**Version 2.75**

- Fixed a problem on the settings web page that didn’t refresh checkboxes and associated data correctly.

**Version 2.74**

- Removed the update button from the web server settings page. Changes are now sent immediately to the MIW and the screen is refreshed. Some changes to check boxes will hide or reveal other settings on the page.

**Version 2.73**

- Show the current file on the web page while running a macro.

**Version 2.72**

- Improved the code logic for running images from the home page.

**Version 2.71**

- Fixed some problems with running macros from the server web home page.

**Version 2.70**

- Added a cancel button during web running. Added a button on the homepage to toggle between files and built-in patterns.

**Version 2.69**

- Put the “update” buttons back on the web server home page. It is needed to select parent and folder names for navigating folders. The button text is now “Select Folder”. This is needed because the onchange html event doesn’t cover all the cases, for example, when you click on the already selected folder in the dropdown list.

**Version 2.68**

- Added macro repeat settings to the web server pages.

**Version 2.67**

- Removed the “Update MIW” buttons from the homepage. Changes to the file or macro in the dropdown list are automatically sent to the MIW.

**Version 2.66**

- Changed server homepage macros to show the macro # as well as the description.

**Version 2.65**

- Added ability to select and run macros from the server homepage.

**Version 2.64**

- Added a flag to enable or disable the web server. The default is off. It might save a little power to not always have the web server running. Moved the Art-Net and web server settings to a new WiFi menu under the system menu.

**Version 2.63**

- Just renamed ArtNet to Art-Net. This seems to be the more common spelling.

**Version 2.62**

- Removed the DMX settings from the web server settings page. These settings aren’t changed very often and it requires a save and reboot which aren’t done from the server pages yet anyway.

**Version 2.61**

- Works with latest FastLED, version 3.5. For some unknown reason it didn’t like the LED startup code running on a task that was pinned to the other esp32 core.

**Version 2.60**

- Added a reboot button to the utilities web page. Note that this and earlier versions only worked with FastLED 3.3.3, later versions would only display the first 5 pixels.

**Version 2.59**

- Changed “Run” homepage button to show the current file. This will make it more clear which file is running after using the dropdown to change the file. The update MIW button must be pressed. I will change this to be automatic after I figure out how to do that with javascript or some other method, for now, press the update button after a change. The run button will show which file is going to be shown.

**Version 2.58**

- Added a utilities page to the web server. So far, only one button that allows a file to be deleted. Other tools will be added in the future.

**Version 2.57**

- Added the ability to change the settings display lines depending on a boolean settings. This means that some lines are not shown unless a boolean has a certain value, for example, the various DMX lines are hidden unless DMX is enabled. Likewise, the chain delay and repeat lines are not shown unless chaining is enabled. Note that the display is not updated until the “Update MIW” button is pressed. It would be nice if the display updated as the checkbox values are changed. This will be changed when I learn how to detect the change in HTML. Perhaps it requires some javascript, at this time I don’t know how to do it, I just know that it is possible.

**Version 2.56**

- Added a few more settings page controls,

**Version 2.55**

- Improved the web page for downloading image files. Folders can now be selected as well as files. Folder start with < or > for parent and child respectively.

**Version 2.54**

- Improved web page for downloading with a drop down list for selecting the file.

**Version 2.53**

- Added more settings to the web settings page. Changed the code internally to make it easy to add more settings, it is list driven now.

**Version 2.52**

- Started adding settings to the web page. There is much work to do here as only three settings are included so far; frame hold time, repeat count, and LED brightness.

**Version 2.51**

- Folders can now be chosen from the drop down list.

**Version 2.50**

- Added ‘update’ button to home web page. You can now select the image file, hit update, and it is now selected on the MIW! You can select folders yet, that will soon be added.

**Version 2.49**

- Fixed the web page file upload, it was accidentally broken during editing. Some code one the home page was also added to show the current selected file. The next version should allow the current file to be selected from this display, but this version only shows the files.

**Version 2.48**

- Added a button on the web page to start running the wand, it does the same action as pressing the dial. You can’t select the file from the web page yet, that still needs the dial.

**Version 2.47**

- Switched back to exfat as the default, it is much faster.

**Version 2.46**

- Force a reboot if any important changes are made to the Art-Net settings. This is easier than trying to stop and start the Art-Net task, at least I think so. I may change this in the future.

**Version 2.45**

- Switched from artnetwifi library to artnetnodewifi in order to enable Art-Net device discovery by Art-Net controllers. This will also allow for the future use of a DMX output if that becomes a requested feature.

**Version 2.44**

- Changed the network name max length to 32 and the password to 64. These are the limits in the WiFi library.

**Version 2.43**

- Fixed a bug in setting the text color, the code was getting stuck when the color was changed.

**Version 2.42**

- Improved startup code. The splash screen now displays for about 5 seconds or until a button is pressed or the dial is rotated.
- LED test on start can now be disabled for a faster boot time.
- Added the Art-Net DMX 512 protocol. If you don’t know what this is, you don’t need it! If you know what it is, then the MIW can now be controlled using WiFi and a compatible Art-Net controller. It has 1 or 2 universes depending on how many LED strips are installed. It looks like a long collection of RGB lamps, 144 x 3 on each strip. I.E. channels 0, 1, and 2 are the first LED, 3, 4, and 5 are the 2<sup>nd</sup> LED, etc. The first LED strip has 144 x 3 (432) lamps. There is a whole new submenu to handle the Art-Net settings.

**Version 2.41**

- Added option to disable LED test on startup. Changed LED test to fill all LEDs with R, G, and B to check for dead pixels. Put the startup screen back to rainbow, it is prettier. Added the artnetwifi library in anticipation for adding Art-Net WiFi support.

**Version 2.40**

- Added system settings menu to check for and load new firmware from BIN file.

**Version 2.39**

- Mostly code improvements and a few minor menu changes.
- The dial code has been improved to be more reliable.
- Compile switches added for the TTGO T4 with the large display.
- Fixed a memory corruption problem in the bmp preview code.
- Improved the left and right scrolling during preview.

**Version 2.37**

- Fixed the code to use the standard SD or SDFat latest version library.

**Version 2.28 to 2.36**

- Don’t remember, if anybody is curious just look at the GitHub logs.

**Version 2.27**

- Added automatic line wrapping to the help text display. Newlines are no longer required in the text.

**Version 2.26**

- Added new scroll mode to the run screen. It now scrolls like the menus. There is a setting in the “Run Screen Settings” to enable the previous method of keeping the top line as the current file.
- Added help explanations for menu items using a long press on btn0. Only a few help texts have been added, more will be added in the future.
