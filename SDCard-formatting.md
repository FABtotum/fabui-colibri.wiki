# General
To be able to use the new FABUI system you need to use an SDCard that is at least **4GB**. The SDCard has to have one partition that is as big as the SDCard and is formatted to **FAT32** filesystem.

### Connect the SD card to your computer
* If your computer has an SD card slot you can insert the SD card directly into the port.
* If you are using a MicroSD card, you will need an adapter to allow it to fit into standard SD card ports.
* If your computer does not have an SD card port built-in, you can use an external USB card reader that plugs into any USB port on your computer

Select your operating system:
* [Windows](https://github.com/FABtotum/fabui-colibri/wiki/SDCard-formatting#windows)
* [Mac](https://github.com/FABtotum/fabui-colibri/wiki/SDCard-formatting#mac)
* [Linux](https://github.com/FABtotum/fabui-colibri/wiki/SDCard-formatting#linux)

# Windows
The standard formatting tools built into Windows are limited, as they only allow partitions up to 32GB to be formatted as FAT32, so to format a 64GB partition as FAT32 you need to use a third-party formatting tool such as [ MiniTool Partition Wizard Free Edition](http://www.minitool.com/partition-manager/partition-wizard-home.html) and [ EaseUS Partition Master Free](http://www.easeus.com/partition-manager/epm-free.html) which are "home user" versions of fully featured partition editor tools, and so not as straightforward to use

### MiniTool Partition Wizard Free Edition
1. Download latest version [here](http://www.minitool.com/partition-manager/partition-wizard-home.html) and install it
2. Connect the sd card to your computer 
3. Launch MiniTool Partition Wizard Free Edition
![mini-tool-partitio-wizard](https://github.com/FABtotum/fabui-colibri/blob/wiki/images/windows/mini_tool_partition_wizard/1.png)
4. Locate your sd card (**Disk 3** in the example) and click on it with right button of the mouse
5. Click on "Delete All partitions" and confirm it by clicking on "Yes"
![mini-tool-partitio-wizard](https://github.com/FABtotum/fabui-colibri/blob/wiki/images/windows/mini_tool_partition_wizard/2.png)
6. Now the sd card is ready to be formatted
![mini-tool-partitio-wizard](https://github.com/FABtotum/fabui-colibri/blob/wiki/images/windows/mini_tool_partition_wizard/3.png)
7. Click with right-click of the mouse in highlighted partition with "Unallocated" label and select "Create"
![mini-tool-partitio-wizard](https://github.com/FABtotum/fabui-colibri/blob/wiki/images/windows/mini_tool_partition_wizard/4.png)
8. Now is time to crate the new partition
 1. Select "**FAT32**" as File System
 2. Insert "**boot**" for the partition label
 3. Leave **0** for "Unallocated space before"
 4. Press ok
![mini-tool-partitio-wizard](https://github.com/FABtotum/fabui-colibri/blob/wiki/images/windows/mini_tool_partition_wizard/5.png)
9. Congratulations!!! Your SDCard is ready to copy the [sdcard_latest.zip](http://update.fabtotum.com/colibri/armhf/images/sdcard_latest.zip) content to it.
![mini-tool-partitio-wizard](https://github.com/FABtotum/fabui-colibri/blob/wiki/images/windows/mini_tool_partition_wizard/6.png)


# Mac

# Linux
