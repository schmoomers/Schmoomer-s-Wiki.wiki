# **9. SP Fixes**

## **2.0 Fixes**

### **Add BGM back to HAL 9000**

To restore BGM Player on your HAL9000 menu:

- Log in to PlayBox from your computer. This can be done via SSH or using Windows explorer and typing in `\\<IP or host of your retropie>\` into the address bar.
- SSH/SFTP path: `/home/pi/RetroPie/retropiemenu`
- Windows Explorer Samba share path: `\\<IP or hostname>\home\RetroPie\retropiemenu`

Example: `\\192.168.0.3\home\RetroPie\retropiemenu`

- Place this [file](https://github.com/schmoomers/Schmoomer-s-Wiki/blob/main/wiki-files/sp-fixes/RetroPie-BGM-Player.sh) there.
- Restart Emulationstation