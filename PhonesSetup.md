Trinity Robotics uses the ZTE Speed for both robot controller and driver station. This documents our per-phone setup process.

# Initial setup
This is sourced from the FTC SDK manual, Appendix B.
  - Remove the SIM card from the phone. Pry the back cover off and use a paperclip to eject the SIM card.
  - Power up the phone by holding the power button until the phone lights up and buzzes.
  - Disable Talkback by clicking "Next"
  - Not transferring a phone number, so click "No"
  - Select English as the language
  - Connect to a WiFi network and click "Next"
  - Let the phone attempt to activate itself (this should fail which is OK)
  - Turn on Airplane Mode, then turn on WiFi

# Configuration
## Enable developer tools and USB debugging
  - In Settings, go to About phone and tap on the SW Version 7 times
  - Return to Settings, and tap on Developer Tools
  - Check USB debugging, and uncheck Verify apps over USB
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
    - disable all other keyboard
  - *Apps*: disable Android Live Wallpapers, Basic Daydreams, Black Hole, Browser, Bubbles, Calendar Storage, Chrome, Cloud Print, Contacts Storage, Dialer, Drive, Email, Exchange Servies, Gmail, Google Account Manager, Google Backup Transport, Google Calendar Sync, Google Contacts Sync, Google Pinyin, Google Play Books, Google Play Games, Google Play Movies & TV, Google Play Music, Google Play Newsstand, Google Play services, Google Play Store, Google Search, Google Services Framework, Google Text-to-Speech Engine, Google+, Hangouts, Home screen tips, Magic Smoke Wallpapers, Maps, Music, MusicFX, Music Visualization Wallpaper, OpenWnn, PhotoEditor, Phase Beam, Photo Screensavers, Print Spooler, Setup Wizard, SprintChameleonProvider, Street View, Swype, TalkBack, TouchPal Spanish Pack, TouchPal X, Video Player, Weather, YouTube
  - *Location*: off
  - *Security*: check Unknown sources
  - *Home screen*
    - delete widgets and default icons, leaving camera in the bottom dock
    - add Settings, File Manager, and FTC Driver Station to dock; also add FTC Driver Station to middle desktop

# Installing the driver station software
From the directory that adb is in (usually `~/Android/Sdk/platform-tools`), type `./adb install ~/Desktop/ftc_app/doc/apk/FtcDriverStation-release.apk`
If updating, first run `./adb shell pm uninstall com.qualcomm.ftcdriverstation`.

# Renaming Devices
Open the WiFi settings. Tap on the three dots in the bottom right corner, then select "Wi-Fi Direct." Tap "Rename Device" in the bottom bar. Name the driver station `####-DSx` and the robot controller `####-RCx`, where x is a positive integer (1, 2, etc).