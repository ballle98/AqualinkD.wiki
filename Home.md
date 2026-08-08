- [Install, Configuration](#install-configuration)
  * [Install](#install)
  * [run in foreground with logging](#run-in-foreground-with-logging)
  * [capture logs from the browser](#capture-logs-from-the-browser)
  * [openHAB MQTT discovery](OpenHAB-MQTT-Discovery) — discover AqualinkD through openHAB's Home Assistant binding
- [Developer instructions](#developer-instructions)
  * [Cross Compile with WSL and VS Code](#cross-compile-with-wsl-and-vs-code)
  * [Cross Compile and Eclipse IDE](#cross-compile-and-eclipse-ide)
  * [Enable Core Dumps](#enable-core-dumps)
  * [Programming Threads and Command Queues](Programming-Threads-and-Command-Queues) — threading, RS485 command flow, and PDA synchronization design
  * [Performance Baseline](Performance-Baseline) — v2.3.7 reference timings for rebase comparison

# Install, Configuration
see also https://github.com/sfeakes/AqualinkD/wiki

## Install

    sudo apt-get install git libsystemd-dev
    cd ~
    mkdir git
    cd git
    git clone https://github.com/ballle98/AqualinkD.git
    make clean
    make
    sudo make install

## run in foreground with logging

    sudo systemctl stop aqualinkd
    sudo release/aqualinkd -v -d -c /etc/aqualinkd.conf

## capture logs from the browser

go to the debug page http://[ip address]/debug.html (see https://github.com/sfeakes/AqualinkD#all-web-interfaces)

# Developer instructions

## Cross Compile with WSL and VS Code

This method uses Windows Subsystem for Linux (WSL) with Ubuntu and Visual Studio Code for cross-compiling AqualinkD to a Raspberry Pi (arm64 or armhf). Pre-configured workspace and sysroot sync scripts are available in the [dotfiles](https://github.com/ballle98/dotfiles.git) repo.

### Prerequisites

- Windows with WSL 2 and Ubuntu installed
- [VS Code](https://code.visualstudio.com/) with the [Remote - WSL](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack) and [C/C++](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools) extensions
- SSH key-based access to your Raspberry Pi (e.g. `ssh pi@pi` works without a password)
- Raspberry Pi running Raspberry Pi OS with `libsystemd-dev` installed (`sudo apt install libsystemd-dev`)

### 1. Install the cross-compiler toolchain in WSL

For arm64 (64-bit Raspberry Pi OS):

    sudo apt update
    sudo apt install build-essential gcc-aarch64-linux-gnu g++-aarch64-linux-gnu

For armhf (32-bit Raspberry Pi OS):

    sudo apt update
    sudo apt install build-essential gcc-arm-linux-gnueabihf g++-arm-linux-gnueabihf

### 2. Clone AqualinkD and dotfiles

    cd ~
    mkdir -p git
    cd git
    git clone https://github.com/ballle98/AqualinkD.git
    git clone https://github.com/ballle98/dotfiles.git

### 3. Sync the Raspberry Pi sysroot

The sysroot provides the Pi's headers and libraries so the cross-compiler can find them. The [sync-pi-sysroot.sh](https://github.com/ballle98/dotfiles/blob/main/bin/sync-pi-sysroot.sh) script uses `rsync` over SSH to mirror `/usr/include` and `/usr/lib` from the Pi.

For arm64:

    ~/git/dotfiles/bin/sync-pi-sysroot.sh pi@pi ~/sysroots/pi-arm64

For armhf, edit the script variables or create a wrapper that sets `ARCH_TRIPLET=arm-linux-gnueabihf` and `DYNAMIC_LOADER=ld-linux-armhf.so.3`.

### 4. Open the VS Code workspace

The pre-configured workspace file is at [`dotfiles/vscode/workspaces/AqualinkD.code-workspace`](https://github.com/ballle98/dotfiles/blob/main/vscode/workspaces/AqualinkD.code-workspace). It includes:

- **IntelliSense settings** — compiler path, sysroot include paths, and defines (`AQ_PDA`, `AQ_ONETOUCH`, `AQ_IAQTOUCH`, `AQ_RS16`, `AQ_MANAGER`, etc.) configured for arm64
- **Build tasks** — `make arm64` with the correct `--sysroot`, library paths, and link flags
- **Deploy tasks** — SCP the binary to the Pi and run in debug mode
- **Sysroot sync task** — re-sync the sysroot from within VS Code

Open it from WSL:

    code ~/git/dotfiles/vscode/workspaces/AqualinkD.code-workspace

### 5. Build

Use the VS Code build task (`Ctrl+Shift+B`) which runs:

    make arm64 \
      CC_ARM64="aarch64-linux-gnu-gcc --sysroot=$HOME/sysroots/pi-arm64" \
      LIBS="-L$HOME/sysroots/pi-arm64/usr/lib/aarch64-linux-gnu -Wl,-rpath-link,$HOME/sysroots/pi-arm64/usr/lib/aarch64-linux-gnu -lpthread -lm -lrt -lsystemd"

Or run it directly from the command line.

### 6. Deploy and test

The workspace includes a task **"AqualinkD: deploy & run debug on Pi"** that:
1. Builds the arm64 binary
2. SCPs it to `/tmp/aqualinkd` on the Pi
3. Stops the running `aqualinkd` service
4. Runs the new binary in debug mode with output logged to `/tmp/aqualinkd-debug.log`
5. Restarts the `aqualinkd` service when you press `Ctrl+C`

You can also deploy manually:

    scp release/aqualinkd-arm64 pi@pi:/tmp/aqualinkd
    ssh pi@pi 'chmod +x /tmp/aqualinkd && sudo systemctl stop aqualinkd && sudo /tmp/aqualinkd -d -v -c /etc/aqualinkd.conf'

### Switching to armhf

To target 32-bit Raspberry Pi OS, update the workspace settings:
- Change `C_Cpp.default.compilerPath` to `/usr/bin/arm-linux-gnueabihf-gcc`
- Change `C_Cpp.default.intelliSenseMode` to `linux-gcc-arm`
- Replace `aarch64-linux-gnu` with `arm-linux-gnueabihf` in include paths, sysroot paths, and build tasks
- Use the `make armhf` target instead of `make arm64`

---

## Cross Compile and Eclipse IDE
1. start with these instructions based on https://www.cososo.co.uk/2015/12/cross-development-using-eclipse-and-gcc-for-the-rpi/
   1. Install GCC Cross compiler from http://gnutoolchains.com/raspberry/ (alternatively you can get the toolchain here https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-a/downloads)
   2. Synchronise header file and library versions 
      1. with older versions of the tool chain use c:\SysGCC\Raspberry\TOOLS\UpdateSysroot.bat
      2. With newer versions download and install https://sysprogs.com/SmarTTY/download/ then execute something like this to update sysroot

`"C:\Program Files (x86)\Sysprogs\SmarTTY\SmarTTY.exe" /UpdateSysroot:C:\SysGCC\raspberry64\aarch64-linux-gnu\sysroot`

or

`"C:\Program Files (x86)\Sysprogs\SmarTTY\SmarTTY.exe" /UpdateSysroot:C:\SysGCC\raspberry\arm-linux-gnueabihf\sysroot`

2. import project from github.  If you clone project using git import as general git project then convert to C/C++ project
3. configure as makefile project
4. Use these instructions to configure the toolchain https://stackoverflow.com/a/27180772/454658
   1. Unfortunately it's not obvious or intuitive, how to set the properties for a particular (cross-)toolchain, that should be bound to a project.  To make these property settings available, first go to the C++ Build/Builder Settings Tab in the project properties dialog and check the Generate Makefiles automatically option. Don't click the Apply or OK button now! 
   2. Proceed to the C++ Build->Settings sub page and fill in the cross-toolchain prefix, and path where the binaries are actually located.
![image](https://user-images.githubusercontent.com/2252524/186009076-e33adce5-842b-43b7-8159-09308cdd9298.png)

   3. Go back to the "C++ Build:Builder Settings" Tab and uncheck the Generate Makefiles automatically
   4. Override the compiler in "C++ Build:Behavior" Tab.  Build arguments set to 

`CC=aarch64-linux-gnu-gcc GCCFLAGS="-Wall -g -Og -fsanitize=address -static-libasan" -j`

or

`CC=arm-linux-gnueabihf-gcc GCCFLAGS="-Wall -g -Og -fsanitize=address -static-libasan" -j`

![image](https://user-images.githubusercontent.com/2252524/186011589-3283dd89-9c5d-4047-808b-c51764fffa61.png)


5. (No longer needed with Eclipse 2022-06) Configure Build Output Parser compiler pattern https://help.eclipse.org/2020-06/index.jsp?topic=%2Forg.eclipse.cdt.doc.user%2Fconcepts%2Fcdt_c_scanner_discovery.htm
   1. Go to either "Window -> Preferences -> C/C++ -> Build -> Settings -> Discovery Tab -> CDT GCC Build Output Parser" or "Project -> Properties -> C/C++ General -> Preprocessor Include... -> Providers -> CDT GCC Build Output Parser"
   2. Change compiler pattern to add wildcard match in front of gcc so it will match arm-linux-gnueabihf-gcc `(.*g?cc)|(.*[gc]\+\+)|(clang)`
![image](https://user-images.githubusercontent.com/2252524/186017814-419d8f62-b1a8-4352-995d-8bdaf6e68824.png)

   3. When you build you should see wrench icons on the c files and the grey out sections in the editor related to #ifdef should be correct.  Note you may need to change the active build configuration or select "Project -> C/C++ Index -> Rebuild"

## Enable Core Dumps

You can follow these instructions to enable core files https://pve.proxmox.com/wiki/Enable_Core_Dump_systemd

rebuild the code with debug symbols, and turn on address sanitize (we're looking for memory corruption)

    make DBG="-g -Og -fsanitize=address -static-libasan"
    make install
    export ASAN_OPTIONS=abort_on_error=1
    aqualinkd -v -d -c /etc/aqualinkd.conf

when it crashes "sudo -i" to become root, run gbd and dump the back trace with the bt command

    cd /var/lib/coredumps/
    ls
    gdb /home/pi/git/AqualinkD/release/aqualinkd core-aqualinkd-sig11-user0-group0-pid386-time1554347133
    bt

## Eclipse remove file explorer

![image](https://github.com/ballle98/AqualinkD/assets/2252524/7c4cb5ad-5f05-4d55-b84d-0e7993592de2)
