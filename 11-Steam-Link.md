# **11. Steam Link**

## **What is Steam Link?**

Steam Link allows you to stream games from your computer. You will have to have your computer on and connected to the same network as your raspberry pi. An ethernet connection on both the computer and Raspberry Pi is recommended for the best streaming quality and lag/latency free experience.

Steam Link leverages similar technology to Steam Remote Play. To learn more about it follow the below link:

[Steam Remote Play](https://store.steampowered.com/remoteplay_hub)

## **Enable Steam Link in EmulationStation**

If steam link is not enabled in EmulationStation, You will need to rename a file on your image to allow it to show up.

To rename the file you will need to remotely access your raspberry pi's terminal via SSH, or use the samba file shares. Choose one of the options listed below. Do not follow both.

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

NOTE: If you are prompted for a username and password at any time, refer to the default username and password in the [FAQ](https://github.com/schmoomers/Schmoomer-s-Wiki/wiki/08-FAQ)

3. Open the 'roms' folder

4. Right click on the 'steam.OFF' folder, select rename, and rename it to 'steam'

From the main menu with your controller:

1. Press 'Start'

2. Select 'Quit'

3. Select 'Restart EmulationStation'

You should now see the Steam card as one of the options in the list of systems.

## **Connecting Steam Link to your computer**

1. In EmulationStation, select the 'Steam' card from the list of systems/collections.

2. In the list of games, select 'Steam Link Official'

3. If this is the first time setting up, you will be walked through some network tests and scans for systems running steam on your local network.

NOTE: If steam does not find your system running steam on your local network, check your host systems firewall or network configuration to ensure the raspberry pi is permitted to communicate with your computer, and that it is on the same network as your computer.

4. On the 'Connect to Computer' screen select the computer you wish to connect Steam Link with, and you will be given a numerical code on your raspberry pi. On your computer, you will receive a steam prompt to enter in the same numerical code.

5. When at the screen where you can click start playing, do NOT click start playing. You will need to configure your controller first.

## **Initial Controller configuration**

It is recommended to have a mouse connected to your pi for the following steps so that you can skip button prompts if your controller is missing buttons during step 4.

Steam has multiple configuration options you can configure and those configurations can be made for each game. This guide does not go into those details. However, when first connecting via steam link you will need to map out basic controls for your controller(s) you have connected to your Pi.

1. At the screen prompting you to click start playing, select the cog icon in the top right corner of the screen

![](https://github.com/schmoomers/Schmoomer-s-Wiki/blob/main/wiki-img/steam-link/steam-link-01.png)

2. Select Controller

![](https://github.com/schmoomers/Schmoomer-s-Wiki/blob/main/wiki-img/steam-link/steam-link-02.png)

3. Select the controller you want to configure (there is only one in the below example image) and select 'Setup Controller'

![](https://github.com/schmoomers/Schmoomer-s-Wiki/blob/main/wiki-img/steam-link/steam-link-03.png)

4. You will be asked to press buttons based on a prompt. If there are any buttons you do not have on your controller, you can press the skip button using a mouse.

![](https://github.com/schmoomers/Schmoomer-s-Wiki/blob/main/wiki-img/steam-link/steam-link-04.png)

5. Configure any other controllers you have connected to your pi. If you attach new controllers you will also need to go through these steps again.

6. Go back to the 'Start Playing' option and click 'Start Playing'. Your computer will launch Steam in Big Picture Mode, and you should see a mirror image on your raspberry pi where you can control it remotely from your pi and playing using the controller connected to your pi.