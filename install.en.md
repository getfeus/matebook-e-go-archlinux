# Arch Linux ARM installation notes for the MateBook E Go

[Post-install hardware checks and patches](hardware.en.md)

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
## When USB installation media is unreliable

Enumeration alone does not establish that a USB root filesystem is stable. On this unit, USB-root testing produced I/O errors and an aborted ext4 journal. We instead started a RAM installer from the internal SSD's EFI system partition (ESP). The installer also carried its target rootfs in RAM, so installation required neither USB storage nor Wi-Fi. WSL was used to prepare the image. The GPT changes were made from the MateBook's RAM console.

- Record the internal NVMe model and capacity, existing partition start positions, sizes and GUIDs, and the unallocated extent. Recheck them in the installer before writing and confirm the existing partitions are unmounted.
- When generating the target initramfs in WSL, we omitted host-specific `autodetect`, selected the target kernel release explicitly, and checked for `nvme` and `nvme-core` using `lsinitcpio <image path>`.
- Our installer separated read-only preflight from installation. Afterward we compared the original GPT boundaries and GUIDs, and Windows EFI hashes. This repository documents the procedure. The original installer encoded one disk layout and is not distributed here.

## Boot and recovery checks

~~~sh
findmnt -no SOURCE,FSTYPE,OPTIONS /
uname -r
sudo bootctl status
sudo efibootmgr -v
~~~

The first two commands identify the root actually in use and the running kernel. The last two let you compare the running loader and selected/default entries with firmware `BootCurrent`, `BootOrder`, and `BootNext`. If the ESP is usually unmounted, `bootctl` may not list its files. Identify the ESP by its GPT PARTUUID before inspecting it read-only.

On this unit, a Linux entry sometimes disappeared from firmware after reboot while its EFI file remained. We also observed systemd-boot running under a firmware label that said Windows Boot Manager. Compare the loader-reported partition and image path with the actual ESP entries before using any `Boot####` number.

Give each candidate its own kernel release and module directory. Keep its kernel, initramfs and DTB together. Select it for one boot, compare the selected entry with `uname -r`, and check the panel, touch, network and key devices before promoting it. Check boot-menu references and backup hashes before removing an old EFI payload.

## Post-install hardware checks

1. **NVMe and console** — Confirm the ext4 root is mounted `rw`, write a small file in your home directory, run `sync`, and read it back. We also verified Windows boot before moving on to GNOME.
2. **Internal display and input** — Check rotation and touch coordinates together. Test the GDM greeter and the logged-in desktop separately when attaching an external monitor since each stores its own display layout.
3. **USB-C and external video** — With the charger connected, test both orientations of the right-side HDMI adapter. Record first attach, same-orientation reattach, and detach separately. Check Type-C detection, EDID, and actual video, then verify that EDID clears on detach. We observed a first attach with no signal followed by working video on reattach in the same orientation.
4. **Special keys** — Record input events and desktop actions separately. In our observations the Assistant and Manager keys produced distinct events without a default desktop action. The Wi-Fi and airplane-mode event paths require separate verification.
5. **Suspend** — Check the selected mode with `cat /sys/power/mem_sleep`. Compare `cat /proc/sys/kernel/random/boot_id` and `journalctl -k -b` before and after sleep. A greeter can also appear after a fresh boot. Our local kernel resumed in the same boot with a particular cluster power state restricted during s2idle. Check that Wi-Fi reconnects after resume as well.
