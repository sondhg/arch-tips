**Purpose:** This is some important guides on installing, configuring, and troubleshooting Arch Linux.

> Gemini chat that covers a lot of troubleshooting for problems I faced: https://gemini.google.com/share/534dae7c4946

- [1. Replacing EFI system partition (ESP) with a larger one](#1-replacing-efi-system-partition-esp-with-a-larger-one)
  - [1.1. QUESTION](#11-question)
  - [1.2. ANSWER](#12-answer)
    - [1.2.1. Step 1: Free Up Space in Windows](#121-step-1-free-up-space-in-windows)
    - [1.2.2. Step 2: Back Up the Old ESP](#122-step-2-back-up-the-old-esp)
    - [1.2.3. Step 3: Get Partition IDs](#123-step-3-get-partition-ids)
    - [1.2.4. Step 4: Delete the Old Partition](#124-step-4-delete-the-old-partition)
    - [1.2.5. Step 5: Create the New 4GB Partition](#125-step-5-create-the-new-4gb-partition)
    - [1.2.6. Step 6: Reread the Partition Table](#126-step-6-reread-the-partition-table)
    - [1.2.7. Step 7: Confirm the New Partition](#127-step-7-confirm-the-new-partition)
    - [1.2.8. Step 8: Format the New Partition](#128-step-8-format-the-new-partition)
    - [1.2.9. Step 9: Restore the Backup](#129-step-9-restore-the-backup)
    - [1.2.10. Step 10: Reboot](#1210-step-10-reboot)
- [2. Can't boot into Arch Linux because a Windows update corrupted the bootloader](#2-cant-boot-into-arch-linux-because-a-windows-update-corrupted-the-bootloader)
  - [2.1. QUESTION](#21-question)
  - [2.2. ANSWER](#22-answer)
    - [2.2.1. Step 1: Find Your Arch Partition (from GRUB Rescue)](#221-step-1-find-your-arch-partition-from-grub-rescue)
    - [2.2.2. Step 2: Manually Load GRUB and Boot into Arch](#222-step-2-manually-load-grub-and-boot-into-arch)
    - [2.2.3. Step 3: Permanently Reinstall GRUB (Inside Arch)](#223-step-3-permanently-reinstall-grub-inside-arch)

# 1. Replacing EFI system partition (ESP) with a larger one

Official Arch Wiki guide: https://wiki.archlinux.org/title/EFI_system_partition#Replace_the_partition_with_a_larger_one

## 1.1. QUESTION

Safely replace 100MB EFI system partition (ESP) with a 4GB one, so I don't need to create an extra ESP on the same disk (not recommended by Arch Wiki).

## 1.2. ANSWER

### 1.2.1. Step 1: Free Up Space in Windows

Assuming right now, the only OS on your disk is Windows 11, and you have a single large partition (C:) that takes up most of the disk space.

1.  Boot into Windows 11.
2.  Once you are on your Windows desktop, press `Win + R` to open the "Run" dialog.
3.  Type `diskmgmt.msc` and press Enter. This will open "Disk Management" as an Administrator.
4.  In the graphical view, find your large `(C:)` partition. This corresponds to your `472.1G` `/dev/nvme0n1p3` partition.
5.  Right-click on the `(C:)` partition and select **Shrink Volume...**.
6.  A new window will pop up. In the field that says "Enter the amount of space to shrink in MB:", type **`4096`**.
7.  Click the **Shrink** button.

When it is finished, you should see a new "4.00 GB Unallocated" space on your disk, likely positioned between your `(C:)` partition and your "Windows recovery environment" partition.

Once you have done this and can see the 4GB unallocated space, **reboot your computer and boot from your Arch Linux installer USB**

When you are back at the `root@archiso ~ #` prompt, please let me know, we will proceed to Step 2 (Backing up and replacing the partition).

Great. You should now be booted back into the Arch Linux installer, and you have 4GB of unallocated space on your drive.

Let's proceed with the wiki guide.

---

### 1.2.2. Step 2: Back Up the Old ESP

First, we need to copy all the files from your existing 100MB EFI partition (`/dev/nvme0n1p1`) to a temporary backup location.

1.  Create a directory to mount the partition:
    ```bash
    mkdir /esp
    ```
2.  Mount your **old 100MB ESP** to this directory:
    ```bash
    mount /dev/nvme0n1p1 /esp
    ```
3.  Copy all the contents to a backup folder:
    ```bash
    cp -a /esp /esp_backup
    ```
4.  Unmount the partition:
    ```bash
    umount /esp
    ```

In this context, `esp` is just a temporary placeholder directory. My instructions to run `mkdir /esp` and `mount /dev/nvme0n1p1 /esp` are a direct and safe way to follow that specific example. The name `/esp` is temporary and will be gone when you reboot.

---

### 1.2.3. Step 3: Get Partition IDs

This is a **critical step**. We need the `UUID` and `PARTUUID` of your old ESP so we can assign them to the new one.

Run this command:

```bash
blkid /dev/nvme0n1p1
```

**My response**: Output of that command is `/dev/nvme0n1p1: UUID="86E2-AF0E" BLOCK_SIZE="512" TYPE="vfat" PARTLABEL="Basic data partition" PARTUUID="57842692-9862-4482-9197-1cb22423bea3"`

Thank you. We have the IDs we need:

- `UUID` = `86E2-AF0E`
- `PARTUUID` = `57842692-9862-4482-9197-1cb22423bea3`
- Also a good idea to reuse the same `PARTLABEL` = `Basic data partition`

---

### 1.2.4. Step 4: Delete the Old Partition

Now we will delete the old 100MB partition (`/dev/nvme0n1p1`).

Run this command:

```bash
sgdisk --delete=1 /dev/nvme0n1
```

_(This targets partition number **1** on device `/dev/nvme0n1`)_.

---

### 1.2.5. Step 5: Create the New 4GB Partition

Next, we will create the new 4GB partition in the unallocated space you made. This command will automatically find that 4GB space and create the new partition there.

**Crucially, it re-uses your old `PARTUUID`** so that Windows can still find it.

Copy and run this entire command:

```bash
sgdisk --align-end --largest-new=0 --typecode=0:ef00 --change-name=0:'Basic data partition' --partition-guid=0:57842692-9862-4482-9197-1cb22423bea3 /dev/nvme0n1
```

---

### 1.2.6. Step 6: Reread the Partition Table

Now, tell the kernel to update its view of the disk:

```bash
partprobe /dev/nvme0n1
```

---

### 1.2.7. Step 7: Confirm the New Partition

This is a **critical verification step**. We need to see the new partition table and find out the new partition's number (it will likely still be `/dev/nvme0n1p1`, but we must be sure).

Please run this command and **paste the full output**:

```bash
fdisk -l /dev/nvme0n1
```

The output will show us the new 4G partition and its "Device" name. We need this name for the _next_ step (formatting).

**My response**:
![alt text](image.png)
\
Excellent. The output confirms the operation was successful.

- Your new **4G EFI System** partition was created.
- Critically, it has re-used the device name **`/dev/nvme0n1p1`**.
- The warning "Partition table entries are not in disk order" is normal and expected.

We can now proceed to the final steps from the guide.

---

### 1.2.8. Step 8: Format the New Partition

We will format the new partition (`/dev/nvme0n1p1`) as FAT32. We will also re-use your old `UUID` to ensure Windows recognizes it.

- Your old `UUID` was `86E2-AF0E`.
- The `mkfs.fat` command requires the `UUID` _without_ the dash, so we will use `86E2AF0E`.

Run this command to format the partition:

```bash
mkfs.fat -F 32 -i 86E2AF0E /dev/nvme0n1p1
```

---

### 1.2.9. Step 9: Restore the Backup

Finally, let's mount the new 4G partition and copy your original Windows boot files back into it.

1.  Mount the newly formatted partition (we can re-use the `/esp` directory you made earlier):

    ```bash
    mount /dev/nvme0n1p1 /esp
    ```

2.  Copy the backup contents back. (Note the `/.` at the end of `/esp_backup/.` - this is important to copy the _contents_ of the folder, not the folder itself).

    ```bash
    cp -a /esp_backup/. /esp/
    ```

3.  Optional: Unmount the partition

    ```bash
    umount /esp
    ```

---

### 1.2.10. Step 10: Reboot

Now that everything is done, you can verify everything is correct by rebooting your system.

1. Shutdown

   ```bash
   shutdown now
   ```

2. Remove the Arch Linux USB drive.
3. Turn on your computer.

That's it\! You have successfully replaced your 100MB ESP with a 4GB one, following the Arch Wiki guide. Your Windows boot files are restored, and you are now ready to proceed with your Arch Linux installation.

Your new 4GB ESP is at `/dev/nvme0n1p1`. When you get to the partitioning step of the Arch install, you will:

1.  Create your Arch partitions (root `/`, `/home`, etc.) in the remaining unallocated space.
2.  Mount this partition (`/dev/nvme0n1p1`) to your chosen location (e.g., `/boot` or `/efi`).

# 2. Can't boot into Arch Linux because a Windows update corrupted the bootloader

## 2.1. QUESTION

I have Arch Linux and Windows dual boot. After a Windows update, I cannot boot into Arch Linux; the system goes straight to the GRUB Rescue screen. I do not have a USB available now. I can press F12 to enter the BIOS and boot into Windows by selecting the Windows Boot Manager, but whenever I power on the laptop it goes to the GRUB Rescue (grub_uefi) screen. The screen shows: `error: fs/fshelp.c:find_file:260: file '/boot/grub/x86_64-efi/normal.mod' not found. Entering rescue mode...`. How can I fix this?

## 2.2. ANSWER

This is a classic problem. A Windows update has likely rewritten the UEFI boot order, making your GRUB bootloader the default. However, the update may have also corrupted or changed the pointer to your GRUB files, which is why you're getting the `normal.mod not found` error.

Since you can boot into Windows and don't have a USB, our only option is to fix this from the `grub rescue>` prompt itself. We will manually boot into Arch, and from there, we will reinstall GRUB to fix it permanently.

Here are the steps.

---

### 2.2.1. Step 1: Find Your Arch Partition (from GRUB Rescue)

At the `grub rescue>` prompt, GRUB can't find its files. We need to help it.

1.  List all your partitions by typing:

    ```
    ls
    ```

    You will see an output like:
    `(hd0) (hd0,gpt1) (hd0,gpt2) (hd0,gpt3) (hd0,gpt4) (hd0,gpt5)`
    (You may have more or fewer `gpt` entries).

2.  Based on our previous conversation, we know:

    - `(hd0,gpt1)` is your 4GB EFI System Partition (ESP).
    - `(hd0,gpt2)` is your Microsoft Reserved.
    - `(hd0,gpt3)` is your Windows C: drive.
    - `(hd0,gpt4)` is your Windows Recovery.
    - Therefore, your Arch Linux partition (your root `/`) will be a new one, likely **`(hd0,gpt5)`**.

3.  Let's confirm this. We need to find the partition that has your `/boot/grub` directory on it. Type:

    ```
    ls (hd0,gpt5)/boot/grub/
    ```

    (If `gpt5` gives an error, try `gpt6`, etc., until you find the right one).

    If this is the correct partition, you will see a long list of files, including `normal.mod`, `grub.cfg`, and a folder named `x86_64-efi`. This confirms `(hd0,gpt5)` is your Arch partition.

---

### 2.2.2. Step 2: Manually Load GRUB and Boot into Arch

Now that we've found the files, we tell GRUB where they are.

1.  Set the `prefix` variable to point to your GRUB directory (replace `gpt5` if yours was different):

    ```
    set prefix=(hd0,gpt5)/boot/grub
    ```

2.  Set the `root` variable:

    ```
    set root=(hd0,gpt5)
    ```

3.  Load the `normal` module (the one that was "not found"):

    ```
    insmod normal
    ```

4.  Run the `normal` module. This will load your full, graphical GRUB menu:

    ```
    normal
    ```

At this point, your familiar GRUB menu should appear. **Select "Arch Linux"** and boot into your system.

---

### 2.2.3. Step 3: Permanently Reinstall GRUB (Inside Arch)

You are now booted into Arch, but the fix is temporary. If you reboot, you'll be back at the rescue prompt. We need to reinstall GRUB permanently.

1.  Open a terminal.

2.  First, we need to know where your 4GB EFI partition is mounted. It is almost certainly mounted at either `/boot` or `/efi`. Run `lsblk -f` to check.

3.  Let's say the output shows your ESP is mounted at `/efi`.

    ```shell
    sudo grub-install --target=x86_64-efi --efi-directory=/efi --bootloader-id=grub_uefi --recheck
    ```

4.  Finally, regenerate the GRUB config file:

    ```shell
    sudo grub-mkconfig -o /boot/grub/grub.cfg
    ```

This will create a new, clean boot entry in your laptop's UEFI called "grub_uefi". It will be set as the default, and it will point correctly to all your files.

When you reboot, your system should now boot to the GRUB menu correctly.
