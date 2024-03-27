# Nightshade Wiki

![Nightshade Logo](https://github.com/haxislancelot/Nightshade/raw/main/wiki.png)

## Introduction

"Nightshade is a project created by an enthusiast who dedicates his free time to a strangely strange hobby - building things, creating and imagining ideas. This enthusiast doesn't know how to explain why he does this, much less how he manages to do such complex and grandiose things alone, but he imagines, dreams and makes these things come true, using. Blessed by his Brazilian way of performing the infamous tricks, he dreams of one day being able to help people who don't have such powerful machines, improving their experience as much as possible."

## Installation 
To correctly install Nightshade, you must download it through this [**link**](https://github.com/haxislancelot/Nightshade/releases), otherwise be as suspicious as possible.

1. Before launching the application, **allow it root access** if you are using KSU or another alternative method. If you are using Magisk, open the application and the application will ask for root, just click.
   - Before starting the application, **make sure you are connected to the internet** for correct installation, otherwise Nightshade will not be able to download and update the main script, along with other features.

2. **A toast message should appear** notifying you that the application responsible for toast messages has been successfully downloaded. This will only appear the first time you open the app.

3. The main script is **updated every time you open the internet-connected application**, but you are still responsible for updating the application. Check the support group for updates.

## Problem with curl

If you're reading this, it's because **your device doesn't support** `curl`, a binary used in my application, and without it, the app won't function properly. To work around this issue, follow these steps:

1. **Download Cross Compiled Binaries.**
   - First of all you must install **Cross Compiled Binaries**, responsible for installing several useful binaries that should be in all roms, but unfortunately many do not have them. You can download Ccbins from the link [**here**](https://zackptg5.com/downloads/ccbins_v11.zip).

2. **Install as module in your Magisk or KSU.**
   - After downloading the ZIP file, install it as a module in your Magisk or KSU.

3. **Restart your device.**
   - After the module is installed successfully, you must restart your device.

4. **Open Termux and execute ccbins.**
   - Open Termux and grant super user permissions, do this by typing `su` in the terminal. After that type `ccbins` and the menu should appear.

5. **Choose the `curl` binary.**
   - Enter option `6: Install binary` and choose the `curl` binary. After that **restart** your device.

If you follow all the steps above, you will be ready to use Nightshade, open the app and enjoy!

## Main script doesn't execute

If Nightshade opens but doesn't run any modes, we may have several possible scenarios.

1. **Your device doesn't support 'curl', so you'll need to [**download it**](https://github.com/haxislancelot/Nightshade/wiki#problem-with-curl) manually.**
   - To ensure that your device does not support `curl`, go into your terminal and type `su -c curl`.

2. **You've downloaded the app, but not the main script.**
   - Fixing this is relatively easy, just connect to the internet and open the app.

3. **Main script is broken.**
   - In this case you should report this to me in my [**support group**](https://t.me/nihilprojects), and then wait for me to fix it.

## Notification: "[ERROR] Your device does not support this mode"

If you get this message, there is nothing you can do for now as these modes do not exist for Mediatek devices.