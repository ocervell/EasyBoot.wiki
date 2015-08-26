# EasyBoot
**How to download, build and boot an Android version to your smartphone.**
**How to turn a wireless interface (WLAN) into an Access Point.**

You can be here for multiple reasons:  
* You’re a developer and want to try your hand on kernel, driver or module development, but you know it’s a tough process and altogether very discouraging.  
* You want to experiment with the Android kernel for a school / personal project.  
* You really need that custom ROM on your phone to brag in front of your friends.  
*	You want to develop your own ROM.  
*	…  

You can have different motivations:  
* You don’t want to understand all the process for building and flashing a new kernel (see part 1).  
* You want to understand all the process for building and flashing a new kernel (see part 2).  
 
## Part I: EasyBoot
EasyBoot is a small utility based on various tutorials and open-source software that provides easy-to-use tools (mostly shell scripts) to build and boot a new Android version easily.  

### Get it ready in 2 minutes
No more than that.  
Remember, this is the easy way: it won’t give you any understanding of what you are doing (except maybe if you read the scripts you’re executing), but you will have a working system after that, and a newly-flashed Android on your phone. If you want to know what’s really going on, go to part II.  

## Requirements
* Ubuntu 14.0.4
* Git - `sudo apt-get install git` on Ubuntu

### 1. Get the Git repository
`git clone https://github.com/ocervell/EasyBoot ` 

### 2. Read the README.md on GitHub
Go to the Git repository on GitHub at the address [https://github.com/ocervell/EasyBoot](https://github.com/ocervell/EasyBoot).  
Read the README.md in the main folder to get started, **or just follow the easy steps below**.
For a minimal configuration:
* `./configure` in the main folder - run the configuration script. This will install utilities using apt-get, get the Git submodules such as toolchains, some android SDK tools (adb, fastboot), as well as the hammerhead kernel for Nexus 5.  
* `source init.sh` in the main folder. This will set up the environment.  
Please note that you have to run this script on each boot or terminal. Alternatively, to make the environment permanent, copy the content of this file to your `~/.bashrc` file: `cat init.sh >> ~/.bashrc`

### 3. Play around
Now you can just launch the scripts after configuring the environment according to the README.md in the main folder.  
Read the README in each folder to know how to use the scripts.  

**wireless-config**  
Create Access Points, monitor the interface and activate Power Save Mode using the scripts in wireless-config. You can modify the hostapd default configuration to fit your needs (you can find some information online on how to configure the hostapd configuration file.  

**android**  
Build, flash kernels to your Android device, flash a custom recovery to avoid hard-freezing your device. Contains all the tools (Google’s ADB and FASTBOOT, arm-eabi toolchain, image handling tools) as git submodules.

## Part II: The (not-so) hard way
What we are going to do  
* **Set up the environment**, which means downloading the necessary tools that will allow us to build our kernel.
* **Download an Android kernel, preferably up-to-date (and suited to our device).
* **Build the kernel** for a different target architecture (ARM): this is called cross-compiling.
* **Make a new custom image** with our modified kernel (a ROM).
* **Flash that image in our device**, or **launch it with an Android simulator**.

### Set up the environment
**Installing utilities**
`sudo apt-get -y install wget git bison gcc-multilib g++-multilib gperf libxml2-utils make python-networkx zlib1g-dev zip gnupg flex libpcre++-dev libsdl-dev libesd0-dev libwxgtk2.8-dev build-essential curl libncurses5-dev valgrind libreadline6-dev libc6-dev x11proto-core-dev libx11-dev libz-dev gawk texinfo automake libtool cvs`
These utilities will be required later by the toolchain and the bootimg tools.

**Installing Java SDK**  
`sudo apt-get install oracle-jdk-installer-8`  
Java SDK is required for some utilities to work properly.

**Installing a Toolchain**  
`git clone https://android.googlesource.com/platform/prebuilts/gcc/linux-x86/arm/arm-eabi-4.7`  
A toolchain is a set of tools that will (in this context) allow us to compile (or build) an Android kernel into an image, that we will flash into our device.  
The difficulty is that Android devices are usually running ARM processors, like most of portable devices today, and your computer is usually running Intel x86 processors. These architectures are different, so we need the toolchain to ensure that our kernel will be compiled for the ARM architecture.

**Installing bootimg tools**
`git clone https://github.com/ocervell/android_img_repack_tools.git`  
After we build a kernel, we have an image ready. This image must be unpacked to take only what’s interesting: the kernel. Then it needs to be repacked into a boot image that can be flashed in our device.  
That's what these tools are for: creating and manipulating boot images.

**Installing flashing tools**  
`sudo apt-get install android-adb android-fastboot`  
What the hell is flashing ? It is just the process to put your custom Android on your phone. For that, we need some Google tools: adb and fastboot.  
**adb:** Communicate via USB with your device and run a daemon server.  
**fastboot:** Launch commands to your device in bootloader-mode (used to flash images to the device).

### Downloading an Android kernel
**Stay up to date **  
We want to ensure that our kernel will stay up-to-date with the upstream development, so it’s recommended to use the revision control program `git`. Plus all the sources are easily accessible using git.

**Download the kernel**  
For each version of Android (e.g Lollipop 5.1), there will be multiple sub-versions corresponding to different devices.  
To make it easier, Google has different git repositories each corresponding to a family of device. Each family has it's own codename. Run `git clone https://android.googlesource.com/kernel/codename` replacing the codename by the appropriate one for your device (look at the table below to know what codename your device corresponds to).


**Complete list for Google devices**
* Nexus 6 - shamu
* Nexus Player - fugu
* Nexus 9 (LTE) - volantisg
* Nexus 9 (Wi-Fi) - volantis
* Nexus 5 (GSM/LTE) - hammerhead
* Nexus 7 [2013] (Wi-Fi) - razor
* Nexus 7 [2013] (Mobile) - razorg
* Nexus 10 - mantaray
* Nexus 4 - occam
* Nexus 7 (Wi-Fi) - nakasi
* Nexus 7 (Mobile) - nakasig
* Nexus Q - tungsten
* Galaxy Nexus "maguro" - takju or yakju
* Galaxy Nexus "toro" (Verizon CDMA/LTE) - mysid
* Galaxy Nexus "toroplus" (Sprint CDMA/LTE) - mysidspr
* Nexus S (worldwide version) - soju
* Nexus S (850MHz version) - sojua
* Nexus S (Korea version) - sojuk
* Nexus S 4G - sojus
* For Google Nexus 5, you need the hammerhead kernel: `git clone https://android.googlesource/kernel/msm.git`.  
* 
Once you have the source for the device you want, you will be able to choose which branch (versions of Android) you want.  
**e.g:** 
* For Hammerhead kernel's lollipop release (Nexus 5), `git checkout android-msm-hammerhead-3.4-lollipop-release`  
* For

Everytime you want to get the updates from the upstream development, you can just pull the modifications by using 
`git pull` in the folder where you downloaded the kernel source.

**Build our kernel**  
In your kernel source folder:
`make yourkernelname_defconfig CC=/path/to/toolchain/arm-eabi-4.7/bin/arm-eabi- ARCH=ARM SUBARCH=ARM`.  
`make –j#`
The variable CC stands for Cross Compiling, and ARCH for Architecture (ARM or x86). We just inform the `make` utility to use the tools (gcc, g++, etc.) included in our toolchain `bin` folder instead of the default ones included in `/usr/bin`, so that the build is done for the right architecture (ARM).
**e.g:** If you want the hammerhead kernel (Nexus 5), you will use `make hammerhead_defconfig CC=/path/to/toolchain/arm-eabi-4.7/bin/arm-eabi- ARCH=ARM SUBARCH=ARM`.
If you’re unsure about the kernel names, go check it at [https://android.googlesource.com/kernel](https://android.googlesource.com/kernel).  
This will create a .config file specific for the hammerhead kernel. I won’t go into details about what it is doing exactly, but you can look at the .config file created and figure it out yourself.  

After this, run `make –j#`, where # is the number of cores on your system (if you don't know, just run `make`, but it will take longer to compile).  
If you set up your environment correctly, the build will work.

## Make a boot image
So we downloaded and build our kernel, we have to make a boot image from it. Currently your kernel is this poor little image called zImage-dtb located in arch/arm/boot, but we need to transform it so that our flashing utilities can manipulate it. This is done by creating a boot image, including the kernel but also djflkjdlkgjsldjgldkfjg.  

## Get a factory Android image
## Merge the boot images

## Flashing the custom image
On a real device
For a real device, there are 2 possibilities:
**1. First flash:** If you want to upgrade to a new version of Android and maybe work later on the kernel/modules, you first need to flash the whole thing, which includes boot.img, but also radio.img, cache.img, etc. …

The steps are as follow (they are put together in flash_all.sh script in EasyBoot):
adb start  
`fastboot devices`
`fastboot flash`
`fastboot reboot-bootloader`
`fastboot flash`
`fastboot reboot-bootloader	`

**2. Subsequent flashes:** If you already have the version of Android that you’re going to use on your phone, you only need to flash the kernel. This is the boot.img image that we created in the last step.
e.g. 

**On an emulator**
Running in an emulator is kind of different. While you created your boot.img image, you can’t use it because the emulator cannot simulate hardware. But you can still flash the kernel only, by simply adding an option when running the emulator: –kernel.
So an example would be:




