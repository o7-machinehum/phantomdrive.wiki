<p align="center">
  <img src="https://raw.githubusercontent.com/o7-machinehum/phantomdrive/master/img/Logo_white_big.png" alt="Phantomdrive logo">
</p>

# Getting Started

These steps are for the most recent firmware, please update, ensure to backup any data before a firmware update.

- Update Firmware [Firmware Releases](https://github.com/o7-machinehum/phantomdrive/releases).
- Web flasher: [Web Flasher](https://o7-machinehum.github.io/web-flasher-phantomdrive/).

## Installing an SD Card

- Use an SD card of **16 GB or greater** (not included).
- Gently twist a flat blade near the USB port to open the case, then repeat at the back. Insert the card and press the case together.

<img width="673" height="373" alt="image" src="https://github.com/user-attachments/assets/240cd226-02b8-4bcb-bff9-a88a5655a9ec" />

- Back up any existing card data before using it in Phantomdrive.

## First-time setup

1. Plug in Phantomdrive and open its volume in your file manager. Phantomdrive automatically formats this volume as FAT32, so it is ready to use.

2. Open a plain-text editor with autosave, backups and recovery disabled. Type the line below, replacing `YourPasswordHere` with your password, and save the file directly on Phantomdrive. Any filename works.

   ```text
   password:YourPasswordHere
   ```

   ![Entering the password in Notepad](images/windows/5.png)

3. Leave Phantomdrive plugged in and wait around 30 seconds. It reconnects with the encrypted storage unlocked and deletes the password file.

4. On first-time setup only, format the newly unlocked storage before using it.

   - **Windows:** Follow [Formatting the unlocked drive on Windows](Windows-Formatting).
   - **macOS:** Open **Disk Utility > View > Show All Devices**, select the newly unlocked Phantomdrive device, and choose **Erase**. Select your preferred filesystem and partition scheme.
   - **Linux:** Use **Disks** or your partition manager to create a partition table and a partition with your preferred filesystem on the newly unlocked device, then mount it.

5. Before adding important data, save a test file. Safely eject, unplug and reconnect Phantomdrive, it it locked again. Repeat steps **1–3** with the same password and check that you can read the test file.

## Unlocking after setup

Repeat steps **1–3** with the same password. Safely eject before unplugging; unplugging locks the drive again.

If asked to format after a later unlock, cancel the prompt, unplug, reconnect and try the same password again.

- If Windows offers to scan and fix the drive after unlocking, choose **Continue without scanning**.

## Data Recovery / Crypto Strength

- See the [recovery and crypto notes](https://github.com/o7-machinehum/phantomdrive/tree/master/test).
- Recovery needs your password and unique device salt. Follow those notes to extract and back up the salt.
