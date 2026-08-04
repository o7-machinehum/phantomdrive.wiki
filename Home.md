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

I'll now show you how to set and verify the password. Don't use Phantomdrive for important data until you've verified that your password is correct.

1. Insert Phantomdrive. You should see an 8 GB drive.
2. Format it using your preferred filesystem. I use FAT32, but ext4 should work fine as well.
3. Mount the disk and open a text file. **Important Note:** If your text editor uses file caching, disable this feature.
4. In this file, type "password:YourPasswordHere" and choose a good password.
5. Save the file. You need to wait around 30 seconds for the key to be derived, so be patient.
6. You should now see the remainder of your disk. You need to format this section as well. Everything is now being encrypted and decrypted in place.

You don't have to follow these next steps, but I suggest that you do.

7. Create a file containing some known text on your newly unlocked device (right after step 6)
8. Remove the drive, insert it again, and repeat steps 3 through 6. Ensure that your text file contains the text you wrote.

You have now verified that your password is working and that you didn't make a typo when you first set it.

## Firmware Versions

The most recent firmware version can be [found here](https://github.com/o7-machinehum/phantomdrive/releases). At the time of writing, all shipped devices are running "v1.2 phantomdrive_xts_100k.elf".

Reading the release notes will help you decide whether you want to change the firmware. **Important Note:** Please don't change the firmware without backing up your data.

## Data Recovery / Crypto Strength

If your device is broken or you want to verify that data is actually encrypted on the device, please look at [this section](https://github.com/o7-machinehum/phantomdrive/tree/master/test). Before recovery, you will need two things: your unique device salt and, of course, your password. There are notes explaining how to extract the salt from the device; you may wish to back it up.