---
layout: default
title: "RK3588 Board: From Locked Android to Fully Working Ubuntu 22.04"
---

# RK3588 Board: From Locked Android to Fully Working Ubuntu 22.04

This guide documents how we replaced the locked Android system on a BCM AR3588RK board (Rockchip RK3588) with Ubuntu 22.04, then worked through each piece of hardware until the board was fully usable: both Ethernet ports, the M.2 NVMe slot at full PCIe Gen3 x4 speed, the Mali GPU, the NPU, and updates that don't break booting.

It is written as a record of what we tried, what failed and why, and what finally worked, with the commands we used. If you have the same board or a close relative of it, it should save you a lot of trial and error.

Example configuration files are in the [`configs/`](configs/) folder.

## Contents

- [The board](#the-board)
- [Warnings and disclaimer](#warnings-and-disclaimer)
- [Prerequisites and tools](#prerequisites-and-tools)
- [How the board boots](#how-the-board-boots)
- [Phase 1: Identify the board and back up the eMMC](#phase-1-identify-the-board-and-back-up-the-emmc)
- [Phase 2: The SD card route (failed)](#phase-2-the-sd-card-route-failed)
- [Phase 3: Ubuntu 24.04 on the eMMC (failed)](#phase-3-ubuntu-2404-on-the-emmc-failed)
- [Phase 4: Ubuntu 22.04 with the board's own device tree (worked)](#phase-4-ubuntu-2204-with-the-boards-own-device-tree-worked)
- [Phase 5: Getting on the network](#phase-5-getting-on-the-network)
- [Phase 6: Fixing the built-in Ethernet port](#phase-6-fixing-the-built-in-ethernet-port)
- [Phase 7: GPU and NPU](#phase-7-gpu-and-npu)
- [Phase 8: The M.2 NVMe slot](#phase-8-the-m2-nvme-slot)
- [Phase 9: Safe updates](#phase-9-safe-updates)
- [Troubleshooting and lessons learned](#troubleshooting-and-lessons-learned)
- [Recovery: restoring over MaskROM](#recovery-restoring-over-maskrom)
- [Current status](#current-status)
- [Next steps](#next-steps)
- [Future work: kernel and bootloader updates](#future-work-kernel-and-bootloader-updates)
- [Ubuntu 26.04 LTS on the mainline 7.0 kernel: it works (Jan 1, 2027)](#ubuntu-2604-lts-on-the-mainline-70-kernel-it-works-jan-1-2027)
- [Example files](#example-files)

## The board

| Item | Details |
| --- | --- |
| Board | BCM AR3588RK (`rk3588_bcm`) |
| SoC | Rockchip RK3588, 8 CPU cores |
| Device tree model | `Rockchip RK3588 EVB4 LP4 V10 Board`, compatible `rockchip,rk3588-evb4-lp4-v10` |
| RAM | 8 GB (Linux reports 7.7 GiB) |
| Storage | Samsung eMMC, 32 GB (61,071,360 sectors of 512 bytes, 31,268,536,320 bytes) |
| Original OS | Locked Android on Rockchip kernel 5.10.160. It did not accept USB keyboards or mice. |
| MaskROM USB ID | `2207:350b` |
| Ethernet | Built-in RK3588 GMAC1 with a Realtek RTL8211F PHY (`eth0`), plus an add-on Realtek RTL8111 PCIe card (`enP2p33s0`) |
| M.2 NVMe slot | PCIe 3.0 x4 controller `pcie@fe150000` |
| M.2 Wi-Fi slot | PCIe 2.0 x1 controller `fe190000`, with its own 3.3 V supply `vcc3v3_pcie20_wifi`. Android was set up for an RTL8852BE. |
| Display | DisplayPort and eDP outputs. Both HDMI controllers are disabled in the board's device tree. The console currently shows on eDP-1. |
| GPU | Mali-G610 |
| NPU | RK3588 NPU, 6 TOPS |
| Power | The adapter used is rated up to 120 W |

## Warnings and disclaimer

- **Only do this on hardware you own or are authorized to modify.**
- **Back up the whole eMMC first.** Writing Linux to the eMMC replaces Android completely. With a full backup you can always go back (see [Recovery](#recovery-restoring-over-maskrom)).
- **There is a bricking risk.** A bad bootloader or boot entry can leave the board unable to boot. On this board the U-Boot menu does not show on the monitor, so you cannot pick a fallback entry with a keyboard. The way back is MaskROM over USB, which is why the full backup matters.
- **Use a cold power cycle when testing storage or boot changes.** The NVMe slot has no power switch the kernel can control, so a warm reboot does not reset the drive. Shut down, unplug the power for several seconds, and plug it back in.
- **Double-check device names before writing anything.** On the PC, `dd` to the wrong disk will destroy data.
- Results here are specific to this board, this Ubuntu image and these drives. Similar boards may behave differently.

## Prerequisites and tools

**Hardware**

- The RK3588 board and its power supply
- A Linux PC (we used Ubuntu). The Rockchip tools worked more reliably there than on Windows.
- A USB data cable from the PC to the board's USB OTG port
- A DisplayPort monitor and a USB keyboard for the board's console
- An Ethernet cable
- Optional but recommended: a 3.3 V USB-to-TTL serial adapter (CP2102 or CH340) for the board's UART header, at 1500000 baud. We did not need one in the end, but it shows exactly where a boot stops.
- An NVMe drive for the M.2 slot (see [Phase 8](#phase-8-the-m2-nvme-slot) for why the drive choice mattered)

**Software on the PC**

- `rkdeveloptool` 1.32 (Rockchip's open-source command line tool)
- An RK3588 loader for MaskROM: `rk3588_spl_loader_v1.15.113.bin`
- Device tree tools: `device-tree-compiler` (`dtc`, which also provides `fdtoverlay`)
- Tools to unpack an Android boot image, to get the board's own device tree

Build dependencies for `rkdeveloptool`:

```bash
sudo apt-get install -y g++ make libusb-1.0-0-dev libudev-dev dh-autoreconf pkg-config device-tree-compiler
```

**USB access without sudo.** This udev rule lets your user talk to the board in MaskROM:

```bash
echo 'SUBSYSTEM=="usb", ATTRS{idVendor}=="2207", ATTRS{idProduct}=="350b", MODE="0666", GROUP="plugdev"' | sudo tee /etc/udev/rules.d/99-rk3588-rockusb.rules
sudo udevadm control --reload-rules
```

Replug the board afterwards so the rule applies.

**Entering MaskROM.** Hold the Recovery or Mode key while connecting the USB cable to the PC. Check that the PC sees it:

```bash
lsusb -d 2207:350b
rkdeveloptool ld
```

Note: after a loader has been pushed, `rkdeveloptool ld` may still print "Maskrom". The reliable check is whether chip and flash info reads (`rci`, `rfi`) work.

## How the board boots

```mermaid
flowchart TD
    A[Power on] --> B[RK3588 boot ROM]
    B -->|valid loader at eMMC sector 64| C[First-stage loader on eMMC]
    B -->|no valid loader on eMMC| D{SD card bootable?}
    D -->|no, on this board| M[MaskROM over USB]
    C --> E[U-Boot on eMMC]
    E --> F[extlinux.conf in /boot/extlinux]
    F --> G[Kernel 5.10.0-1012-rockchip + custom DTB from /boot/dtbs-custom]
    G --> H[Ubuntu 22.04 root on eMMC]
    H --> I[/data on NVMe, mounted with nofail/]
    M -->|rkdeveloptool db loader| R[Read, write or restore eMMC]
```

Key points we learned about this boot chain:

- The boot ROM in the chip cannot be locked. It tries the eMMC first and only looks at the SD card if the eMMC has no valid loader.
- The vendor U-Boot adds its own boot arguments from the device tree `chosen` node (for example `earlycon` and `androidboot.fwver`) to the ones in `extlinux.conf`.
- The U-Boot menu never appeared on our monitor, so a broken default boot entry cannot be fixed from the console. Keep changes safe and keep the MaskROM route ready.

## Phase 1: Identify the board and back up the eMMC

**Goal:** confirm what the board is and save a complete copy of the eMMC before changing anything.

1. Put the board in MaskROM and push the loader into RAM. This does not write anything to storage:

   ```bash
   cd ~/Downloads/rk3588-tools/rkdeveloptool
   sudo ./rkdeveloptool db ~/Downloads/rk3588-tools/rk3588_spl_loader_v1.15.113.bin
   ./rkdeveloptool ld
   ```

2. Read the chip and flash information. These reads only work once the loader is running, which also proves the push worked. The board reported an RK3588 and a Samsung eMMC of 61,071,360 sectors. The unsigned loader was accepted, so secure boot was not blocking us.

   ```bash
   ./rkdeveloptool rci
   ./rkdeveloptool rfi
   ./rkdeveloptool ppt
   ```

3. Back up the full eMMC. We already had a full image, `emmc-full.img`, of exactly 31,268,536,320 bytes (61,071,360 sectors), with a second copy on a server. Check that any backup you have is the full size, not just an Android firmware file. A full read uses `rkdeveloptool rl`:

   ```bash
   ./rkdeveloptool rl 0 61071360 emmc-full.img
   ls -l emmc-full.img   # expect 31268536320 bytes
   ```

**What the Android partition table looked like** (from the backup):

| # | Name | Start sector |
| --- | --- | --- |
| 1 | security | 8192 |
| 2 | uboot | 16384 |
| 3 | trust | 32768 |
| 4 | misc | 40960 |
| 5 | dtbo | 49152 |
| 6 | vbmeta | 57344 |
| 7 | boot | 59392 |
| 8 | recovery | 161792 |
| 9 | backup | 407552 |
| 10 | cache | 1169408 |
| 11 | metadata | 1955840 |
| 12 | baseparameter | 1988608 |
| 13 | super | 1990656 |
| 14 | userdata | 8364032 |

The first-stage loader sits at sector 64, before the first partition.

**An earlier attempt.** A previous attempt had zeroed the start of the Android boot partition (sector 59392) and the recovery header. That stops Android from booting, but the vendor U-Boot still runs, and it did not boot from SD. If you find your board in that state, restoring those sectors from the backup brings Android back.

## Phase 2: The SD card route (failed)

**Goal:** boot Linux from a microSD card so the eMMC and Android stay untouched.

1. We wrote Ubuntu 24.04 Server for the Firefly AIO-3588L (kernel 6.1) to a microSD card:

   ```bash
   sudo umount /dev/sdX?* ; sudo wipefs -a /dev/sdX && sudo dd if=ubuntu-24.04-preinstalled-server-arm64-aio-3588l.img of=/dev/sdX bs=4M conv=fsync status=progress && sync
   ```

   Replace `/dev/sdX` with the card's real device.

2. With the card in the board, LED1 lit up green, which on this board usually means it did not boot. The board did not appear on the network or on USB. The vendor U-Boot stayed in control and did not hand off to the card. It appears to accept only cards in Rockchip's own factory format.

3. Next we blanked the first-stage loader on the eMMC (sectors 64 to 4760, about 2.4 MB) through MaskROM, so the boot ROM would skip the eMMC and try the SD card. The write read back as all zeros, and the rest of the eMMC was untouched.

4. After a power cycle with the card in, the board showed no lights at all. Plugged into the PC, it came up in plain MaskROM by itself. The boot ROM had looked at the SD card and rejected it, even though the card held a valid Rockchip loader in the right place. The likely cause is the SD slot itself, for example its wiring or its power switch, which the Android device tree shows is controlled by a GPIO. The large 238 GB card was a less likely factor.

**Result:** SD boot did not work on this board. We moved on to writing Linux directly to the eMMC.

## Phase 3: Ubuntu 24.04 on the eMMC (failed)

**Goal:** boot Linux from the eMMC, which the board always boots from.

### Attempt 1: Ubuntu 24.04 with the Firefly AIO-3588L device tree

We wrote the Ubuntu 24.04 AIO-3588L image to the eMMC over MaskROM. The green light came on and then went off. The board was not in MaskROM, so the image's bootloader had started, but the monitor stayed black and the board never joined the network. The Ethernet jack showed only its orange light.

### Attempt 2: Ubuntu 24.04 with the EVB4 device tree

The same image includes a device tree for Rockchip's RK3588 EVB4 reference board, which is the design this board's Android identifies as. We changed the boot config to load the EVB4 device tree and wrote the image again. This time LED1 stayed green, and there was still no network.

**Why it failed:** the board's Android runs Rockchip's 5.10 kernel with its own device tree. The 6.1 kernel and the generic device trees did not match how this board wires up power, Ethernet and display. Comparing the device trees showed that the generic one reset the Ethernet chip on the wrong pin, left the SD slot turned off, and sent video to the wrong output.

## Phase 4: Ubuntu 22.04 with the board's own device tree (worked)

**Goal:** use a kernel from the same family as the board's Android, with the board's own device tree.

### What we used

- Joshua Riek's **Ubuntu 22.04 Server image for the AIO-3588L** (`ubuntu-22.04-preinstalled-server-arm64-aio-3588l.img`), kernel `5.10.0-1012-rockchip`, the same Rockchip 5.10 family as Android.
- The board's **own device tree**, taken from the Android boot image in the eMMC backup, with the Android `dtbo` overlay merged in. The overlay only carried reboot-mode settings, and the merged file was identical to the base device tree. We saved it as `rk3588-bcm-ar3588rk.dtb`.

### Preparing the image

1. Verify and unpack the download:

   ```bash
   sha256sum -c ubuntu-22.04-preinstalled-server-arm64-aio-3588l.img.xz.sha256
   xz -dk ubuntu-22.04-preinstalled-server-arm64-aio-3588l.img.xz
   ```

2. Get the board's device tree from the backup. Unpack the Android `boot` partition from `emmc-full.img` with an Android boot image unpacker, then decompile the device tree it contains:

   ```bash
   dtc -I dtb -O dts -o android.dts boot-unpacked/dtb
   grep -m1 model android.dts
   # model = "Rockchip RK3588 EVB4 LP4 V10 Board-> ..."
   ```

   If you want to apply the `dtbo` overlay as well, extract it from the `dtbo` partition and merge it with `fdtoverlay`.

3. Put the device tree into the image and point the boot config at it. The image has two partitions: partition 1 starts at sector 32768 and the root filesystem starts at sector 40960. Mount the root filesystem from the image (for example with `losetup -Pf` and `mount`), copy the DTB to `/lib/firmware/5.10.0-1012-rockchip/device-tree/rockchip/rk3588-bcm-ar3588rk.dtb`, and edit the boot files:

   - In `/boot/extlinux/extlinux.conf`, replace `fdtdir /lib/firmware/5.10.0-1012-rockchip/device-tree/` with `fdt /lib/firmware/5.10.0-1012-rockchip/device-tree/rockchip/rk3588-bcm-ar3588rk.dtb` in each entry, and add `console=ttyFIQ0,1500000` to the `append` line.
   - In `/etc/default/u-boot`, set `U_BOOT_FDT="rockchip/rk3588-bcm-ar3588rk.dtb"` so a later regeneration of the boot config keeps the right device tree.

   The prepared `extlinux.conf` looked like this:

   ```text
   label l0
   	menu label Ubuntu 22.04.5 LTS 5.10.0-1012-rockchip
   	linux /boot/vmlinuz-5.10.0-1012-rockchip
   	initrd /boot/initrd.img-5.10.0-1012-rockchip
   	fdt /lib/firmware/5.10.0-1012-rockchip/device-tree/rockchip/rk3588-bcm-ar3588rk.dtb
   	append root=UUID=<ROOT-UUID> rootwait rw console=ttyS2,1500000 console=ttyFIQ0,1500000 console=tty1 cgroup_enable=cpuset cgroup_memory=1 cgroup_enable=memory
   ```

4. Split the prepared image into two parts so each can be written at its own offset: the head (sectors 0 to 40959, 20 MiB) and the root filesystem (from sector 40960). For example:

   ```bash
   dd if=ubuntu-22.04-prepared.img of=u2204-head.img bs=512 count=40960
   dd if=ubuntu-22.04-prepared.img of=u2204-root-bcm.img bs=512 skip=40960
   ```

### Writing it to the eMMC

Put the board in MaskROM, then:

```bash
./rkdeveloptool db ~/Downloads/rk3588-tools/rk3588_spl_loader_v1.15.113.bin
./rkdeveloptool wl 0 u2204-head.img
./rkdeveloptool wl 40960 u2204-root-bcm.img
```

The write took about 3 minutes. We read the device tree back from the board and confirmed it matched the prepared file.

Then unplug USB, connect Ethernet, plug the monitor into a DisplayPort jack, and power cycle the board. Give the first boot 2 to 3 minutes, because it resizes the filesystem and runs cloud-init.

**Result: it came up.** This was the first time Linux ran on this board. The default login for this image is `ubuntu` / `ubuntu`, and it asks you to set a new password.

## Phase 5: Getting on the network

After the first boot, both network ports showed as down.

- `eth0`, the built-in port, found its RTL8211F PHY but failed to start.
- `enP2p33s0`, the add-on RTL8111 PCIe port, loaded its driver fine and only reported no cable.

We moved the cable to the add-on port and made every wired port use DHCP whenever a cable is plugged in. This also avoids a problem a friend hit with a Debian variant, where the network only worked if the cable was plugged in during initial setup: cloud-init only configures the port it saw on first boot.

```bash
echo 'network: {version: 2, ethernets: {all-wired: {match: {name: "e*"}, dhcp4: true, optional: true}}}' | sudo tee /etc/netplan/99-all-ports.yaml
sudo chmod 600 /etc/netplan/99-all-ports.yaml && sudo netplan apply && ip -br addr
```

The one-line form avoids indentation mistakes when typing on the board's console. If netplan still does not bring the port up, this works as a temporary fallback:

```bash
sudo ip link set enP2p33s0 up && sudo dhclient -v enP2p33s0
```

The board got an address, and we set up SSH key login from the PC:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/rk3588_board
ssh-copy-id -i ~/.ssh/rk3588_board.pub ubuntu@192.168.1.x
```

A `Host rk3588` entry in `~/.ssh/config` then lets you connect with `ssh rk3588`. Because the address comes from DHCP, it can change when you switch ports. A DHCP reservation on your router keeps it stable.

See [`configs/99-all-ports.yaml`](configs/99-all-ports.yaml).

## Phase 6: Fixing the built-in Ethernet port

**Symptom:** `eth0` (GMAC1 with an RTL8211F PHY) failed to start. LED1 also behaved oddly during boot.

**Cause:** the board's device tree puts the `work` LED (LED1), which uses the `heartbeat` trigger, on **GPIO3 PB7**. The Ethernet PHY's reset line, `snps,reset-gpio`, is on the **same pin**. The LED's blinking kept the PHY in reset.

**Fix:** disable the `leds` node in a copy of the device tree. We tested it live first by stopping the LED, and the port came up straight away.

```diff
 	leds {
+		status = "disabled";
 		compatible = "gpio-leds";
```

The change went into a new device tree, `rk3588-bcm-ar3588rk-v2.dtb`, used by a new boot entry, `l0v2`. The previous entry stayed as a fallback.

**Side effect:** LED1 stays off permanently.

**Result:** `eth0` links at 1 Gbps. Later we moved the cable to the built-in port and it worked, so both Ethernet ports are working.

See [`configs/dts-diffs.md`](configs/dts-diffs.md).

## Phase 7: GPU and NPU

### GPU (Mali-G610)

The kernel Mali driver was already present (`/dev/mali0`, kernel driver g18p0). We installed the firmware and the userspace driver from the image's repositories, plus `clinfo`:

```bash
sudo apt-get -y install mali-g610-firmware libmali-g610-x11
sudo apt-get install -y clinfo
clinfo
```

**Result:** OpenCL 3.0 on the Mali-G610, with 4 compute units and access to the full 8 GB of RAM, and a real compute job ran on it. Vulkan is not available with this driver, which only matters for some graphics applications.

### NPU

The RKNPU kernel driver was loaded, version 0.9.6:

```bash
sudo cat /sys/kernel/debug/rknpu/version
```

We installed Rockchip's runtime libraries: `librknnrt.so` 2.3.2, `rknn_server`, and `librkllmrt.so` 1.1.4, plus the Python package `rknn-toolkit-lite2` 2.3.2 for the `ubuntu` user.

```bash
pip3 list --user | grep -i rknn
strings /usr/lib/librknnrt.so | grep "librknnrt version"
```

**Result:** a ResNet18 image classification test ran in about 3.9 ms across all 3 NPU cores.

Note: the RKLLM library logs a warning that the RKNPU driver version is low. It did not stop the NPU test from running, but it is worth keeping in mind for RKLLM language models.

## Phase 8: The M.2 NVMe slot

This took the longest, and the answer turned out to be simpler than it looked.

### Symptoms with the first drive

After an NVMe drive was installed, the board booted very slowly. The drive was a Silicon Motion SM2262/SM2262EN controller. The kernel log showed:

- The PCIe link came up, and the drive was detected (`nvme nvme0: pci function 0000:01:00.0`).
- Admin setup worked, including a `missing or invalid SUBNQN field` message, which is harmless.
- The first real read timed out: `I/O ... timeout, aborting`, then `reset controller`.
- The reset failed too: `Device not ready; aborting reset, CSTS=0x1`.
- The drive was removed: `Removing after probe failure`, `unable to read partition table`.

Linux retried for minutes, which is why booting was so slow.

### What we tried

| Change | Result |
| --- | --- |
| `pcie_aspm=off nvme_core.default_ps_max_latency_us=0` (power saving off) | Boot time dropped at first, but the drive still failed on a cold start |
| Limit the slot to PCIe Gen2 (`max-link-speed = <0x02>` on `pcie@fe150000`) | Link came up at Gen2, but the same timeout and `CSTS=0x1` |
| `pci=nomsi` boot entry (`l0v3`) | Same failure, and it slowed down the onboard Ethernet |

Other observations:

- After a warm reboot the drive did not link at all. The NVMe controller's device tree node has no `vpcie3v3` regulator (`no vpcie3v3 regulator found`), so the slot is not power cycled on reboot and the drive is not reset. **NVMe tests need a cold power cycle.**
- The drive reported a partition table larger than the drive, which hinted it might be in a bad state.
- Research found the same `CSTS=0x1` failure reported by others on RK3588 boards, so it is not unique to this board. The PCIe link trained cleanly with no errors, and the drive answered its setup commands, then locked up on its first real read and ignored resets. That pointed at the drive's own firmware.

### The fix: a different drive

We installed a new M.2 drive, a 240 GB Transcend (SM2262 controller). It passed every read test with no errors, timeouts or resets, read at about 1.2 to 1.3 GB/s at Gen2, and its health report was clean. **The slot, its power and the PCIe link were fine all along. The first drive was bad.**

### Setting up the new drive

The new drive had an NTFS partition on it, which we replaced. We formatted it as ext4 and mounted it at `/data`. Always check the device name before formatting, because formatting erases the drive:

```bash
lsblk -o NAME,SIZE,MODEL,FSTYPE,MOUNTPOINT   # confirm the NVMe device name first
sudo mkfs.ext4 -L data /dev/nvme0n1
sudo mkdir -p /data
sudo mount /data   # uses the /etc/fstab entry below
```

Then we added this line to `/etc/fstab` (see [`configs/fstab.snippet`](configs/fstab.snippet)):

```text
UUID=<DATA-UUID> /data ext4 defaults,noatime,nofail,x-systemd.device-timeout=10s 0 2
```

`nofail` and the short device timeout mean the board still boots normally if the drive is missing or fails.

We also switched the default boot entry back from `l0v3` (`pci=nomsi`) to `l0v2`.

At Gen2, a 1 GB file test wrote at about 570 MB/s and read at about 575 MB/s, with matching data and no errors.

### Back to Gen3

Gen3 was not the cause of the first drive's failure, since it failed the same way at Gen2 and Gen3. We made a Gen3 device tree, `rk3588-bcm-ar3588rk-v3g3.dtb`, which puts `max-link-speed = <0x03>` back on `pcie@fe150000` and keeps the LED fix, and a new default entry, `l0v4`. After a cold start:

```bash
sudo lspci -vv | grep -E "^[0-9a-f:.]+ |LnkSta:"
```

The drive reported `Speed 8GT/s, Width x4`, which is PCIe Gen3 x4.

| Test | Gen2 | Gen3 x4 |
| --- | --- | --- |
| Raw reads | about 1.3 GB/s | about 2.1 GB/s |
| File writes | about 570 MB/s | about 680 MB/s |
| File reads | about 575 MB/s | about 775 MB/s |

Gen3 (`l0v4`) is the default. The boot parameters `pcie_aspm=off nvme_core.default_ps_max_latency_us=0` are kept.

## Phase 9: Safe updates

Most updates are safe. The risk is in the packages that control booting: a kernel or bootloader package can regenerate `/boot/extlinux/extlinux.conf` and wipe the custom entries, or replace device trees.

### 1. Hold the boot-critical packages

```bash
sudo apt-mark hold linux-image-5.10.0-1012-rockchip linux-image-rockchip \
  linux-modules-5.10.0-1012-rockchip linux-modules-extra-5.10.0-1012-rockchip \
  linux-headers-5.10.0-1012-rockchip linux-headers-rockchip linux-rockchip \
  linux-rockchip-headers-5.10.0-1012 rockchip-firmware u-boot-aio-3588l u-boot-menu \
  ubuntu-rockchip-settings ubuntu-rockchip-settings-server
apt-mark showhold
```

### 2. Stop the boot menu from being regenerated

In `/etc/default/u-boot`, set `U_BOOT_UPDATE="false"`. We also set `U_BOOT_FDT` to the custom Gen3 device tree and `U_BOOT_PARAMETERS` to our kernel parameters, and put the same parameters in `/etc/kernel/cmdline`, so even a manual rebuild would come out right. See [`configs/u-boot.default.snippet`](configs/u-boot.default.snippet).

### 3. Keep custom device trees out of package folders

We copied the custom DTBs to `/boot/dtbs-custom/` and pointed every `extlinux.conf` entry there, instead of the kernel package's device tree folder, which a package can overwrite.

```bash
ls -l /boot/dtbs-custom/
# rk3588-bcm-ar3588rk.dtb  rk3588-bcm-ar3588rk-v2.dtb  rk3588-bcm-ar3588rk-v3g3.dtb
```

### 4. Backups to the NVMe

The script `/usr/local/sbin/rk3588-backup` copies the root filesystem to `/data/backup/rootfs` with `rsync`, saves the boot configuration, device trees, `fstab`, netplan, APT settings and package lists in a timestamped `meta-` folder, and saves a read-only copy of the first 32 MiB of the eMMC (partition table and bootloader). It refuses to run if `/data` is not mounted or the filesystems are not the expected ones.

```bash
sudo rk3588-backup
```

An APT hook, `/etc/apt/apt.conf.d/05rk3588-backup`, runs `rk3588-backup --auto` before package changes, at most once every 24 hours. A failed backup never blocks APT. See [`configs/rk3588-backup`](configs/rk3588-backup) and [`configs/05rk3588-backup`](configs/05rk3588-backup).

Note: this backup lives on the NVMe in the same board. Keep the full MaskROM eMMC image on another computer as well.

### 5. Automatic security updates, without reboots

`/etc/apt/apt.conf.d/52rk3588-unattended-upgrades` turns on automatic security updates, blacklists the boot-critical packages, and disables automatic reboots. See [`configs/52rk3588-unattended-upgrades`](configs/52rk3588-unattended-upgrades).

### 6. Dry run, then update

Before upgrading, we simulated it and checked that nothing boot-related would be installed and nothing removed:

```bash
sudo apt update
apt-get -s dist-upgrade | grep -E '^(Remv|Purg) |^Inst (linux-|u-boot|flash-kernel|ubuntu-rockchip-settings)'
sudo apt-get -y -o Dpkg::Options::=--force-confold dist-upgrade
```

**Result:** all 262 updates installed, nothing was removed, and every check afterwards passed. The holds, the boot entries and the custom device trees were unchanged.

After updating, restart with a cold power cycle: `sudo poweroff`, unplug the power for a few seconds, then plug it back in.

## Troubleshooting and lessons learned

| Problem | Cause | Fix |
| --- | --- | --- |
| Board does not boot from SD | Vendor U-Boot ignored the Ubuntu card, and even with the eMMC loader blanked the boot ROM did not boot from SD (likely the slot's wiring or power) | Write Linux directly to the eMMC over MaskROM |
| Ubuntu 24.04 (kernel 6.1) does not boot properly | Kernel and generic device trees do not match this board's wiring | Ubuntu 22.04 with kernel 5.10 and the board's own Android device tree |
| Black screen | The board uses DisplayPort/eDP, and HDMI is disabled in its device tree | Use a DisplayPort monitor, try the other DisplayPort jack |
| Network only works if plugged in at first setup | cloud-init configures only the port seen on first boot | netplan rule matching `e*` |
| Built-in Ethernet fails to start | LED1 heartbeat on GPIO3 PB7, shared with the PHY reset | Disable the `leds` node in the device tree |
| NVMe: timeouts, `CSTS=0x1`, very slow boot | A bad SM2262 drive. ASPM, Gen2 and `pci=nomsi` did not change it | Replace the drive |
| NVMe missing after a warm reboot | The slot has no `vpcie3v3` regulator, so the drive is not reset | Cold power cycle |
| `pci=nomsi` | Did not help the NVMe and slowed the onboard Ethernet | Do not use it |
| U-Boot menu not visible | Menu does not show on the monitor | Only use boot changes that cannot stop the board booting, keep MaskROM recovery ready |
| USB 3 hub reconnects periodically | A Genesys Logic USB 3 hub disconnected and reconnected now and then. | Resolved on Ubuntu 26.04: USB 3 controller quirks (`snps,parkmode-disable-ss-quirk`, `snps,dis-u1-entry-quirk`, `snps,dis-u2-entry-quirk`), a udev rule setting `power/control=on`, and `usbcore.quirks=05e3:0620:k`. 0 drops, stable at 5 Gbps. See [Ubuntu 26.04 LTS on the mainline 7.0 kernel: it works (Jan 1, 2027)](#ubuntu-2604-lts-on-the-mainline-70-kernel-it-works-jan-1-2027) |

Other lessons:

- Change one thing at a time, and put every device tree change in a new DTB with a new boot entry, keeping the old entries.
- Rule out the hardware itself. A lot of time went into NVMe settings when the drive was faulty. Testing a suspect drive in another PC or a USB enclosure early would have saved time.
- Watch the LEDs, but do not rely on them. LED1 behaved differently in each failed boot, and later turned out to share a pin with the Ethernet PHY reset.

## Recovery: restoring over MaskROM

If the board no longer boots, MaskROM still works, because it lives in the chip's boot ROM.

1. Put the board in MaskROM and connect it to the PC.
2. Push the loader:

   ```bash
   ./rkdeveloptool ld
   ./rkdeveloptool db rk3588_spl_loader_v1.15.113.bin
   ```

3. Restore the full Android backup. The full image can be written in parts the same way the Ubuntu image was, for example the head at sector 0 and the rest at a later sector, if a single large write is unreliable:

   ```bash
   ./rkdeveloptool wl 0 emmc-full.img
   ```

   Writing the full 31 GB takes a while over USB. Keep the board powered and connected until it finishes.

4. To undo only the SD card experiment, the first-stage loader area (sectors 64 to 4760) can be written back from the backup instead of the whole image:

   ```bash
   ./rkdeveloptool wl 64 idb-restore-64-4760.bin
   ```

5. Read back and compare before resetting:

   ```bash
   ./rkdeveloptool rl 64 4697 readback.bin   # 4697 sectors = sectors 64 to 4760
   cmp readback.bin idb-restore-64-4760.bin
   ./rkdeveloptool rd
   ```

If Ubuntu boots but its configuration is broken, the backups in `/data/backup` hold the root filesystem, `extlinux.conf`, the custom device trees and the first 32 MiB of the eMMC. If the NVMe is not available, MaskROM can still read and write the eMMC from the PC.

## Current status

| Component | Status |
| --- | --- |
| Ubuntu 22.04.5 on eMMC, kernel 5.10.0-1012-rockchip | Working, default boot entry `l0v4` |
| Display (DisplayPort/eDP) console | Working (console on eDP-1) |
| USB ports and keyboard | Working |
| Built-in Ethernet (`eth0`, RTL8211F) | Working at 1 Gbps, LED1 permanently off |
| Add-on Ethernet (`enP2p33s0`, RTL8111) | Working |
| SSH | Working |
| M.2 NVMe | Working at PCIe Gen3 x4, ext4 mounted at `/data` with `nofail` |
| GPU (Mali-G610) | Working, OpenCL 3.0 |
| NPU | Working, RKNPU 0.9.6, RKNN runtime 2.3.2, RKLLM runtime 1.1.4 |
| Updates | 262 updates applied, boot packages held, automatic security updates on, backups to NVMe |
| M.2 Wi-Fi slot | Not tested, no card installed. Controller reports no link, which is expected with an empty slot. |
| USB 3 hub | Periodic reconnects, resolved on Ubuntu 26.04 (0 drops, stable at 5 Gbps). See [Ubuntu 26.04 LTS on the mainline 7.0 kernel: it works (Jan 1, 2027)](#ubuntu-2604-lts-on-the-mainline-70-kernel-it-works-jan-1-2027) |
| SD card boot | Does not work on this board |
| HDMI | Disabled in the board's device tree |

## Next steps

- Install a Wi-Fi card. The RTL8852BE that Android was set up for is the safest choice. This kernel does not include its driver, so it will need to be added.
- ~~Investigate the USB 3 hub reconnects.~~ Fixed on Ubuntu 26.04, see [Ubuntu 26.04 LTS on the mainline 7.0 kernel: it works (Jan 1, 2027)](#ubuntu-2604-lts-on-the-mainline-70-kernel-it-works-jan-1-2027).
- Try RKLLM language models on the NPU.
- Consider a DHCP reservation on the router so the board keeps the same address.
- Make kernel and bootloader updates safe, and move to a newer kernel. See [Future work](#future-work-kernel-and-bootloader-updates).
- The move to Ubuntu 26.04 LTS is now done. See [Ubuntu 26.04 LTS on the mainline 7.0 kernel: it works (Jan 1, 2027)](#ubuntu-2604-lts-on-the-mainline-70-kernel-it-works-jan-1-2027).

## Future work: kernel and bootloader updates

These are ideas for the next attempt. They are not tested yet on this board, so treat them as a plan, not a recipe.

**Update (Jan 1, 2027):** the move to Ubuntu 26.04 LTS on kernel 7.0 is now done. See [Ubuntu 26.04 LTS on the mainline 7.0 kernel: it works (Jan 1, 2027)](#ubuntu-2604-lts-on-the-mainline-70-kernel-it-works-jan-1-2027).

### Why the kernel and bootloader are held today

The eMMC now runs Joshua Riek's U-Boot 2017.09 (`u-boot-radxa-rk3588`, built Aug 31 2024), the one that came with the Ubuntu 22.04 aio-3588l image, not the U-Boot that came with Android. It reads `extlinux.conf`, but its boot menu does not appear on the display, and it has no automatic fallback. If the default entry fails, the only way back is a MaskROM reflash. A kernel package update could also rewrite the boot menu and drop the custom device tree. For those reasons the kernel, U-Boot and boot-menu packages are held (see [Phase 9](#phase-9-safe-updates)).

### Step 1: A serial console

Almost everything below gets much safer with a serial console, because you can see where a boot stops and pick entries in the U-Boot menu. The RK3588 debug UART runs at 1,500,000 baud with 3.3V logic. Two ways to get one:

- A USB to TTL adapter with an FTDI FT232RL or CP2102N chip, set to 3.3V. The older plain CP2102 is too slow for 1,500,000 baud.
- A Raspberry Pi 5. Connect Pi pin 6 (GND) to board GND, Pi pin 8 (GPIO14, TX) to board RX and Pi pin 10 (GPIO15, RX) to board TX. Do not connect any power pins. Enable the serial hardware (and disable the serial login shell) in `raspi-config`, add `dtparam=uart0=on` to `/boot/firmware/config.txt`, reboot, then run `picocom -b 1500000 /dev/ttyAMA0`. A Pi on the network also lets you watch the console over SSH.

### Step 2: Safe kernel updates with a hook and a fallback entry

The idea is to let kernel packages update without ever switching the default boot entry blindly:

1. A post-install hook in `/etc/kernel/postinst.d/` copies the new kernel and initrd into place, pairs them with the board's custom device tree from `/boot/dtbs-custom/`, and adds a new, non-default entry to `extlinux.conf`. The current working entry stays the default and stays as a fallback.
2. The new kernel is tested by picking its entry once from the U-Boot menu over the serial console (see Step 1). Without a UART, make the new entry the default only for one test boot, keep the known-good entry right below it, and have the fast `extlinux.conf` sector backup from the lessons below ready, so a failed boot can be undone over MaskROM in seconds.
3. Only after the new kernel passes checks (Ethernet, NVMe, GPU, NPU) is it promoted to the default entry, with the old one kept below it.

Testing with `kexec` (starting a new kernel straight from the running system) is not an option here, because the 5.10 vendor kernel is built without `CONFIG_KEXEC`.

### Step 3: A newer kernel and Ubuntu 26.04

The 5.10 vendor kernel only gets small fixes. Real kernel updates come with moving to a newer kernel, and earlier attempts showed that generic RK3588 device trees (Firefly, EVB4) do not boot this board. The work is to port this board's own device tree. Two paths:

| Path | Pros | Cons |
| --- | --- | --- |
| Rockchip vendor 6.1 kernel | Same code base as 5.10, so the NPU driver, Mali libraries and RKNN/RKLLM tools should carry over | Still a vendor kernel with limited long-term updates |
| Mainline kernel | Long-term upstream updates, open source Mali driver (panthor) with Vulkan through Mesa | The vendor RKNN NPU tools do not run on it, and the newer open source NPU driver is less mature. The device tree has to be written in upstream style |

Either way, the fixes from this guide must be carried into the new device tree: the Ethernet PHY reset on gpio3 PB7 without the LED1 heartbeat, PCIe Gen3 on the NVMe controller, the DisplayPort and eDP outputs, and the regulators. Test the new kernel with the fallback entry method above before making it the default.

### Step 4: Replacing the current U-Boot

You do not have to write a bootloader from scratch. You build an existing U-Boot with a configuration for this board:

- **Rockchip's U-Boot**: the newer version of what is on the board now, built with the RK3588 EVB settings. Closest match, most likely to work first try.
- **Mainline U-Boot**: actively maintained and pairs best with a mainline kernel. It uses the same upstream-style board device tree as the mainline kernel, so that work overlaps.

Both still need Rockchip's DDR (memory) initialization blob from `rkbin`. A failed U-Boot cannot permanently brick the board, because MaskROM is in the chip and the old bootloader can always be written back over USB (see [Recovery](#recovery-restoring-over-maskrom)). Only try this with a serial console connected.

### Suggested order

1. Serial console.
2. Kernel update hook and fallback entry testing on the current 5.10 kernel.
3. Port the device tree and test a newer kernel through a fallback entry, then Ubuntu 26.04.
4. Mainline U-Boot using that same device tree. After that, kernel and boot updates can work like on a normal Ubuntu system.

### Lessons from the first Ubuntu 26.04 / kernel 7.0 attempt (Dec 30, 2026)

These notes come from the first real try at booting Ubuntu 26.04 with its generic 7.0 kernel. **Update (Jan 1, 2027):** the attempt succeeded. See [Ubuntu 26.04 LTS on the mainline 7.0 kernel: it works (Jan 1, 2027)](#ubuntu-2604-lts-on-the-mainline-70-kernel-it-works-jan-1-2027) for the working setup, every fix, and benchmarks.

**The bootloader on the eMMC.** The board actually boots Joshua Riek's `u-boot-radxa-rk3588` (U-Boot 2017.09), the one that came with the Ubuntu 22.04 aio-3588l image. It supports `fdtoverlays` and `devicetreedir` in `extlinux.conf`, and uses these load addresses:

| Variable | Address |
| --- | --- |
| `kernel_addr_r` | `0x00400000` |
| `kernel_addr_c` | `0x05480000` |
| `fdt_addr_r` | `0x08300000` |
| `ramdisk_addr_r` | `0x0a200000` |

**Maximum kernel size (corrected Jan 1, 2027).** Rockchip U-Boot 2017.09 sets `CONFIG_SYS_BOOTM_LEN` to 64 MiB, and a kernel over that size fails with `Image too large: increase CONFIG_SYS_BOOTM_LEN`. Ubuntu 26.04's generic 7.0 kernel `Image` is about 69.4 MiB, so on Dec 30 we expected to need a smaller kernel or a newer U-Boot. On further investigation, that limit does not apply to the `extlinux.conf` (sysboot) boot path this U-Boot uses for the kernel. The stock Ubuntu generic 7.0 kernel boots unmodified, with no recompression and no custom kernel build, and normal kernel packages work.

**ext4 features U-Boot can't read.** An ext4 filesystem made with a recent `mke2fs` (1.47) has `orphan_file` and `metadata_csum_seed` turned on, and U-Boot 2017.09 can't read it. Format boot and root filesystems with those features off, or copy the feature set of the known-good 22.04 image:

```bash
sudo mkfs.ext4 -O ^orphan_file,^metadata_csum_seed /dev/<partition>
```

This is why U-Boot skipped the SD card and couldn't boot the 26.04 root filesystem.

**The SD card route.** This U-Boot's environment lists `boot_targets=usb0 mmc1 mmc0`, but in practice it still didn't boot from the SD card, most likely because of the ext4 feature issue above.

**Modules the initramfs must load.** Generic distro kernels build these RK3588 drivers as modules instead of building them in:

- the PMIC and its regulators (`rk8xx-spi`, `rk808-regulator`) plus fixed regulators
- `spi-rockchip` and `gpio-rockchip`
- the eMMC and SD host drivers (`sdhci-of-dwcmshc`, `phy-rockchip-emmc`, `dw_mmc-rockchip`)
- Ethernet (`dwmac-rk`)

The initramfs must include and load them, or the kernel can't power the storage and waits forever with a black screen and no network. Also make the initramfs panic when it can't find the root filesystem, so the `panic=` kernel argument reboots the board instead of leaving it hung.

**kexec is not available on 5.10.** The 5.10 vendor kernel is built without `CONFIG_KEXEC`, so kexec can't be used to test new kernels from the current system. New kernels have to be tested through the boot menu instead, which makes the recovery trick below and a serial console more important.

**Reading the LEDs.** A solid green LED1 with a black screen and no network means Linux never reached the point of loading the Ethernet driver. LED1 shares GPIO3_B7 with the Ethernet PHY reset, so it only changes once that driver takes over the pin.

**Fast recovery for `extlinux.conf` changes.** This saved a lot of time. Before editing `extlinux.conf`:

1. Pad the file to a fixed size, so later edits don't move it on disk.
2. Find its physical location on the eMMC: the extent offset from `filefrag -v` plus the partition's start sector, in 512-byte sectors.
3. Save those raw sectors to a file.

If a change stops the board from booting, put it in MaskROM mode and write back only those sectors:

```bash
sudo rkdeveloptool db <loader.bin>
sudo rkdeveloptool wl <sector> <saved-extlinux-sectors.img>
sudo rkdeveloptool rd
```

That takes seconds instead of restoring the whole eMMC.

**Get a serial console first.** Before any more bootloader or kernel experiments, connect a serial console (a USB to TTL adapter with an FT232RL or CP2102N chip, or a Raspberry Pi 5's UART, as in Step 1). Blind testing hides where the boot stops, and every failure above would have been much quicker to diagnose with boot messages on screen.

## Ubuntu 26.04 LTS on the mainline 7.0 kernel: it works (Jan 1, 2027)

Ubuntu 26.04 LTS now runs on this board with Ubuntu's generic 7.0 kernel. This section picks up after the [first attempt](#lessons-from-the-first-ubuntu-2604--kernel-70-attempt-dec-30-2026) and records the fixes that made it work, followed by the benchmark results.

### Setup

| Item | Details |
| --- | --- |
| Board | BCM AR3588RK, Rockchip RK3588, 8 GB RAM, 29.1 GB eMMC, NVMe slot |
| OS | Ubuntu 26.04.1 LTS |
| Kernel | `7.0.0-56-generic` |
| Boot | From eMMC through `extlinux.conf` |
| Flashing | MaskROM, using `rkdeveloptool` and `rk3588_spl_loader_v1.15.113.bin` (see [Recovery](#recovery-restoring-over-maskrom)) |

**Flashing tip:** the Rockchip tools worked better on Ubuntu than on Windows. For flashing, plug into a USB port on the rear of the PC, the ones directly on the motherboard, and use a short cable.

### What we had to do

1. **Filesystem features.** We created the ext4 root filesystem without `orphan_file` and `metadata_csum_seed`, because the older U-Boot and initrd could not handle them:

   ```bash
   sudo mkfs.ext4 -O ^orphan_file,^metadata_csum_seed /dev/<partition>
   ```

   Formatting erases the partition. Always check the device name first.

2. **Custom initrd.** We built a custom initrd containing all the required kernel modules (see the lessons from the first attempt above), then protected it so package updates would not regenerate it and overwrite it. The protection combines `update_initramfs=no` in `/etc/initramfs-tools/update-initramfs.conf`, `dpkg` diversions on the tools and hooks that rebuild the initrd, holds on the kernel packages, and APT pins on `flash-kernel`, `u-boot-menu` and GRUB.

   **Stock kernel.** The stock Ubuntu generic 7.0 kernel (about 69.4 MiB `Image`) boots as is through `extlinux.conf`. U-Boot's 64 MiB `CONFIG_SYS_BOOTM_LEN` limit does not apply on that boot path, so no recompression or custom kernel was needed. The kernel packages are held only to protect the custom initrd.

3. **File ownership.** The first root filesystem build had wrong file ownership, which broke SSH. We corrected the owners, groups and permissions, and created the filesystem in a single `fakeroot` session so that everything was preserved.

4. **Display clock on DP1.** At first there was no picture. V0PLL stayed at 24 MHz, and the display clock sourced from it was stuck there too. We reparented `DCLK_VOP2_SRC` to GPLL (1188 MHz). In the working device tree, the `&vop` node no longer sets `assigned-clock-parents = <&cru PLL_V0PLL>;`. DP1 now works at 1920x1080 and 60 Hz.

5. **Second DisplayPort output (eDP0).** In Linux 7.0, the `analogix` driver defers probing forever if a `dp-connector` bridge is wired to `edp0_out`. We left `edp0_out` unconnected and put the hotplug pin directly on `&edp0`:

   ```dts
   &edp0 {
   	pinctrl-names = "default";
   	pinctrl-0 = <&edp0_hpd>;
   	hpd-gpios = <&gpio1 RK_PA5 GPIO_ACTIVE_HIGH>;
   	status = "okay";
   };
   ```

   A small C daemon polls the hotplug pin every 5 seconds and triggers detection. It replaced a shell loop that used about 20 minutes of CPU time in 35 hours. The C daemon uses about 0.1 seconds of CPU time per hour.

6. **USB.** In the mainline device tree, the USB PHY child ports are disabled by default, so enabling only the parent PHY is not enough. We enabled `u2phy1_otg`, `u2phy2_host` and `u2phy3_host`, connected each to the `vcc5v0_host` regulator, and enabled `usb_host2_xhci`:

   ```dts
   &u2phy1_otg {
   	phy-supply = <&vcc5v0_host>;
   	status = "okay";
   };

   &u2phy2_host {
   	phy-supply = <&vcc5v0_host>;
   	status = "okay";
   };

   &u2phy3_host {
   	phy-supply = <&vcc5v0_host>;
   	status = "okay";
   };
   ```

   The Genesys Logic GL3523 USB 3 hub (`05e3:0620`) was still dropping out: we counted 72 reconnects. This is the USB hub problem from the troubleshooting table above. Three changes together fixed it:

   - Device tree quirks on the USB 3 controller:

     ```dts
     &usb_host2_xhci {
     	dr_mode = "host";
     	snps,parkmode-disable-ss-quirk;
     	snps,dis-u1-entry-quirk;
     	snps,dis-u2-entry-quirk;
     	status = "okay";
     };
     ```

   - A udev rule that sets `power/control=on` for `05e3:0620` and for the xHCI root hubs, so they do not go into runtime power saving.
   - The kernel argument `usbcore.quirks=05e3:0620:k` on the `append` line in `extlinux.conf`.

   **Result:** 0 drops, stable at 5 Gbps.

7. **GPU.** The mainline `panthor` driver needs Mali firmware, which Ubuntu 26.04 puts in `linux-firmware-misc`. Both `panthor` and the newer `tyr` driver match this GPU, so we blacklisted `tyr`:

   ```bash
   sudo apt update
   sudo apt install -y linux-firmware-misc
   echo 'blacklist tyr' | sudo tee /etc/modprobe.d/blacklist-tyr.conf
   ```

8. **Audio.** The ES8388 codec uses a `simple-audio-card`. Playback worked, but recording failed with `clear failed, reset txrx`. The bit clock and frame clock masters were set to the codec. We changed both to the CPU's I2S controller (`i2s0_8ch`), because I2S0 uses `trcm-sync-tx-only`:

   ```dts
   simple-audio-card,bitclock-master = <&i2s0_cpu>;
   simple-audio-card,frame-master = <&i2s0_cpu>;

   i2s0_cpu: simple-audio-card,cpu {
   	sound-dai = <&i2s0_8ch>;
   };

   simple-audio-card,codec {
   	sound-dai = <&es8388>;
   	system-clock-frequency = <12288000>;
   };
   ```

   We then saved the ALSA mixer settings as defaults.

9. **SD card power and hardware RNG.** We added `enable-active-high` to the SD card's 3.3 V regulator, `vcc_3v3_sd_s0`. We disabled the hardware random number generator node (`/rng@fe378000`), because it was broken: the board's firmware does not provide the reset support that the mainline driver needs.

10. **Stock Ubuntu setup.** We installed `ubuntu-minimal`, `ubuntu-standard`, `ubuntu-server`, `landscape-common`, `update-notifier-common` and `motd-news-config`, and set up the stock `/etc/issue` and MOTD. We also made the boot process quiet and limited kernel messages on the console in `/etc/sysctl.d/`:

    ```text
    kernel.printk = 3 4 1 3
    ```

    The full kernel log is still available with `dmesg` and `journalctl -k`.

11. **Keeping fallbacks.** Every device tree change got its own new DTB and its own new `extlinux.conf` entry, and the older entries stayed as fallbacks. For example, `full-v2` added the audio and USB stability fixes without overwriting `full-v1`. U-Boot does not fall back automatically on this board, so the fast `extlinux.conf` sector backup from the lessons above is still worth keeping.

### Benchmarks (Jan 1, 2027)

| Component | Details | Result |
| --- | --- | --- |
| NPU | Out-of-tree `rknpu` 0.9.8, RKNN runtime 2.3.2 | ResNet18 classified the test image correctly as a space shuttle (99.97%). About 17.5 to 17.9 ms per inference on each of the 3 cores. |
| GPU | `panthor`, Mali-G610 MC4, Mesa 26.2.4, OpenGL ES 3.1, Vulkan 1.4 | Offscreen 1024x1024 render: about 96.9 FPS |
| CPU | All 8 cores under a stress test, no fan | Idle 45 to 47 C, peak 53 C, no throttling |
| NVMe | PCIe Gen3 x4 | Reads about 1.7 to 2.9 GB/s (`hdparm`: 1846 MB/s) |
| Ethernet | Built-in port | 1 Gbps, full duplex |

The NPU works with Rockchip's RKNN tools because this setup uses Rockchip's `rknpu` driver as an out-of-tree module, in place of the mainline `rocket` driver.

**Video decoding**

We tested hardware decoding with GStreamer and `v4l2codecs`, and checked the output against software decoding.

| Codec | 1080p | 4K | 8K |
| --- | --- | --- | --- |
| HEVC (hardware, rkvdec) | 328 FPS | 219 FPS | 49 FPS |
| H.264 (hardware, rkvdec) | 257 FPS | 102 FPS | No result recorded |
| H.264 (hardware, Hantro) | 106 FPS | Not supported (Hantro stops at 1920x1088) | Not supported |
| AV1 (hardware) | No result recorded | 93 FPS | Not supported (maximum 4096x2304) |
| VP8 (hardware) | 127 FPS | No result recorded | No result recorded |
| VP9 (software only) | No result recorded | 65 FPS | 19 FPS |

Mainline 7.0 has no hardware VP9 decoder, so VP9 falls back to software. For a 10-second 1080p clip, hardware decoding used about 1 second of CPU time, compared with about 24 seconds for software decoding.

**Video encoding**

| Codec | 1080p | 4K | 8K |
| --- | --- | --- | --- |
| JPEG (hardware, Hantro) | 69 FPS | 17 FPS | 4.4 FPS |

Mainline 7.0 only exposes the Hantro JPEG encoder. It has no hardware H.264 or HEVC encoding, which requires the Rockchip vendor kernel and MPP. The kernel also ignores 3 extra encoder cores, because it has no multi-core encoder support.

### Known gaps and untested hardware

- The onboard EEPROM does not respond. Nothing answers on I2C3 at addresses `0x50` to `0x57`.
- The microphone input has not been verified with a real microphone.
- Mainline 7.0 lacks hardware VP9 decoding and hardware H.264 and HEVC encoding.
- Not tested yet on 26.04: a Wi-Fi card, an SD card, and the second Ethernet port (Realtek RTL8111) with a cable connected.

## Example files

| File | What it is |
| --- | --- |
| [`configs/extlinux.conf`](configs/extlinux.conf) | Final boot menu with the Gen3 default and fallbacks |
| [`configs/99-all-ports.yaml`](configs/99-all-ports.yaml) | netplan config for all wired ports |
| [`configs/fstab.snippet`](configs/fstab.snippet) | Root and `/data` mount lines |
| [`configs/u-boot.default.snippet`](configs/u-boot.default.snippet) | `/etc/default/u-boot` settings that stop boot menu regeneration |
| [`configs/kernel-cmdline`](configs/kernel-cmdline) | `/etc/kernel/cmdline` |
| [`configs/dts-diffs.md`](configs/dts-diffs.md) | Device tree changes for the Ethernet fix and NVMe link speed |
| [`configs/rk3588-backup`](configs/rk3588-backup) | Backup script |
| [`configs/05rk3588-backup`](configs/05rk3588-backup) | APT pre-invoke backup hook |
| [`configs/52rk3588-unattended-upgrades`](configs/52rk3588-unattended-upgrades) | Automatic security update settings |

Placeholders: `<ROOT-UUID>` and `<DATA-UUID>` stand for filesystem UUIDs, and `192.168.1.x` stands for the board's address.
