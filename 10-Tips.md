# **10. Tips**

## **Export your systems rom list to an excel file**

The below command will export all the systems romnames in excel file for easy ref for any user. It was made by mitu one of the devs/admins of RetroPie:

`python3 ~/code/export.py ~/RetroPie/roms/full_list.xlsx -d`

## **Add hotkey combination to adjust audio gain while playing a rom**

Find your controller configuration file which should be located here:

`/opt/retropie/configs/all/retroarch/autoconfig/<controller>.cfg`

Where <controller> is your named after your controller `EXAMPLE: Microsoft X-Box 360 pad.cfg`

Edit the file and add the following to the bottom of the file and save it:

    input_volume_up_btn = "h0up"
    input_volume_down_btn = "h0down"

Restart your RetroPie.

After setting this configuration, <hotkey>+Up/Down on your D-pad becomes volume control for all libretro emulators.