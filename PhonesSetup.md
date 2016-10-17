Trinity Robotics uses the ZTE Speed for both robot controller and driver station. This documents our per-phone setup process.

# Initial setup
This is sourced from the FTC SDK manual, Appendix B.
  - Remove the SIM card from the phone. Pry the back cover off and push the SIM card to eject it.
  - Power up the phone by holding the power button until the phone lights up and buzzes.
  - Disable Talkback by clicking "Next"
  - Select English as the language
  - Connect to a WiFi network and click "Next"
  - Let the phone attempt to activate itself (this should fail which is OK) - if it asks to transfer a phone number select "no"
  - Turn on Airplane Mode, then turn on WiFi
  - Let sit for 2 minutes
  - Perform system updates; phone should be at N9130V1.0.0B11 (as of this writing).

# Configuration
## Enable developer tools and USB debugging
  - In Settings, go to About phone and tap on the SW Version 7 times
  - Return to Settings, and tap on Developer Tools
  - Check USB debugging
  - In Settings > Connect to PC, check Don't ask me again

## Customizations
Most of these are in the Main settings unless otherwise specified.
  - *Disable animations*: in Settings > Developer Tools > Window/Transition/Animator scale, set to Animation off
  - *Disable sync*: in Quick settings > pull down menu, click Sync to disable
  - *Disable network notification*: in Settings > WiFi > Advanced, uncheck Network notification
  - *Display*
    - Brightness: turn off auto-brightness
    - Auto-rotate: off
    - Sleep: 10 minutes
    - Daydream: off
  - *Language and Input*
    - Default: Android Keyboard (AOSP)
    - disable all other keyboards
  - *Apps*: disable Android Live Wallpapers, Basic Daydreams, Black Hole, Browser, Bubbles, Calendar Storage, Chrome, Cloud Print, Contacts Storage, Dialer, Drive, Email, Exchange Services, Gmail, Google Account Manager, Google Backup Transport, Google Calendar Sync, Google Contacts Sync, Google One Time Init, Google Partner Setup,  Google Pinyin, Google Play Books, Google Play Games, Google Play Movies & TV, Google Play Music, Google Play Newsstand, Google Play services, Google Play Store, Google Text-to-Speech Engine, Google+, Hangouts, Home screen tips, Magic Smoke Wallpapers, Maps, Market Feedback Agent, Music, Music Visualization Wallpaper, MusicFX, OpenWnn, Phase Beam, Photo Screensavers, PhotoEditor, Print Spooler, Setup Wizard, SprintChameleonProvider, Street View, Swype, TalkBack, TouchPal Spanish Pack, TouchPal X, Video Player, Weather, YouTube. **REBOOT** after this step.
  - *Location*: off
  - *Security*: check Unknown sources. set owner info to "FTC xxxz - Robot Controller/Driver Station y"
  - *Home screen*
    - delete widgets and default icons
    - In bottom dock: Camera, FTC Driver Station, File Manager, Settings
    - add FTC Driver station to middle desktop (3rd row 2nd column)

# Installing the driver station software
From the directory that adb is in (usually `~/Android/Sdk/platform-tools`), type `./adb install ~/Desktop/ftc_app/doc/apk/FtcDriverStation-release.apk`
If updating, first run `./adb shell pm uninstall com.qualcomm.ftcdriverstation`.

# Renaming Devices
Open the WiFi settings. Tap on the three dots in the bottom right corner, then select "Wi-Fi Direct." Tap "Rename Device" in the bottom bar. Name the driver station `####-DSx` and the robot controller `####-RCx`, where x is a positive integer (1, 2, etc).

Make sure to forget any WiFi network it was connected to.