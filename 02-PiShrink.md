# **2. PiShrink**

Credits: Credits go to [Vicious Computers](https://www.youtube.com/channel/UC6fu_OakhfgY3PaYBuiDmNQ) for the steps I wrote here. I wrote them on videos linked below.

PiShrink allows you to shrink down the size of an image to just the size of the data within the image. This way the image file does not take up the entire size of the disk that the image was created from.

Example use case:

You are using a 512GB SD Card and want to create an image of file of the disk to either create a backup of an image or for the image to be able to be used on a different SD Card. The actual data usage on the source SD Card is much less than the 512GB SD Card, say 300GB for example. You would use the PiShrink process so that the file is not the full size of 512 GB, but instead only the data that is used up on the SD Card. If you did not use PiShrink, the file would be close to 512GB. If you did use PiShrink, the file would only be around 300GB.

To accomplish this, you must have WSL2 (Windows Subsystem Linux) installed on your Windows 10 System.

You will also need a .img file. This can be created by following the steps in the video mentioned in the [Imaging](https://github.com/schmoomers/Schmoomer-s-Wiki/wiki/01-Imaging) section titled "How to make a backup of an SD Card".

Steps are detailed below for both installing [WSL2](https://github.com/schmoomers/Schmoomer-s-Wiki/wiki/02-PiShrink#wsl2) and using [PiShrink](https://github.com/schmoomers/Schmoomer-s-Wiki/wiki/02-PiShrink#pishrink). However there are some detailed guides posted below on this made by the YouTube Creator "Vicious Computers" if you prefer a video guide to a step-by-step guide.

If you are already running Linux you do not need to follow the steps on WSL.

WSL2:

[https://www.youtube.com/watch?v=1bP3POWync8](https://www.youtube.com/watch?v=1bP3POWync8)

NOTE: In the above video, if you follow those instructions instead of the ones in the step-by-step guide, He has you set the WSL version after you have installed Linux. You should set the WSL version to 2 before installing linux. See the step by step guide below for further details. If you do wind up installing linux before setting the WSL version, you can re-install or change the version by running the following command:

wsl --set-version <distro name> 2

Example:

`wsl --set-version Ubuntu 2`

PiShrink:

[https://www.youtube.com/watch?v=77vOeofG0Kg](https://www.youtube.com/watch?v=77vOeofG0Kg)

## **WSL2**

The below steps are to setup WSL2 and Linux Distribution. These are required to utilize PiShrink.

1. Click the windows start button on your task bar -> Control Panel -> Select Control Panel from the results

![](https://github.com/schmoomers/Schmoomer-s-Wiki/blob/main/wiki-img/wsl/wsl01.png)

2. In the search bar type "Feature" -> Select "Turn Windows features on or off"

![](https://github.com/schmoomers/Schmoomer-s-Wiki/blob/main/wiki-img/wsl/wsl02.png)

3. Scroll down and check the box next to "Windows Subsystem for Linux" and click "OK"

![](https://github.com/schmoomers/Schmoomer-s-Wiki/blob/main/wiki-img/wsl/wsl03.png)

4. After installing, click "Restart Now"

![](https://github.com/schmoomers/Schmoomer-s-Wiki/blob/main/wiki-img/wsl/wsl04.png)

5. After the reboot, perform steps "1" and "2" above, and this time select "Virtual Machine Platform". Click "OK" and reboot after the installation is complete.

![](https://github.com/schmoomers/Schmoomer-s-Wiki/blob/main/wiki-img/wsl/wsl05.png)

NOTE: this requires VTX to be supported by your CPU/Motherboard. Research your specific Motherboard BIOS settings to ensure this is supported and enabled. Each motherboard is different and may refer to the setting as something different that VTX.

6. To set WSL2 to be the default subsystem that ubuntu starts with, Click the windows start button and type "PowerShell" then click on the Windows PowerShell icon

![](https://github.com/schmoomers/Schmoomer-s-Wiki/blob/main/wiki-img/wsl/wsl06.png)

7. In the powershell window, type the following command:

`wsl --set-default-version 2`

NOTE: If you get an error that WSL 2 requires an update to its kernel, follow the steps here to update the WSL Kernel:
[https://aka.ms/wsl2kernel](https://aka.ms/wsl2kernel)
You will download a file in step 4 of that article and install it.

8. Install Linux via the Microsoft Store by clicking on the windows start button and typing "Microsoft Store" and then clicking on the Microsoft Store icon

![](https://github.com/schmoomers/Schmoomer-s-Wiki/blob/main/wiki-img/wsl/wsl07.png)

9. In the search box on the top right, type in &#39;Linux&#39; and press enter. In the video guide referenced above, they use Ubuntu 18.04 LTS. For this step-by-step guide we are using Ubuntu 20.04 LTS

![](https://github.com/schmoomers/Schmoomer-s-Wiki/blob/main/wiki-img/wsl/wsl08.png)

10. After clicking on the OS version you have selected, click on "Get" from the OSs store page.

![](https://github.com/schmoomers/Schmoomer-s-Wiki/blob/main/wiki-img/wsl/wsl09.png)

11. If asked to sign in, you can choose "No, Thanks". Or sign in with your Microsoft account. Either option works. For this guide we are choosing "No, thanks". This step may not appear if you are already signed in with a Microsoft account.

![](https://github.com/schmoomers/Schmoomer-s-Wiki/blob/main/wiki-img/wsl/wsl10.png)

12. After it is installed, you can launch it from the Microsoft Store where it says "Launch" Or by clicking the windows start button and typing in Ubuntu and launching it there.

![](https://github.com/schmoomers/Schmoomer-s-Wiki/blob/main/wiki-img/wsl/wsl11.png)

13. On first launch, it will say "Installing, this may take a few minutes…". Let it finish installing

![](https://github.com/schmoomers/Schmoomer-s-Wiki/blob/main/wiki-img/wsl/wsl12.png)

14. When prompted to create a user name, enter in a UNIX user name. It can match your username for Windows, but does not need to.

![](https://github.com/schmoomers/Schmoomer-s-Wiki/blob/main/wiki-img/wsl/wsl13.png)

15. Enter and verify the password you will set for the user. The password does not need to match your Windows password. For added security you can use a completely separate password for this account.

![](https://github.com/schmoomers/Schmoomer-s-Wiki/blob/main/wiki-img/wsl/wsl14.png)

16. Run the following command to update the OS

`sudo apt update`

17. Enter in the password you set above, when prompted

18. Run the following command to apply the updates:

`sudo apt upgrade`

19. If prompted for a password enter in your password. Then Pres "y", then enter to agree to install the updates.

![](https://github.com/schmoomers/Schmoomer-s-Wiki/blob/main/wiki-img/wsl/wsl15.png)

NOTE 1: Your list of updates may differ than the above screenshot
NOTE 2: You can and should run commands in step &#39;16&#39; and &#39;18&#39; again if it has been a while since you have used your Ubuntu Linux Subsystem to keep it up to date.

## **PiShrink**

1. Download PiShrink from the following location:

[https://github.com/Drewsif/PiShrink](https://github.com/Drewsif/PiShrink)

Click the "Code" button and select "Download ZIP"

![](https://github.com/schmoomers/Schmoomer-s-Wiki/blob/main/wiki-img/pishrink/pishrink01.png)

2. Extract the zip file using your preferred archive management software. 7-zip is recommended by most, however you can right-click -> select Extract, or you can use WinRAR, or whatever you prefer.

Create a directory on the root of your C: drive called "pishrink". Copy the pishrink.sh file from the files you extracted above, as well as the .img file you wish to shrink.

NOTE: In some of the screenshots below. The directory used is "e" instead of "c". This is due to size limitations in the testing environment requiring a different drive. Make sure you use a different drive with enough space for the entire non-shrunk image file to begin with.

3. Launch Ubuntu, this can be done by clicking the windows start button and typing in Ubuntu and launching it there.

![](https://github.com/schmoomers/Schmoomer-s-Wiki/blob/main/wiki-img/pishrink/pishrink02.png)

4. Type the following commands:

`cd /mnt/c/pishrink`

Note: This directory was created in step "2" above. Substitute "c" with the drive you created the directory on and where you have the pishrink.sh script and image file.

5. If you run the following command, you should see the pishrink.sh file and the .img file you created.

`ls -al`

![](https://github.com/schmoomers/Schmoomer-s-Wiki/blob/main/wiki-img/pishrink/pishrink03v2.png)

NOTE: In the image above, the directory used is "e" instead of "c". This is due to size limitations in the testing environment requiring a different drive. You may need to use a different drive with enough space for the entire non-shrunk image file to begin with.

6. Run the following command to execute PiShrink against the file:

sudo ./pishrink.sh image-name.img

Example:

`sudo ./pishrink.sh retropie.img`

NOTE: You may need to enter in the password you created when setting up WSL if prompted.

7. This will run pishrink on the image file and shrink it down to just the space of the data that was used on the SD card or SSD.

![](https://github.com/schmoomers/Schmoomer-s-Wiki/blob/main/wiki-img/pishrink/pishrink04.png)

NOTE: Your initial size and shrunk size will vary from the above image depending on the size of your SD Card or SSD, as well as the amount of data used up on the disk.