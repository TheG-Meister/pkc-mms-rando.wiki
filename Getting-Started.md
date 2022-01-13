This article is still in progress! Check back later.

A detailed guide on how to set up pkc-mms-rando! Follow this guide through from top to bottom

# Windows 10 & 11 - Windows Subsystem for Linux (WSL)

Windows Subsystem for Linux (WSL) allows an instance of Linux to run on a Windows machine. Linux is necessary to turn disassemblies into ROMs, so this process is adapted to carry out the whole randomisation process through Linux.

Full setup instructions for WSL can be found [here](https://docs.microsoft.com/en-us/windows/wsl/install).

* If on Windows 10, update your PC. The following WSL install process is possible on all Windows 11 versions, but only more recent versions of Windows 10
* Right click the Start button, and select `Command Prompt (Admin)` or `Windows PowerShell (Admin)`
* In the window, type `wsl --install`
* Once the install process has finished, restart your computer
* Upon logging in, a window named `Ubuntu` should appear and continue installing
* This sometimes hits an error with code `0x80070003` or `0x80370102`. If this happens, you may need to enable CPU virtualisation in your computers BIOS settings. You'll have to figure out how to do this for your machine, but the option is often found under CPU settings. Once you have done this, restart your computer again and launch Ubuntu from the Start Menu.

## Using a command prompt

If this is your first time encountering a command prompt, they aren't as scary as they look!

* Commands are run by typing into the box and pressing `Enter`
* The `_` character is your cursor, which you can move left and right using the arrow keys
* If you need to clear the text on the current line, press `Ctrl + C`
* `Ctrl + C` will also stop an executing command. Be careful with this, as often programs are working away quietly in the background. Stopping them early can break things!
* Considering this is the shortcut for copying on Windows, you can highlight text from the command line using Left Click + drag, then press `Ctrl + C` to copy
* To paste text into the prompt, simply Right Click
* The up arrow will scroll through your previously entered commands. Continuing to press it will scroll through your command history
* When the command line itself is ready to accept a new command, it will display something like `user@DESKTOP-1234ABC:~$`

An essentially part of using a command prompt is changing your working directory.

* When you start a command prompt, you end up in the home directory for your user. This is abbreviated as `~` and shown at the end of the command prompt - `~$`
* The absolute file path of this directory is `/home/user/`, where user is your username
* While absolute file paths in Windows start with a drive letter (eg. `C:\` or `D:\`), the root directory in Linux is `/`. Starting any file path with this will make the path absolute instead of relative
* You can change your working directory by typing `cd` followed by a relative or absolute file path (and pressing Enter)
  * `cd /` will take you to the root directory
  * `cd /mnt/c/` will take you to your Windows `C:` drive
  * 

## Final Setup

* Once Ubuntu has finished installing, follow the setup instructions by providing a Username and Password
  * The password prompt won't display what you are typing on screen, but it is listening
  * Keep your password safe, as resetting it could be complicated!
* Type 

1. If on Windows 10 or 11, install [Windows Subsystem for Linux]
1. Install prerequisites `make`, `gcc`, `git`, `bison`, `pkg-config`, `libpng-dev` and `openjdk-17-jre-headless`
2. `git clone https://github.com/rednex/rgbds -b v0.5.2 --depth=1`
3. `sudo make install -C rgbds`
5. Clone a disassembly and rename the directory to `input/`
6. Place `pkc-mms-rando-0.1.1.jar` and `run.sh` in the same directory as `input/`
7. `bash run.sh` adding options for randomisers, such as `--warps` or `--music-pointers`
8. Wait a few minutes for a file ending in `.gbc` to appear