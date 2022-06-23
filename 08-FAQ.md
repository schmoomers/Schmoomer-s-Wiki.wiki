# **8. FAQ**

## **Q: Should I update via HAL 9000?**

If you are using Schmoomer's image, do NOT update via HAL 9000. This will break customizations made by Schmoomer and you will have to re-image. 

## **Q: My Pi is stuck at this screen. What do I do?**

Use the other HDMI Port. That is the Marquee port.

On the Argone One Cases the port you should use is the port closest to the outside of the case.

![](https://github.com/schmoomers/Schmoomer-s-Wiki/blob/main/wiki-img/faq/faq-01.png)

## **Q: What is the default username and password for SSH/SFTP access on PlayBox based images?**

Username: `pi`

Password: `PlayBox`

## **Q: How do I change the default username and password?**

1. After logging in via SSH you can change the password by running the following command:

`passwd`

2. It is also recommended to change the root password by running the following command:

`sudo passwd root`

After you type in those commands you will be prompted to enter in a new password for each command you entered.

It is highly recommended that you change the default passwords for your own security.

Here is a YouTube video by howtwos101 on how to change your password on a Raspberry Pi:

[How to Change Password on Raspberry Pi of any User (Raspbian)](https://youtu.be/XigOKUBzKoc?t=73)

## **Q: Why isn't my audio working on HDMI?**

1. Open HAL

2. Open Raspi-Config

3. Select System Settings

4. Select Audio and set HDMI as default. Even if it is already defaulted to HDMI, choosing the setting and saving it should push the flag to the config properly to make the sound work.

5. Reboot.

If it is still not working

At the main menu, press start and go to Sound Settings. Increase System Volume above 0, change Audio Card to "Default", and change Audio Device to "HDMI".

Further Audio troubleshooting documentation can be found here:

[RetroPie Docs - Sound Issues](https://retropie.org.uk/docs/Sound-Issues/)

## **Q: How can I get audio working on my 3.5mm audio jack?**

This should work out of the box. First, ensure your audio cable is securely plugged in.

In some cases, some modifications may be required in the /boot/config.txt

1. Edit the /boot/config.txt file mentioned above and add the following lines:

`# This line should already be in the file, but if it's not then make sure to add it.`

`dtparam=audio=on`

`# Pretends no audio formats are supported by HDMI display, forcing all sound out the 3.5mm headphone jack.`

`# May not be needed for all HDMI devices`

`hdmi_ignore_edid_audio=1  `  

2. Reboot the system.

3. If sound is not working, at the main menu press start and select 'Sound Settings'

4. Set Audio Card to 'Default'

5. Set Audio Device to 'PCM'

6. If sound is still not working Open HAL

7. Open Raspi-Config

8. Select System Settings

9. Set Audio and set ASLA as default.

Further Audio troubleshooting documentation can be found here:

[RetroPie Docs - Sound Issues](https://retropie.org.uk/docs/Sound-Issues/)

## **Q: What are the hotkey combinations?**

The hotkey combinations can be found at the bottom of this article:

https://retropie.org.uk/docs/Controller-Configuration/

NOTE: These hotkey combinations are only for retroarch/libretro based emulators.

## **Q: How do I add my own games to the image?**

There are two primary options for adding games to your retropie:

SFTP

Samba File Shares

**SFTP**

1. For SFTP use your preferred SFTP client. See the [Tools](https://github.com/schmoomers/Schmoomer-s-Wiki/wiki/05-Tools) section for recommended SFTP clients available for Windows.

2. In your SFTP client, navigate to the following directory:

cd /home/pi/RetroPie/roms/

3. Find the system folder for your game that you wish to add.

4. For example SNES games would be placed in /home/pi/RetroPie/roms/snes/

5. Transfer your game file to the respective system folder.

6. Reboot emulationstation.

7. You should now be able to find your game under the system list.

**Samba File Share**

1. From Windows, a windows explorer browser.

2. Navigate to your Raspberry Pi Samba network shares by typing the following in the Explorer window address bar:

`\\playbox\`

NOTE 1: Your Raspberry Pi must be on and connected to your home network.

NOTE 2: If you are prompted for a username and password at this step, or the next, refer to the above Q&A on the default username and password or use the credentials you changed them to.

3. Double-click on `roms`

4. Find the system folder for your game that you wish to add.

5. For example SNES games would be placed in `snes`

6. Transfer your game file to the respective system folder.

7. Reboot emulationstation.

8. You should now be able to find your game under the system list.

NOTE: The game will not have associated mixart, Screen capture video, or related meta data at this point. See the below question/answer on how to add this separately.

## **Q: How do I add my own games with added mixart and video captures?**

This assumes you are set up to use Skraper as mentioned in the [Scraping](https://github.com/schmoomers/Schmoomer-s-Wiki/wiki/03-Scraping) section of this wiki.

1. On your PC, create a folder and name it the appropriate system name (example: snes).

2. Add your games that you wish to add to the build in that folder.

3. Use Skraper as demonstrated in the video in the Scraping section.

4. Make sure to change the location of the media folers to ./mixart/ for images and ./snap/ for videos (ask for help if you need).

5. After you've scraped, open the gamelist.xml file using notepad++(not notepad)and copy all the content from &lt;game&gt; to &lt;/game&gt; tags see example below:

    	<game id="39869" source="ScreenScraper.fr">
    		<path>./005.zip</path>
    		<name>005</name>
    		<desc>Agent 005 brings new cash collections to you. His mission is to deliver secret attache cases to an awaiting helicopter. Through wily street chases and the shadows of warehouse darkness to slippery skating rink maneuvers and the blazing aerial getaway fight. Agent 005 steels the scene and delivers customers to you. Fun-filled music attracts them. Four thrilling escape scenes challenge them and the continuous fun keeps them playing and playing. The unique audio and video excitement matches every players skill level.</desc>
    		<rating>0.6</rating>
    		<releasedate>19810101T000000</releasedate>
    		<developer>Sega</developer>
    		<publisher>Sega</publisher>
    		<genre>Action-Shooter Small-Action / Labyrinth</genre>
    		<players>1-2</players>
    		<image>./mixart/005.png</image>
    		<video>./snap/005.mp4</video>
    		<genreid>258</genreid>
    	</game>

6. Open the gamelist.xml file in the corresponding folder on the pi and paste it there. **Make sure you're being consistent with the format of the file!**

7. Save and close the file when done.

8. Copy your games, mixart and snaps over to the corresponding pi roms folder (**NOT THE GAMELIST!!** you have already appended this file manually).

9. Restart emulationstation

## **Q: I can't use all of my disk space. How do I expand my file system?**

In some instances, due to how a Raspberry Pi image shrunk before being imaged to storage media, The full disk space is not available. If you find this is the case, this is resolved via the Hal-9000 menu.

1. Hal-9000

2. RASPI-CONFIG

3. Advanced Options (option 6)

4. Expand File System (a1)

5. REBOOT

## **Q: NAOMI Games video output is rotated, how do I correct this?**

Use the below download link that contains example configurations for the Flycast emulator. You can also apply the configurations directly to the games you have. Download and apply the below fix:

[Naomi Configuration Examples/fixes](https://mega.nz/folder/x2pAiAKb#uO6ssRBK3YQwZAEJhWr2xw)

## **Q: How do I load disc 2, 3 etc.. for my PlayStation titles?**

1. To change the disc through RetroArch, access the "Quick Menu" (hotkey + X, by X this means the emulationstation X button this would be the button in the triangle position on a PS controller)

2. Enter "Disk Control"

3. Use the "Disk Cycle Tray Status" to open the virtual disk tray

4. Change the disk number to the correct one.

5. Use the "Disk Cycle Tray Status" to close the virtual disk tray.

Source: https://retropie.org.uk/docs/Playstation-1/#disc-swapping-for-multi-disc-games-in-retroarch

## **Q: How do I change the default emulator and other settings for games/systems?**

Some images or base systems have the option to change the default emulator for a game or system turned off. This is helpful to prevent someone who does not know what they are doing from accidentally breaking preferred or saved configurations for games or systems.

his can cause problems, image or base system creators tend to set up the proper emulator and settings for games. These tend to be disabled launch settings to prevent accidental reassignment of emulation from anxious button mashing and fidgeting (we all do it).  If a mistake is made, this can cause widespread problems unknowingly.

If you want to continue do so at your own risk, use caution, and note your changes as you make them.

Enable changing of emulator core used and other settings per game or emulator:

1. Navigate to HAL-9000

2. System Tools

3. Run command

4. Enable the top 3 options.

5. Back out to emulationstation.

6. When starting a game, hit the 'A' button you have mapped in emulation station when starting a game. You may have to press it repeatedly. Be careful not to accidentally change a setting while tapping the 'A' button.

## **Q: Why is my Raspberry Pi crashing when I try to pair my Bluetooth device?**

NOTE: The current version of pi-bluetooth is version 0.1.18. So this issue may already be resolved if you run apt to update pi-bluetooth.

There is an issue with the current version of pi-bluetooth (0.1.15). Using retropie script it will generally crash on choosing the security mode to pair with (can still input text but will need to reboot)

Need to downgrade pi-bluetooth to 0.1.13 for it to work.

The workaround would be to downgrade pi-bluetooth from current 0.1.15 to 0.1.13. To do this, perform the following:

1. Connect to your Raspberry Pi using SSH.

2. Run the following command to download pi-bluetooth 0.1.13:

`wget https://archive.raspberrypi.org/debian/pool/main/p/pi-bluetooth/pi-bluetooth_0.1.13_all.deb`

3. Run the following command to install the package:

`sudo dpkg -i pi-bluetooth_0.1.13_all.deb`

4. OPTIONAL: Run the following command to lock pi-blutooth from updating when you update your pi through "apt-get upgrade":

`echo "pi-bluetooth hold" | sudo dpkg --set-selections`

5. Run the following command to restart your Raspberry Pi:

`sudo reboot`

NOTE: If it gets fixed in 0.1.16 or later than to unlock upgrades you would need to run the following command:

`echo "pi-bluetooth install" | sudo dpkg --set-selections`

This has been tested using 8bitDo controllers and Xbox One controllers successfully. Previously they would crash trying to pair on the security mode select.

Source: https://www.raspberrypi.org/forums/viewtopic.php?f=28&t=282948

## **Q: Why is my pi running slow when connected to a 4K TV?**

This is because the resolution is higher than the hardware can support when playing games.

You will need to access the pi via SSH and modify the the `/boot/config.txt` file.

Use the following to edit the file:

`sudo nano /boot/config.txt`

or

`sudo vi /boot/config.txt`

find the following line and make sure it is uncommented (no '#' symbol at the beginning of the line)

`hdmi_mode=<number>`

change to:

`hdmi_mode=16` for 1920x1080 resolution - CEA Mode 16 1920x1080 60Hz 16:9

Or to:

`hdmi_mode=3` CEA Mode 3 720x480 60Hz 16:9

You can also download and replace the the file by right-clicking on the following [link](https://raw.githubusercontent.com/schmoomers/Schmoomer-s-Wiki/main/wiki-files/sp-fixes/config.txt) and saving it. However, the below steps will walk you through downloading it to the pi directly.

**NOTE**: This file is configured for the 1920x1080 resolution

Make a backup of your config.txt file:

`cd /boot/`

`sudo mv /boot/config.txt /boot/config.txt.old`

`sudo wget https://raw.githubusercontent.com/schmoomers/Schmoomer-s-Wiki/main/wiki-files/sp-fixes/config.txt`

You can use vi or nano like the steps mentioned above to change the `hdmi_mode` value to `3` for 720x480 resolution.

Reboot your pi after making any of the above changes.

This will resolve the issue in most emulators. The only one that may not follow this change is Redream. This can be changed by accessing the emulator's settings and changing the resolution after launching a game.

## **Q: Why won't my 4K TV will display video output?**

This is common for certain types of 4K TVs and has been reported on the PI400. Perform the below steps to resolve the issue:

1. Use another display that is not 4K, access your SD Card or SSD card from a Linux or Mac system, or use the some of the utilities in the [Tools](https://github.com/schmoomers/Schmoomer-s-Wiki/wiki/05-Tools) section for mounting Linux file systems in Windows.

2. Open the `/boot/config.txt` file and disable line 46 that should say:

`hdmi_ignore_edid=0xa5000080`

NOTE: To disable a line, Just add "#" in front of the line to be disabled. It should look like this the below line.

`#hdmi_ignore_edid=0xa5000080`

This forces the pi to not autodetect and change resolution but use 1080p on the HDMI as per config.

If this does not resolve your issue, follow the below Q&A.

## **Q: Why is my TV not detecting a signal on the HDMI port?**

This may be due to certain 4K TVs being unable to detect or negotiate the signal being sent from the Raspberry Pi.

1. Replace `snd-bcm2835.enable_compat_alsa=1` in `/boot/cmdline.txt` and `/boot/cmdlineALSA.txt` with `snd-bcm2835.enable_hdmi=1`

This enables HDMI audio specifically over HDMI for the ALSA driver which runs in EmulationStation. It has not been tested if this disables the ability to use the 3.5mm audio jack.

2. Comment OUT the following lines in `/boot/config.txt` so they are disabled:

`hdmi_group=1`

`hdmi_mode=16`

`hdmi_ignore_edid=0xa5000080`

The lines should look like this after:

`#hdmi_group=1`

`#hdmi_mode=16`

`#hdmi_ignore_edid=0xa5000080`

By default this ignores the TV/Monitors EDID data and forces a resolution of 1920x1080. Most TVs are OK with this and will display 1080p since it is a standard resolution.

With the TV this was tested on (an LG TV), it prefers no mode and goes with the built in EDID and however the RPi's firmware is hardcoded to negotiate the best resolution.

In the case of the sample LG TV, it will run SP 1.5 at 3840x2160 @ 30Hz.

3. Change `max_framebuffers=2` in /boot/config.txt to `max_framebuffers=1`. This changes the number of framebuffers to 1 max, meaning 1 screen max.

This will disable the Marquee screen. By changing this to a max of 1, the Marquee screen is no longer on HDMI 1, it no longer loads, and the image loads on HDMI 0.

4. Once you are up and running, press start and go to Sound Settings. Increase System Volume above 0, change Audio Card to "Default", and change Audio Device to "HDMI".

5. In HAL, Open Raspi-Config, select System Settings, select Audio and set HDMI as default. Even if it is already defaulted to HDMI, choosing the setting and saving it will push the flag to the config properly to make the sound work.

## **Q: How can I import a save file into the Dreamcast Redream emulator?**

If you started using Redream, you will notice the lack of easy to use save states. It's frustrating to deal with and sometimes you just want to jump right into your favorite game with everything unlocked. Part of the problem is that you can't just input gamefaqs saves to your Redream folder and suddenly it works.

There is a PC program called vmuexplorer that accomplishes this.

You simply need a PC, a gamefaqs save in dci format (also the same region as game you downloaded) and the vmu0.bin file.

Follow the below steps to import the save file.

1. Extract the vmuexplorer zip (and all contents) to a folder

2. open it and start the program.

3. When it opens it will ask you to select your vmu file (vmu0.bin).

4. Once you have selected your vmu0.bin file, import the dci save game file (you will need to adjust your search to look for dci specifically, but default it looks for vmu) and once you see it in the program check to see if it's there.

5. Save the vmu.

6. Put the file back into your Redream folder and you should now be able to load the save file.

Link: https://segaretro.org/VMU_Explorer

## **Q: How do I find what game is being played in the screensaver?**

EmulationStation plays a screensaver after a certain period of time, or by pressing the "Select" button. If you want to know which game it is and from which system you can turn on the title display. 

This is how:

- Open the main menu of Emulationstation
- Select UI SETTINGS
- Select SCREENSAVER SETTINGS
- Select VIDEO SCREENSAVER SETTINGS
- Select SHOW GAME INFO ON SCREENSAVER
- Make your choice ALWAYS/START&END
- Exit menu of Emulationstation

When you enable the screensaver it will display title and system.

P.S. When you see a game you like press START during the video and it will run the game.

## **Q: What is a Hard link vs. a Symbolic link?**

1. [What is the difference between a hard link and a symbolic link?](https://blog.usejournal.com/what-is-the-difference-between-a-hard-link-and-a-symbolic-link-8c0493041b62)

2. Directory Junction vs Symbolic Link

Not the same thing as a directory symbolic link, although they behave similarly. The main difference is that, if you are looking at a remote server, junctions are processed at the server and directory symbolic links are processed at the client.

Suppose thet on a machine named `Alice` you were to put a junction point `c:\myjp` and a directory symbolic link `c:\mysymlink`, both pointing to `c:\targetfolder`.

On `Alice` you won't notice much difference between them.

But if you're on another machine named `Bob`:

Junction point `\Alice\c$\myjp` will point to `\Alice\c$\targetfolder`

The symbolic link `\Alice\c$\mysymlink` will point to `\Bob\c$\targetfolder`

(Caveat: by default, the system doesn't follow symlinks on remote volumes, so in most cases the second example you ll get "File Not Found" or "The symbolic link cannot be followed because its type is disabled.")

The difference between a directory symbolic link and a file symbolic link is simply that one represents a directory and one represents a file. Since the target of the link doesn't need to exist when the link is created, the file system needs to know whether to tell applications that it is a directory or not.

It should also be noted that creating a symbolic link requires special privilege (by default, only available to elevated processes) whereas creating a junction only requires access to the file system.

3. [The Complete Guide to Creating Symbolic Links (aka Symlinks) on Windows](https://www.howtogeek.com/howto/16226/complete-guide-to-symbolic-links-symlinks-on-windows-or-linux/)

## **Daphne controls are inverted when using controllers recognized as Dragonrise PCBs**

Steps to fix:

Connect via SSH to your system and run the following commands to re-build and install daphne-emu from the source:

`cd /home/pi/RetroPie-Setup/`

`sudo ./retropie_packages.sh daphne clean`

`git clone https://github.com/grant2258/daphne-emu.git tmp/build/daphne`

`sudo ./retropie_packages.sh daphne depends`

`sudo ./retropie_packages.sh daphne build`

`sudo ./retropie_packages.sh daphne install`

`sudo ./retropie_packages.sh daphne configure`

`sudo ./retropie_packages.sh daphne clean`

This should correct controls in Daphne for Dragonrise PCBs. It is not known if this will cause control issues for other devices besides Dragonrise PCBs, Or cause other issues outside of the Daphne system. But has been confirmed to resolve the issue for Dragonrise PCBs.

Source:
https://retropie.org.uk/forum/topic/21063/is-there-a-simple-way-to-make-dragonrise-controllers-work-with-daphne

## **Q: What core should I use to play PCFX games?**

While not intended for Schoomer's images, you can change the emulator core for PCFX systems to lr-beetle-pcfx in order to run your PCFX games.

Follow the guide on [how to change default cores for systems](https://github.com/schmoomers/Schmoomer-s-Wiki/wiki/08-FAQ#q-how-do-i-change-the-default-emulator-and-other-settings-for-gamessystems)