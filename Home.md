# EasyBoot
## How to download, build and boot an Android version to your smartphone.
## How to turn a wireless interface (WLAN) into an Access Point.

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

### 1. Get the Git repository
You will be able to work on the kernel, modify it, build it and flash it, by just launching some shell scripts.  
`git clone https://github.com/ocervell/EasyBoot ` 

### 2. Read the README.md on GitHub
Go to the Git repository on GitHub at the address https://github.com/ocervell/EasyBoot 
Read the README.md in the main folder to get started, **or just follow the easy steps below**.
For a minimal configuration:
- `./configure` in the main folder - run the configuration script. This will install utilities using apt-get, get the Git submodules such as toolchains and Google Android SDK Tools, as well as the hammerhead kernel for Nexus 5.  
- `source init.sh` in the main folder. This will set up the environment.  Please note that you have to run this script on each boot or terminal. Alternatively, to make the environment permanent, copy the content of this file to your `~/.bashrc` file.  

### 3. Play around
Now you can just launch the scripts after configuring the environment according to the README.md in the main folder.  
Read the README in each folder to know how to use the scripts.  

**wireless-config**  
Create Access Points, monitor the interface and activate Power Save Mode using the scripts in wireless-config. You can modify the hostapd default configuration to fit your needs (you can find some information online on how to configure the hostapd configuration file.  

**android**
Build, flash kernels to your Android device, flash a custom recovery to avoid hard-freezing your device. Contains all the tools (Google’s ADB and FASTBOOT, arm-eabi toolchain, image handling tools) as git submodules.

## Part II: The (not-so) hard way
What we are going to do  
* Set up the environment, which means downloading the necessary tools that will allow us to build our kernel.
* Download an up-to-date (and suited to our need) version of an Android kernel.
* Modify and build the kernel.
* Make a new custom image with our modified kernel (a ROM).
* Flash that image in our device, or just try it in Android simulator.

### Set up the environment
**Installing utilities**  
**Installing Java SDK**  
Java SDK is required for some utilities to work properly.  
`sudo apt-get install oracle-jdk-installer-8`  
**Installing Android SDK**  
Android SDK (Software Development Kit) is a set of utilities to flash Android images into our device, but also provides an emulator that acts like a smartphone embedded in your computer.  
**Installing a Toolchain**  
A toolchain is a set of tools that will (in this context) allow us to compile (or build) an Android kernel into an image, that we will flash into our device.  
The difficulty is that Android devices are usually running ARM processors, like most of portable devices today, and your computer is usually running Intel x86 processors. These architectures are different, so we need the toolchain to ensure that our kernel will be compiled for the ARM architecture.  
**Installing booting tools**
So after we build the kernel, we have an image ready. This image must be unpacked to take only what’s interesting: the kernel. We will make a boot.img image which contains the kernel. But that’s not enough to have an Android working. We will need more that this boot.img.  
**Installing flashing tools**
What the hell is flashing ? It is just the process to put your custom Android on your phone. For that, we need some Google tools that you can find here: adb and fastboot.  
**adb:** Communicate by USB with your device and run a daemon server.
**fastboot:** Launch commands to your device (tell him things like: flash this image I just created please).  

### Downloading, building and flashing an Android kernel
**Stay up to date **
We want to ensure that our kernel will stay up-to-date with the upstream development, so it’s recommended to use the revision control program git. Plus all the sources are easily accessible using git.
Head to  …. .  
For each version of Android, there will be multiple sub-versions corresponding to different devices.  
For example, if you want Android Lollipop (5.1), you need to download the one specific to your device.  
To make it easier, Google has different git repositories each corresponding to a family of device. E.g: You have a Nexus 5, so you need https://android.googlesource/kernel/msm.git. You have a Galaxy S3, you need … The complete list is on Google’s developer website: https://google.androidsource.com/kernel 
Once you have the source for the device you want, you will be able to choose which branch (versions of Android) you want.  
`git clone https://android.googlesource/kernel/msm.git`  
Everytime you want to get the updates from the upstream development, you can just pull the modifications by using git pull in the folder where you downloaded the repository.

## Build our kernel
We downloaded a toolchain to do that, remember ? Let’s use it then: you’re going to run the command: make yourkernelname_defconfig. 
e.g: If you want the hammerhead kernel, you will use make hammerhead_defconfig.  
If you’re unsure about the kernel names, go here for a list of kernel names: https://android.googlesource.com/kernel  
This will create a .config file specific for the hammerhead kernel. I won’t go into details about what it is doing exactly, but you can look at the .config file created and figure it out yourself.  

After this, just enter a make –j#, where # is the number of cores you want it to run (enter the number of cores of your system instead of the #).  
If you sourced init_env.sh correctly, the build will probably work. Please respond to this post if anything goes wrong for you with this step.  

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




