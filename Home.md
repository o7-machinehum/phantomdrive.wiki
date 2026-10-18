<p align="center">
  <img src="https://raw.githubusercontent.com/o7-machinehum/phantomdrive/master/img/Logo_white_big.png" alt="Phantomdrive logo">
</p>

# Getting Started

To ensure the best experience, I suggest following the guide below.

## Installing an SD Card

Phantomdrive doesn't ship with an SD card, so you need to install one yourself. Open the case by gently inserting a flat blade near the USB port and turning it sideways; you should feel a slight pop. Then move the blade around to the back and repeat. Be gentle to avoid damaging the case.

<img width="673" height="373" alt="image" src="https://github.com/user-attachments/assets/240cd226-02b8-4bcb-bff9-a88a5655a9ec" />

The SD card can be inserted normally, and the case should press back together. You need to use an SD card with a capacity of 16 GB or greater.

## Setting the Password

Don't store important data until you've verified your password using the steps below. Use a plain-text editor with caching, autosave, backups and session recovery disabled.

### Windows

1. Plug in Phantomdrive. For first-time setup, choose **Format disk** and check that the capacity is **8 GB**. Select **FAT32**, leave **Quick Format** checked, and click **Start**.

   ![Windows prompt to format the drive](images/windows/1.png)
   ![Format settings for the 8 GB drive](images/windows/2.png)

2. If the drive is missing from File Explorer, search the Start menu for **disk** and open **Create and format hard disk partitions** (**Disk Management**). Right-click Phantomdrive's volume (**8 GB** before unlocking) and choose **Change Drive Letter and Paths > Add**. Select an unused drive letter, such as **E:**, and click **OK**.

   ![Finding Disk Management in the Start menu](images/windows/3.png)
   ![Drive letter settings in Disk Management](images/windows/4.png)

3. Open the drive in File Explorer. Right-click inside it, choose **New > Text Document**, and open the file in Notepad. Type `password:YourPasswordHere`, replacing `YourPasswordHere` with your own strong password, then save the file to the drive. The file can be named anything.

   ![Entering the password in Notepad](images/windows/5.png)

4. Leave the drive plugged in and wait about **30 seconds**. It will reconnect and show the encrypted storage. **On first-time setup only**, format this newly unlocked volume before using it. If it is missing from File Explorer, repeat step 2 for the newly unlocked volume.

5. If Windows asks to scan and fix the drive after unlocking, choose **Continue without scanning**.

   ![Continue without scanning the drive](images/windows/6.png)

### Linux / macOS

1. Plug in Phantomdrive. For first-time setup, format the visible **8 GB** volume; FAT32 is a simple choice. Mount it.
2. Create a plain-text file on that volume containing `password:YourPasswordHere`. Replace `YourPasswordHere` with your own strong password and save the file.
3. Leave the drive plugged in and wait about **30 seconds**. It will reconnect and show the encrypted storage. **On first-time setup only**, format this newly unlocked volume, then mount it.

### Verify your password

1. Save a file containing some known text on the unlocked drive.
2. Safely eject the drive, unplug it, and plug it back in.
3. Repeat the unlocking process (without the drive formatting) and ensure your data is on the encrypted drive.

If you're asked to format the encrypted volume on the second or any later unlock, something went wrong. **Cancel the format prompt**, unplug Phantomdrive, plug it back in, and try unlocking again with the same password.

## Firmware Versions

The most recent firmware version can be [found here](https://github.com/o7-machinehum/phantomdrive/releases) and there's a web flasher [here](https://o7-machinehum.github.io/web-flasher-phantomdrive/)

**Important Note:** Please don't change the firmware without backing up your data.

## Data Recovery / Crypto Strength

If your device is broken or you want to verify that data is actually encrypted on the device, please look at [this section](https://github.com/o7-machinehum/phantomdrive/tree/master/test). Before recovery, you will need two things: your unique device salt and, of course, your password. There are notes explaining how to extract the salt from the device; you may wish to back it up.
