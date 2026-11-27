# Arch Linux ARM installation notes for the MateBook E Go

Test unit: Snapdragon 8cx Gen 3 GK-W7X (`huawei,gaokun3`, BIOS 2.18). You should be comfortable running commands and editing files. Prepare Windows recovery media and a data backup first. If BitLocker is enabled, keep its recovery key separately.

## Choose an installation environment

USB is an option if a board-compatible ARM64 environment boots and provides reliable input and internal NVMe access. We saw I/O errors and an aborted ext4 journal when using a USB root on this unit. An end-to-end USB installation remains unverified.

In the successful installation, **Windows staged the installer loader on the internal SSD's EFI System Partition (ESP)**. Free space was already available after the Windows partitions. **RAM Linux created and formatted the new ext4 root partition.** WSL was used to prepare the installation files.

## Tested workflow

1. **In Windows PowerShell**, run `Get-Disk` and `Get-Partition` to identify the internal SSD by model and capacity, and locate the ESP, Windows and recovery partitions. Record their boundaries so you can check them after installation.
2. Verify the source and signatures of the official Arch Linux ARM AArch64 root filesystem and the board-specific kernel and firmware. Build an initramfs using matching modules and check the board DTB and NVMe drivers. The NVMe drivers are required for the first boot from internal storage.
3. Back up the ESP and stage the ARM64 EFI loader containing the kernel, DTB and installer initramfs in a Linux-specific directory. The Windows loader was preserved and the installer was selected for the next boot only.
4. **In the RAM Linux console**, use the commands below to identify the RAM root and target NVMe. The installer rechecked the existing partition boundaries and free space, formatted only the new partition as ext4, extracted the root filesystem, and updated `fstab` and the Linux EFI loader. The installer was made for the recorded disk. This draft does not include a reusable installer.

~~~sh
findmnt -no SOURCE,FSTYPE /
lsblk -o NAME,MODEL,SIZE,FSTYPE,PARTUUID,MOUNTPOINTS
~~~

## First boot and recovery

In installed Linux, use `findmnt -no SOURCE,FSTYPE,OPTIONS /` to verify the new ext4 root is mounted read/write and `uname -r` to check the running kernel. Boot Windows once to verify the recovery route. Before changing the permanent menu, identify the EFI loader that actually ran and its ESP, and back up the existing files and entries. Firmware labels sometimes differed from the loader in use.
