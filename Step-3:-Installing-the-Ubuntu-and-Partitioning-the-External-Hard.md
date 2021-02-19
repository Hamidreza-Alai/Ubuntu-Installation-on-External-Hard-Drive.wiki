# Installing the Ubuntu and Partitioning the External Hard

* One can follow the steps provided in the link below to install Ubuntu on the external hard while doing some additional steps:
https://ubuntu.com/tutorials/install-ubuntu-desktop#1-overview`

* As we are not installing Ubuntu on an internal hard disk, the partitioning of the hard should be done manually. This is related to the step ["Allocate Drive"](https://ubuntu.com/tutorials/install-ubuntu-desktop#6-allocate-drive-space) on the "Installation Type" tab. Choose the "Something Else" option to do the partitioning manually.

* Click this [link](https://help.ubuntu.com/community/DiskSpace) to get information about the required partitions for Ubuntu installation. The required spaces are different for non-GPT (e.g. MBR) and GPT type disks. One can format the external SSD hard with the type of MBR to avoid creating an extra partition on the disk. In what follows, the installation steps for a non-GPT hard are provided.

* To check if the hard is GPT or not in Windows 10, search and open the "computer management" app in your system. You can see all of the disks connected to your system and the detailed partitions in the lower tab. Right-click on the disk you want to check and choose properties. Check the volume tab and search for the partition style. You can format a disk to change the partition style into MBR, _**but be sure that you are formatting the correct disk and also prepare a back-up of your information to avoid losing data**_.

* The following steps are followed after choosing the "Something Else" option (for a non-GPT hard):

   0. _**Important Note:**_ If you already have multiple operating systems (e.g. another Ubuntu), you should do additional steps to the following ones to avoid conflicts of the partitions during the Ubuntu installation. These steps are not included here. 

   1. _**Find the Correct Space:**_ One can find the correct free space by checking the sizes or the names. The name of the first hard disk detected would be "sda", which is usually the main OS disk and should not be used for installation (unless you want to remove the other OS and replace Ubuntu). The second disk would be recognized as "sdb" and so on. If you have multiple disk spaces, the last one is possibly the external hard ("sdb", "sdc", or "sdd") and one can also check this by watching for the sizes. The device name would appear in the bottom part of the window after choosing.
   2. _**Create a Swap Partition:**_ This space would be used to store some processes when the RAM is low or when hibernating (requiring to save the Processes of RAM in hard). You can choose different sizes based on your system RAM and other factors. Some people suggest assigning the same size of the RAM for the Swap partition for hibernating, and some suggest for higher or lower sizes. As we have enough space for our purpose, the Swap partition size was chosen to be twice the size of the RAM (32 GB), to safely avoid any sort of crashes or problems. Choose the type of partition to be "Logical", and the location as "beginning of this space". This would help your system to find this space faster. In the "use as:" part select "swap area" and Click OK.
   3. _**Create the Primary Root Partition:**_ In this tutorial, the home partition was not separated from the root space. To create the primary space, use the full remaining empty size of your hard. Choose the type of partition to be "Primary", and the location as the "End of this space". In the "use as:" part select "Ext4journaling file system" and change the mount point to "\\". Click OK to proceed.
   4. _**Continue the Installation:**_ Select the correct space to install Ubuntu and continue the steps provided in the aforementioned link above.

[Previous Page](https://github.com/Hamidreza-Alai/Ubuntu-Installation-on-External-Hard-Drive/wiki/Step-2:-Creating-a-Bootable-USB-Stick-on-Windows) 

[Next Page](https://github.com/Hamidreza-Alai/Ubuntu-Installation-on-External-Hard-Drive/wiki/Step-3:-Installing-the-Ubuntu-and-Partitioning-the-External-Hard)