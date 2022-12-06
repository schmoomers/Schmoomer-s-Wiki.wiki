# **7. Controllers**

The below controllers and accessories have been tested and confirmed working. Further below there are some that are partially working or require additional configuration.

## Working Controllers

### Wired

- Official Xbox One - NOTE: USB-C controllers do not work, must use controllers with Micro USB ports on them

- Official PS4 DualShock 4

- Official PS3 Controller

- Eightarc Ebony Fusion Fight Stick - PS3/PC Mode

- Play Blue Wired Controller for Xbox 360 (generic 360 controller)

- Razer Panthera - PS4 mode

- Logitech Precision

- ChillStream

- Logitech F310 Gamepad - Both X-Input and D-Input

- PS 2 Controller (With MAYFLASH Universal Adapter in Accessories below)

### Wireless

- Official PS3 Controller (Bluetooth)

- Official PS4 DualShock 4

- ~~[Be1 Wireless Gaming Controller](https://smile.amazon.com/gp/product/B0894R96LR/) - Xbox Style **Schmoomer's Choice**~~ Currently unavailable at the time of this update.

- [GameSir T4 pro Wireless Game Controller](https://www.amazon.com/GameSir-Wireless-Controller-Customizable-Showstopping/dp/B07HG51ZYK) - Seems to be the successor to the above controller. The best connection method with this controller is the Apple/MFI Bluetooth pairing method (hold B button + Home). The USB dongle causes RetroPie to crash. The Android Bluetooth pairing mode (B + Home) seems to skip the left thumbstick button after pulling the right trigger during controller input configuration.

- 8BitDo M30 bluetooth

- Wii U Pro controller bluetooth (pick option 3, NoInputNoOutput)

- Official Xbox 360 Controllers - With below adapters

**Xbox 360 Wireless Controller Adapters**

- Official Xbox 360 Wireless Controller Adapter

- [QUMOX Wireless Gaming Receiver](https://smile.amazon.com/gp/product/B00LUJTK3I)

NOTE: you cannot use two or more of the same QUMOX adapters at the same time. They seem to conflict with each other and have crashed emulationstation for some.

### Accessories:

- [MAYFLASH Magic-NS Wireless Bluetooth Controller Adapter Converter](https://www.amazon.com/Mayflash-Magic-NS-Wireless-Controller-Nintendo/dp/B079B5KHWQ)

- CronusMax Plus Cross Cover Gaming Adapter

- DolphinBar - Mouse/Keyboard Mode - Wiimote + Classic Controller Pro no L3 or R3 - Mode 4 (Wii Remote Emulation for Dolphin emulator) does not work 
(https://www.mayflash.com/Products/NINTENDOWiiU/W010.html)

- [MAYFLASH Universal Adapter For Xbox360/Ps3/Ps2/Ps Vita Tv/Pc Usb](https://smile.amazon.com/MAYFLASH-Universal-Adapter-Xbox360-Vita/dp/B0089OBLDO)

- [8Bitdo Wireless USB Adapter](https://smile.amazon.com/gp/product/B0786JC6VW)

NOTE: The brown colored version of the 8BitDo wireless USB adapter works best. It is recommended to use this with any 8BitDo controllers instead of the built in Bluetooth adapter. The gray version can be used, however you will have to overwrite the firmware on the gray adapter with the firmware that is used for the brown adapter. Use the [8BitDo firmware updater software](https://support.8bitdo.com/firmware-updater.html) to apply this.

### Semi working controllers (requires additional configuration or not all buttons work)

**Wired**

- 3 button Genesis Mini - Hotkey when set does not work

- Steam controller wired (not all buttons detected)

- Thrustmaster T-FLIGHT HOTAS X in PS3 mode - Must be configured in retroarch

**Wireless**

- PowerA Wireless Controller for Nintendo Switch - GameCube Style: Silver - In configure input cannot read left analog stick down - The buttons must be configured in retroarch

- Switch Pro controller - pick option 3: NoInputNoOutput - In configure input it does not detect right thumb click and right analog right. The lights will stay in sync mode but it's connected. - The buttons must be configured in retroarch

- Official Xbox One Bluetooth - Requires xpadneo drivers - Multiple issues in various emulators and games in button mappings - Some Emulators see two controllers instead of one.