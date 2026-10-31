# Formatting the unlocked drive on Windows

Do this **once, after unlocking**, when setting up new encrypted storage. If you already have encrypted data, cancel formatting prompts and retry unlocking with the original password.

1. Wait for Phantomdrive to reconnect after saving your password file.

   ![Windows prompt to format the newly unlocked drive](images/windows/1.png)

2. Search the Start menu for **Create and format hard disk partitions** and open **Disk Management**.

   ![Finding Disk Management in the Start menu](images/windows/3.png)

3. Identify the newly unlocked Phantomdrive by its capacity: **the SD card's capacity minus 8 GiB**. Select this disk and initialize it if prompted.
4. Right-click its **Unallocated** space and select **New Simple Volume**.
5. Use the available space, assign a drive letter, select your preferred filesystem, then finish the wizard.

   ![Example Windows format dialog](images/windows/2.png)

   The screenshot shows an 8 GB FAT32 example. Use your unlocked storage's capacity and your preferred filesystem.

6. If the volume is missing from File Explorer, right-click it in Disk Management and choose **Change Drive Letter and Paths > Add**.

   ![Assigning a drive letter in Disk Management](images/windows/4.png)

7. Open the drive in File Explorer, then return to [first-time setup](Home#first-time-setup), step 5, to verify your password.

If Windows offers to scan and fix the drive after unlocking, choose **Continue without scanning**.

![Continue without scanning the drive](images/windows/6.png)
