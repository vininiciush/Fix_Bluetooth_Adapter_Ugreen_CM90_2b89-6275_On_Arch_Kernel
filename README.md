# Fix_Bluetooth_Adapter_Ugreen_CM90_2b89-6275_On_Arch_Kernel
A dkms module to include "2b89:6275" ID on btusb, tested on kernel 6.17.8-arch1-1

# Running instructions for kernel "6.17.8-arch1-1" it should work in others kernel versions
- clone this repo "git clone https://github.com/vininiciush/Fix_Bluetooth_Adapter_Ugreen_CM90_2b89-6275_On_Arch_Kernel.git"
- install packages dkms and linux-headers "sudo pacman -S dkms linux-headers"
- create new directory "btusb-custom-1.0" in "/usr/src" "mkdir /usr/src/btusb-custom-1.0/"
- copy all files in this repo to the new directory 
- build dkms module "sudo dkms build btusb-custom/1.0" 
- install dkms module "sudo dkms install btusb-custom/1.0"
- reboot your system

# Instructions for another kernel version (if the above solution do not work)
- clone the repo for your kernel version
- create new directory "btusb-custom-1.0" in "/usr/src" "mkdir /usr/src/btusb-custom-1.0/"
- copy the files btbcm.h btintel.h btmtk.h btrtl.h btusb.c from the "/drivers/bluetooth" from your kernel version repo to new directory
- copy the files "Makefile" and "dkms.conf" from this repo to the new directory
- open the file "btusb.c" and add this new line "{ USB_DEVICE(0x2b89, 0x6275), .driver_info = BTUSB_REALTEK | BTUSB_WIDEBAND_SPEECH}," with others "BTUSB_REALTEK" devices 
- build dkms module "sudo dkms build btusb-custom/1.0" 
- install dkms module "sudo dkms install btusb-custom/1.0"
- reboot your system
