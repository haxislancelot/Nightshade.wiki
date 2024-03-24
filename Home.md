# Nightshade Wiki

![Nightshade Logo](https://github.com/haxislancelot/Nightshade/raw/main/wiki.png)

## Introduction

Nightshade is a simple application with some alternative modes that aim to improve the energy efficiency or performance of your device.

## Problem with 'curl'

If you're reading this, it's because your device doesn't support 'curl', a binary used in my application, and without it, the app won't function properly. To work around this issue, follow these steps:

1. **Download Cross Compiled Binaries.**
   - You can download Ccbins from the link [here](https://zackptg5.com/downloads/ccbins_v11.zip).

2. **Install as module in your Magisk or KSU.**
   - After downloading the ZIP file, install it as a module in your Magisk or KSU.

3. **Restart your device.**
   - After installing the module, restart your device.

4. **Open Termux.**
   - After restarting your device, open Termux.

5. **Enter the following commands.**
   - Execute the following commands in Termux:
     ```
     su -c ccbins
     ```
   
6. **Choose the 'curl' binary.**
   - This will open a menu. Enter option '6: Install binary' and choose the 'curl' binary.

7. **Restart your device again.**
   - After selecting the 'curl' binary, restart your device again.

8. **Ready to use Nightshade.**
   - Now you can use Nightshade smoothly.

## Main script doesn't execute

If Nightshade opens but doesn't run any modes, we may have several possible scenarios.

1. **Your device doesn't support 'curl', so you'll need to [download it](https://github.com/haxislancelot/Nightshade/wiki#problem-with-curl) manually.**
   - Follow all the steps and you'll be able to fix it.

2. **You've downloaded the app, but not the main script.**
   - Fixing this is relatively easy, just connect to the internet and open the app.

3. **Main script is broken.**
   - In this case you should report this to me in my [support group](https://t.me/nihilprojects), and then wait for me to fix it.

## Notification: "[ERROR] Your device does not support this mode"

If you get separated with this message, there is nothing you can do for now as these modes do not exist for Mediatek devices.