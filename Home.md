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
   - This will open a menu. Enter option '6' and choose the 'curl' binary.

7. **Restart your device again.**
   - After selecting the 'curl' binary, restart your device again.

8. **Ready to use Nightshade.**
   - Now you can use Nightshade smoothly.