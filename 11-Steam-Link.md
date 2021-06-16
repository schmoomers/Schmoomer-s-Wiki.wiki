# **11. Steam Link**

## **Enable Steam Link in EmulationStation**

If steam link is not enabled in EmulationStation, You will need to rename a file on your image to allow it to show up.

To rename the file you will need to remotely access your raspberry pi's terminal via SSH, or use the samba file shares.

**SSH**

To access the terminal, use PuTTY found in the [Tools](https://github.com/schmoomers/Schmoomer-s-Wiki/wiki/05-Tools) section of the wiki. The default username and password can be found in the [FAQ](https://github.com/schmoomers/Schmoomer-s-Wiki/wiki/08-FAQ)

Once you have accessed the system via SSH, run the following commands:

`mv /home/pi/RetroPie/roms/steam.OFF /home/pi/RetroPie/roms/steam`

Restart emulationstation:

From the main menu with your controller:

1. Press 'Start'

2. Select 'Quit'

3. Select 'Restart EmulationStation'

You should now see the Steam card as one of the options in the list of systems.

**Samba File Share**

To access the system via the samba file shares:

1. From Windows, a windows explorer browser.

2. Navigate to your Raspberry Pi Samba network shares by typing the following in the Explorer window address bar:

`\\playbox\`