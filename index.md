---
layout: default
title: "RK3588 Board: From Locked Android to Ubuntu 26.04 LTS"
---

# RK3588 Board: From Locked Android to Ubuntu 26.04 LTS

This guide documents how we replaced the locked Android system on a BCM AR3588RK board (Rockchip RK3588) with Ubuntu. The board now runs **Ubuntu 26.04.1 LTS on Ubuntu's stock generic 7.0 kernel** (`7.0.0-56-generic`), booting from the eMMC, with the display, USB, Ethernet, NVMe, GPU and NPU working.

If you just want a working board, start with the [Quick start](#quick-start) and the [Ubuntu 26.04 setup](#ubuntu-2604-lts-on-the-mainline-70-kernel). The long story of how we got there, including the earlier Ubuntu 22.04 setup on the 5.10 vendor kernel, is kept in [The journey](#the-journey-how-we-got-here), with every command, device tree change and error message we recorded.

Example configuration files are in the [`configs/`](configs/) folder and listed under [Example files](#example-files).

*Last updated Jan 2, 2027.*

## Contents

- [Status](#status)
- [The board](#the-board)
- [Warnings and disclaimer](#warnings-and-disclaimer)
- [Prerequisites and tools](#prerequisites-and-tools)
- [Quick start](#quick-start)
- [Ubuntu 26.04 LTS on the mainline 7.0 kernel](#ubuntu-2604-lts-on-the-mainline-70-kernel)
- [AI / LLM benchmarks](#ai-llm-benchmarks)
- [Hardware reference and troubleshooting](#hardware-reference-and-troubleshooting)
- [How the board boots](#how-the-board-boots)
- [Serial console](#serial-console)
- [Recovery: restoring over MaskROM](#recovery-restoring-over-maskrom)
- [Safe updates](#safe-updates)
- [Updates](#updates)
- [FAQ](#faq)
- [The journey: how we got here](#the-journey-how-we-got-here)
- [Example files](#example-files)

## Status

Status of the board on Ubuntu 26.04.1 LTS with kernel `7.0.0-56-generic`, as of Jan 1, 2027.

| Component | Status |
| --- | --- |
| Ubuntu 26.04.1 LTS, kernel `7.0.0-56-generic`, booting from eMMC | Working |
| DisplayPort output (DP1) | Working at 1920x1080, 60 Hz |
| Second DisplayPort output (eDP0) | Enabled with a hotplug daemon. See [fix 5](#5-second-displayport-output-edp0) |
| USB ports | Working. The USB 3 hub is stable at 5 Gbps with 0 drops after [fix 6](#6-usb) |
| Built-in Ethernet | Working at 1 Gbps, full duplex |
| SSH | Working |
| M.2 NVMe | Working at PCIe Gen3 x4 |
| GPU (Mali-G610 MC4) | Working with `panthor`: OpenGL 3.1, OpenGL ES 3.1, OpenCL 3.0 (Rusticl) and Vulkan 1.4 (`panvk`). No fp64; OpenGL ES 3.2 (`libmali`) is not available on Mesa |
| NPU | Working with the out-of-tree `rknpu` 0.9.8 driver and RKNN runtime 2.3.2 |
| Audio playback | Working (ES8388) |
| Audio recording | Fixed in the device tree. See [fix 8](#8-audio) |
| Hardware video decode | Working for HEVC, H.264, AV1 and VP8 |
| Hardware video encode | JPEG only |
| Onboard EEPROM | Does not respond (I2C3, `0x50` to `0x57`) |
| Hardware random number generator | Disabled, because it was broken |
| Microphone input | Not verified with a real microphone |
| M.2 Wi-Fi slot | Not tested, no card installed |
| SD card | Not tested on 26.04. SD boot did not work on this board earlier |
| Second Ethernet port (Realtek RTL8111) | Not tested on 26.04 with a cable connected |
| HDMI | Disabled in the board's device tree |
| Power draw | Not measured |

## The board

| Item | Details |
| --- | --- |
| Board | BCM AR3588RK (`rk3588_bcm`) |
| SoC | Rockchip RK3588, 8 CPU cores (4 Cortex-A55 and 4 Cortex-A76) |
| Device tree model | `Rockchip RK3588 EVB4 LP4 V10 Board`, compatible `rockchip,rk3588-evb4-lp4-v10` |
| RAM | 8 GB (Linux reports 7.7 GiB) |
| Storage | Samsung eMMC, 32 GB (61,071,360 sectors of 512 bytes, 31,268,536,320 bytes). Linux reports 29.1 GB |
| Original OS | Locked Android on Rockchip kernel 5.10.160. It did not accept USB keyboards or mice. |
| MaskROM USB ID | `2207:350b` |
| Ethernet | Built-in RK3588 GMAC1 with a Realtek RTL8211F PHY, plus an add-on Realtek RTL8111 PCIe card |
| M.2 NVMe slot | PCIe 3.0 x4 controller `pcie@fe150000` |
| M.2 Wi-Fi slot | PCIe 2.0 x1 controller `fe190000`, with its own 3.3 V supply `vcc3v3_pcie20_wifi`. Android was set up for an RTL8852BE. |
| Display | DisplayPort and eDP outputs. Both HDMI controllers are disabled in the board's device tree. |
| USB | Genesys Logic USB 2.0 hubs (`05e3:0610`) and a Genesys Logic GL3523 USB 3 hub (`05e3:0620`) |
| Audio | ES8388 codec |
| GPU | Mali-G610 MC4 |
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
- A Linux PC running Ubuntu. The Rockchip tools worked more reliably there than on Windows.
- A USB data cable from the PC to the board's USB OTG port. A short cable works best.
- A DisplayPort monitor and a USB keyboard for the board's console
- An Ethernet cable
- Recommended: a serial console. See [Serial console](#serial-console).
- An NVMe drive for the M.2 slot (see [The M.2 NVMe slot](#phase-8-the-m2-nvme-slot) for why the drive choice mattered)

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

## Quick start

The shortest path to a working Ubuntu 26.04 board. Each step links to the details.

**What you need**

- An Ubuntu PC with `rkdeveloptool` and `rk3588_spl_loader_v1.15.113.bin` (see [Prerequisites and tools](#prerequisites-and-tools))
- A USB data cable from the PC to the board
- A full backup of the eMMC, taken before anything is written (see [Phase 1](#phase-1-identify-the-board-and-back-up-the-emmc))
- The Ubuntu 26.04 image for this board. There is no ready-made download for this board, so build or obtain the image as described in [Ubuntu 26.04 LTS on the mainline 7.0 kernel](#ubuntu-2604-lts-on-the-mainline-70-kernel) and [What we had to do](#what-we-had-to-do). The final device tree is [`configs/rk3588-bcm-ar3588rk-full-v2.dts`](configs/rk3588-bcm-ar3588rk-full-v2.dts).

**Steps**

1. **Back up the eMMC** over MaskROM if you have not already:

   ```bash
   rkdeveloptool db rk3588_spl_loader_v1.15.113.bin
   rkdeveloptool rl 0 61071360 emmc-full.img
   ls -l emmc-full.img   # expect 31268536320 bytes
   ```

2. **Enter MaskROM.** Hold the Recovery or Mode key while connecting the USB cable, then check with `lsusb -d 2207:350b`.

3. **Flash the image.** Put the board in MaskROM, then:

   ```bash
   rkdeveloptool db rk3588_spl_loader_v1.15.113.bin
   rkdeveloptool wl 0 <image>
   rkdeveloptool rd
   ```

   If the image was built as separate pieces, write each piece at its own sector, as described in [Writing it to the eMMC](#writing-it-to-the-emmc).

4. **First boot.** Unplug USB, connect Ethernet and a DisplayPort monitor, and power on. Log in with the stock default `ubuntu` / `ubuntu` and set a new password when asked.

5. **Post-install steps** on the board. The easiest way is to install `rk3588-board-support` using the one-line command in [Updates](#updates). It installs the USB, display and audio configuration, the driver blacklists and the OpenCL userspace. Then install the GPU firmware:

   ```bash
   sudo apt install -y linux-firmware-misc
   ```

   To set up the GPU manually instead:

   ```bash
   sudo apt update
   sudo apt install -y linux-firmware-misc
   echo 'blacklist tyr' | sudo tee /etc/modprobe.d/blacklist-tyr.conf
   apt-mark showhold   # the kernel packages should still be held
   ```

   Keep the kernel packages held. They protect the custom initrd (see [fix 2](#2-custom-initrd) and [Safe updates](#safe-updates)).

6. **Check the result** against the [Status](#status) table, and run the tests in [Reproducing the benchmarks](#reproducing-the-benchmarks). For language-model speeds, see [AI / LLM benchmarks](#ai-llm-benchmarks).

**Tip:** the Rockchip tools worked better on Ubuntu than on Windows. For flashing, plug into a USB port on the rear of the PC, the ones directly on the motherboard, and use a short cable.

## Ubuntu 26.04 LTS on the mainline 7.0 kernel

Ubuntu 26.04 LTS runs on this board with Ubuntu's generic 7.0 kernel. This section records the setup, the fixes that made it work, and the benchmark results from Jan 1, 2027. The problems found on the first attempt are described in [Lessons from the first Ubuntu 26.04 / kernel 7.0 attempt](#lessons-from-the-first-ubuntu-2604--kernel-70-attempt-dec-30-2026).

### Setup

| Item | Details |
| --- | --- |
| Board | BCM AR3588RK, Rockchip RK3588, 8 GB RAM, 29.1 GB eMMC, NVMe slot |
| OS | Ubuntu 26.04.1 LTS |
| Kernel | `7.0.0-56-generic` |
| Boot | From eMMC through `extlinux.conf` |
| Device tree | `full-v2`, see [`configs/rk3588-bcm-ar3588rk-full-v2.dts`](configs/rk3588-bcm-ar3588rk-full-v2.dts) |
| Flashing | MaskROM, using `rkdeveloptool` and `rk3588_spl_loader_v1.15.113.bin` (see [Recovery](#recovery-restoring-over-maskrom)) |

**Flashing tip:** the Rockchip tools worked better on Ubuntu than on Windows. For flashing, plug into a USB port on the rear of the PC, the ones directly on the motherboard, and use a short cable.

### What we had to do

#### 1. Filesystem features

We created the ext4 root filesystem without `orphan_file` and `metadata_csum_seed`, because the older U-Boot and initrd could not handle them:

   ```bash
   sudo mkfs.ext4 -O ^orphan_file,^metadata_csum_seed /dev/<partition>
   ```

   Formatting erases the partition. Always check the device name first.

#### 2. Custom initrd

We built a custom initrd containing all the required kernel modules (see [Modules the initramfs must load](#lessons-from-the-first-ubuntu-2604--kernel-70-attempt-dec-30-2026)), then protected it so package updates would not regenerate it and overwrite it. The protection combines `update_initramfs=no` in `/etc/initramfs-tools/update-initramfs.conf`, `dpkg` diversions on the tools and hooks that rebuild the initrd, holds on the kernel packages, and APT pins on `flash-kernel`, `u-boot-menu` and GRUB.

   **Stock kernel.** The stock Ubuntu generic 7.0 kernel (about 69.4 MiB `Image`) boots as is through `extlinux.conf`. U-Boot's 64 MiB `CONFIG_SYS_BOOTM_LEN` limit does not apply on that boot path, so no recompression or custom kernel was needed. The kernel packages are held only to protect the custom initrd.

#### 3. File ownership

The first root filesystem build had wrong file ownership, which broke SSH. We corrected the owners, groups and permissions, and created the filesystem in a single `fakeroot` session so that everything was preserved.

#### 4. Display clock on DP1

At first there was no picture. V0PLL stayed at 24 MHz, and the display clock sourced from it was stuck there too. We reparented `DCLK_VOP2_SRC` to GPLL (1188 MHz). In the working device tree, the `&vop` node no longer sets `assigned-clock-parents = <&cru PLL_V0PLL>;`. DP1 now works at 1920x1080 and 60 Hz.

#### 5. Second DisplayPort output (eDP0)

In Linux 7.0, the `analogix` driver defers probing forever if a `dp-connector` bridge is wired to `edp0_out`. We left `edp0_out` unconnected and put the hotplug pin directly on `&edp0`:

   ```dts
   &edp0 {
   	pinctrl-names = "default";
   	pinctrl-0 = <&edp0_hpd>;
   	hpd-gpios = <&gpio1 RK_PA5 GPIO_ACTIVE_HIGH>;
   	status = "okay";
   };
   ```

   A small C daemon polls the hotplug pin every 5 seconds and triggers detection. It replaced a shell loop that used about 20 minutes of CPU time in 35 hours. The C daemon uses about 0.1 seconds of CPU time per hour.

#### 6. USB

In the mainline device tree, the USB PHY child ports are disabled by default, so enabling only the parent PHY is not enough. We enabled `u2phy1_otg`, `u2phy2_host` and `u2phy3_host`, connected each to the `vcc5v0_host` regulator, and enabled `usb_host2_xhci`:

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

   The Genesys Logic GL3523 USB 3 hub (`05e3:0620`) was still dropping out: we counted 72 reconnects. Three changes together fixed it:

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

   - A udev rule that sets `power/control=on` for `05e3:0620` and for the xHCI root hubs, so they do not go into runtime power saving. See [`configs/99-usb-hub-power.rules`](configs/99-usb-hub-power.rules).
   - The kernel argument `usbcore.quirks=05e3:0620:k` on the `append` line in `extlinux.conf`.

   **Result:** 0 drops, stable at 5 Gbps.

#### 7. GPU

The mainline `panthor` driver needs Mali firmware, which Ubuntu 26.04 puts in `linux-firmware-misc`. Both `panthor` and the newer `tyr` driver match this GPU, so we blacklisted `tyr`. Installing `rk3588-board-support` ([Updates](#updates)) sets this blacklist and installs the OpenCL userspace. To do the GPU setup manually:

   ```bash
   sudo apt update
   sudo apt install -y linux-firmware-misc
   echo 'blacklist tyr' | sudo tee /etc/modprobe.d/blacklist-tyr.conf
   ```

#### 8. Audio

The ES8388 codec uses a `simple-audio-card`. Playback worked, but recording failed with `clear failed, reset txrx`. The bit clock and frame clock masters were set to the codec. We changed both to the CPU's I2S controller (`i2s0_8ch`), because I2S0 uses `trcm-sync-tx-only`:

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

#### 9. SD card power and hardware RNG

We added `enable-active-high` to the SD card's 3.3 V regulator, `vcc_3v3_sd_s0`. We disabled the hardware random number generator node (`/rng@fe378000`), because it was broken: the board's firmware does not provide the reset support that the mainline driver needs.

#### 10. Stock Ubuntu setup

We installed `ubuntu-minimal`, `ubuntu-standard`, `ubuntu-server`, `landscape-common`, `update-notifier-common` and `motd-news-config`, and set up the stock `/etc/issue` and MOTD. We also made the boot process quiet and limited kernel messages on the console in `/etc/sysctl.d/`:

   ```text
    kernel.printk = 3 4 1 3
   ```

    The full kernel log is still available with `dmesg` and `journalctl -k`.

#### 11. Keeping fallbacks

Every device tree change got its own new DTB and its own new `extlinux.conf` entry, and the older entries stayed as fallbacks. For example, `full-v2` added the audio and USB stability fixes without overwriting `full-v1`. U-Boot does not fall back automatically on this board, so the fast `extlinux.conf` sector backup described in [Recovery](#fast-recovery-for-extlinuxconf-changes) is still worth keeping.

### Benchmarks (Jan 1, 2027)

| Component | Details | Result |
| --- | --- | --- |
| NPU | Out-of-tree `rknpu` 0.9.8, RKNN runtime 2.3.2 | ResNet18 classified the test image correctly as a space shuttle (99.97%). About 17.5 to 17.9 ms per inference on each of the 3 cores. |
| GPU | `panthor`, Mali-G610 MC4, Mesa 26.2.4; OpenGL 3.1, OpenGL ES 3.1, Vulkan 1.4 (`panvk`, 178 extensions) | Offscreen 1024x1024 render: about 96.9 FPS |
| GPU compute | OpenCL 3.0 on Mali-G610 via Rusticl (enabled by default in Mesa, no `RUSTICL_ENABLE` needed); Vulkan compute; no fp64 | OpenCL: 172.5 GFLOP/s fp32, compared with 9.0 GFLOP/s on one CPU thread. Vulkan compute: 171.5 GFLOP/s |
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

### AI / LLM benchmarks {#ai-llm-benchmarks}

These are hardware speed tests from Jan 2, 2027, on Ubuntu 26.04.1 with kernel `7.0.0-56-generic`. They measure prompt processing, text generation and time to first token. They are not quality evaluations. All values are mean ± standard deviation over 5 measured runs after a warmup. The CPU used its default `ondemand` governor. The GPU used `simple_ondemand`. Stock NPU rows used the stock `rknpu` 0.9.8 driver, which stayed at 200 MHz. Patched NPU rows used the experimental driver described below, with automatic scaling. The board was cooled below 50 C between runs.

pp512 is prompt processing of 512 tokens, in tokens per second. tg128 is generation of 128 tokens, in tokens per second. TTFT is time to first token for a 128-token input, in milliseconds. TTFT does not include model loading.

| Backend | Model | pp512 t/s | tg128 t/s | TTFT, 128 tokens (ms) |
| --- | --- | ---: | ---: | ---: |
| CPU, 8 threads | Llama-3.2-1B-Instruct Q4_K_M | 69.46 ± 2.93 | 19.29 ± 0.12 | 1889 ± 57 |
| CPU, 8 threads | Llama-3.2-1B-Instruct Q4_0 | 110.52 ± 1.95 | 22.00 ± 0.27 | 963 ± 14 |
| CPU, 8 threads | Qwen2.5-1.5B-Instruct Q4_K_M | 52.91 ± 0.34 | 15.41 ± 0.17 | 2593 ± 10 |
| CPU, 8 threads | Qwen2.5-3B-Instruct Q4_K_M | 26.11 ± 0.11 | 7.89 ± 0.14 | 5526 ± 25 |
| CPU, 4 A76 threads | Llama-3.2-1B-Instruct Q4_K_M | 76.48 ± 0.04 | 20.00 ± 0.23 | 1641 ± 5 |
| CPU, 4 A76 threads | Llama-3.2-1B-Instruct Q4_0 | 127.23 ± 0.21 | 21.49 ± 0.31 | 962 ± 3 |
| CPU, 4 A76 threads | Qwen2.5-1.5B-Instruct Q4_K_M | 55.83 ± 0.43 | 16.34 ± 0.28 | 2243 ± 2 |
| CPU, 4 A76 threads | Qwen2.5-3B-Instruct Q4_K_M | 26.62 ± 0.02 | 8.53 ± 0.29 | 4755 ± 4 |
| Vulkan GPU, `-ngl 99`, FA off, ub 32 | Llama-3.2-1B-Instruct Q4_0 | 38.62 ± 0.11 | 5.75 ± 0.00 | n/a |
| NPU, stock driver, 200 MHz, RKLLM 1.3.0 | Llama-3.2-1B-Instruct RKLLM W8A8 | 147.69 ± 0.36 | 6.10 ± 0.01 | 816 ± 6 |
| NPU, stock driver, 200 MHz, RKLLM 1.2.3 | Qwen2.5-1.5B-Instruct RKLLM W8A8 | 106.94 ± 0.30 | 4.67 ± 0.02 | 1152 ± 5 |
| NPU, patched driver, automatic scaling, RKLLM 1.3.0 | Llama-3.2-1B-Instruct RKLLM W8A8 | 243.98 ± 0.72 | 15.00 ± 0.05 | 475 ± 2 |
| NPU, patched driver, automatic scaling, RKLLM 1.2.3 | Qwen2.5-1.5B-Instruct RKLLM W8A8 | 175.39 ± 0.71 | 11.05 ± 0.01 | 672 ± 28 |

The raw aggregates are in [`data/llm-benchmarks.csv`](https://nokaangel.github.io/rk3588-guide/data/llm-benchmarks.csv).

CPU cores 0-3 are Cortex-A55. Cores 4-7 are Cortex-A76. The 4-thread runs used `taskset -c 4-7` with `-t 4`. For llama.cpp, TTFT is the time from sending a streaming request to a local `llama-server` until the first token arrived. For RKLLM, TTFT is the time from `rkllm_run` to the first output callback. RKLLM counted 127 generated tokens in the tg128 runs.

With automatic scaling on the patched driver, Llama-3.2-1B writes about 2.46 times as fast as on the stock NPU driver (15.00 versus 6.10 tokens/s), and Qwen2.5-1.5B writes about 2.37 times as fast (11.05 versus 4.67 tokens/s). During those tests the NPU reached 1000 MHz at 850 mV. Peak temperature was about 47 C.

#### Method

- llama.cpp v1.3.0, commit `f1abd29`, built natively for this board.
- RKLLM 1.2.3 for the Qwen2.5 NPU runs, and RKLLM 1.3.0 for the Llama-3.2-1B NPU runs. The NPU driver is `rknpu` 0.9.8 in non-IOMMU mode. Stock rows used the installed driver. Patched rows used the experimental patch below, loaded by hand for the test.
- The board was cooled below 50 C between runs.
- Model files and Hugging Face sources:

| File | Hugging Face source |
| --- | --- |
| `Llama-3.2-1B-Instruct-Q4_K_M.gguf` | [unsloth/Llama-3.2-1B-Instruct-GGUF](https://huggingface.co/unsloth/Llama-3.2-1B-Instruct-GGUF) |
| `Llama-3.2-1B-Instruct-Q4_0.gguf` | [unsloth/Llama-3.2-1B-Instruct-GGUF](https://huggingface.co/unsloth/Llama-3.2-1B-Instruct-GGUF) |
| `qwen2.5-1.5b-instruct-q4_k_m.gguf` | [Qwen/Qwen2.5-1.5B-Instruct-GGUF](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct-GGUF) |
| `qwen2.5-3b-instruct-q4_k_m.gguf` | [Qwen/Qwen2.5-3B-Instruct-GGUF](https://huggingface.co/Qwen/Qwen2.5-3B-Instruct-GGUF) |
| `Qwen2.5-1.5B-Instruct-rk3588-v123-w8a8.rkllm` | [GatekeeperZA/Qwen2.5-1.5B-Instruct-RKLLM-v1.2.3](https://huggingface.co/GatekeeperZA/Qwen2.5-1.5B-Instruct-RKLLM-v1.2.3) |
| `RK3588/Llama-3.2-1B-Instruct_RK3588_w8a8.rkllm` | [HanzoHuang/Llama-3.2-1B-Instruct-RKLLM](https://huggingface.co/HanzoHuang/Llama-3.2-1B-Instruct-RKLLM) |
| Qwen2.5-3B-Instruct W8A8 RKLLM | [HanzoHuang/Qwen2.5-3B-Instruct-RKLLM](https://huggingface.co/HanzoHuang/Qwen2.5-3B-Instruct-RKLLM) |

#### NPU driver fix

The stock `rknpu` 0.9.8 driver had two problems.

- The `rknpu_ondemand` governor never updated its frequency. It returned the initial 200 MHz and never scaled up when work arrived, even though the NPU lists 300 to 1000 MHz. The stock rows above are those 200 MHz results. Rockchip's own figure for Qwen2.5 1.5B W8A8 is about 16.3 tokens/s. The stock driver gave 4.67.
- Powering off the NPU power domain while its clock was on the PVTPLL inside that domain wedged the NPU and rebooted the board. At 200 MHz the NPU clock comes from a source outside the NPU. At 300 to 1000 MHz it uses a clock generator inside the NPU power domain. If that domain is turned off before the clock is switched back to 200 MHz, the NPU fails to power on again.

The earlier attempt to force maximum clocks with the stock driver and the userspace governor rebooted the board twice. The patch below is the fix for the clock and power-domain sequence. Voltage at 1 GHz matches the vendor's 850 mV.

The patch is [`patches/rknpu-0.9.8-dvfs-fix.patch`](https://nokaangel.github.io/rk3588-guide/patches/rknpu-0.9.8-dvfs-fix.patch). It is for the w568w/rknpu-module 0.9.8 source. It does:

- Before turning the NPU off, switch the NPU clock back to 200 MHz. After the NPU power domains are on again, restore the higher frequency.
- If a frequency change is requested while the NPU is off, save the request and apply it when the NPU turns on.
- When speeding up, raise the voltage before raising the clock. When slowing down, lower the clock before lowering the voltage. The voltages come from the board's device tree: 675 mV at 300 to 600 MHz, 700 mV at 700 MHz, 750 mV at 800 MHz, 800 mV at 900 MHz, and 850 mV at 1000 MHz.
- Before changing frequency, wait up to 50 ms for a moment when no NPU job is running. If the NPU stays busy, skip that change.
- Use `simple_ondemand` as the default governor. It checks NPU load every 50 ms and reports that load correctly.
- Add an `init_freq` module parameter for a fixed frequency during testing.
- On unload, remove the frequency-scaling device first.

**The patched driver is experimental and has been tested on this BCM AR3588RK board only**, with Ubuntu 26.04.1 and kernel `7.0.0-56-generic`. It is not installed as the default boot driver. It caused one unexplained board restart in one test run out of many, during the automatic-scaling Llama-3.2-1B test, while the NPU was at 1000 MHz and the chip was about 47 C. No crash log was saved. The board returned to the stock driver. After the patched driver was loaded again, the rerun passed. Short tests at 400, 600, 800 and 1000 MHz also passed.

To build and load the patched driver for testing, download the patch and run these commands as root on the board. Close all programs using the NPU before unloading the driver. These commands do not replace the installed driver. Rebooting loads the original driver again.

```bash
apt install build-essential patch linux-headers-$(uname -r)
mkdir -p rknpu-fix
curl -fsSL -o rknpu-fix/rknpu-0.9.8-dvfs-fix.patch \
  https://nokaangel.github.io/rk3588-guide/patches/rknpu-0.9.8-dvfs-fix.patch
cp -a /usr/src/rknpu-0.9.8 rknpu-fix/src
cd rknpu-fix/src
patch -p1 --dry-run < ../rknpu-0.9.8-dvfs-fix.patch
patch -p1 < ../rknpu-0.9.8-dvfs-fix.patch
make -j4
```

Then, still in `rknpu-fix/src`, unload the current driver and load the test build:

```bash
# Keep the NPU powered while switching away from the stock governor.
echo on > /sys/kernel/debug/rknpu/power
echo powersave > /sys/class/devfreq/fdab0000.npu/governor
echo off > /sys/kernel/debug/rknpu/power
rmmod rknpu
insmod rknpu.ko
cat /sys/class/devfreq/fdab0000.npu/governor
cat /sys/class/devfreq/fdab0000.npu/cur_freq
```

For a fixed frequency, unload the test module and load it with, for example, `insmod rknpu.ko init_freq=1000000000`. A separate fixed 1000 MHz test of the patched driver measured Llama-3.2-1B at 248.02 ± 1.32 pp512 and 15.12 ± 0.02 tg128, and Qwen2.5-1.5B at 176.00 ± 0.50 pp512 and 11.07 ± 0.03 tg128.

#### Notes

- **The NPU needs a larger CMA reservation for LLMs in non-IOMMU mode.** Add `cma=2048M` as a new `extlinux.conf` entry, and keep the previous entry as a fallback. Without it, model loads fail with `failed to allocate handle ... errno 22`. Example of the new entry, placed above the previous default:

```text
label fullv2cma
  menu label Ubuntu 26.04 kernel 7.0 (full-v2 device tree, CMA 2048M)
  linux /boot/Image-7.0.0-56-generic
  initrd /boot/initrd.img-7.0.0-56-generic
  fdt /boot/dtb/rk3588-bcm-ar3588rk-rknpu-full-v2.dtb
  append root=LABEL=rk2604root rootwait rw panic=10 cma=2048M usbcore.quirks=05e3:0620:k console=tty1
```

  Leave the previous entry, for example `fullv2` with `cma=512M`, directly below it. This board's U-Boot has no automatic fallback, so keep that older entry available. See [`configs/extlinux-26.04.conf`](configs/extlinux-26.04.conf) for the earlier 512 MiB example.

- **Qwen2.5-3B W8A8 on the NPU needs about 2942 MiB of contiguous memory**, more than `cma=2048M`, so it did not run. The runtime requested a single contiguous 3085697024-byte buffer. The same CMA limit applies to the stock driver. The 3B model still runs on the CPU.
- **Vulkan (`panvk`) is slower than the CPU and unstable for llama.cpp.** Runs lost the device or ran out of device memory, so Vulkan has no TTFT result. llama.cpp's OpenCL backend rejects Mali. That backend accepts Adreno and Intel GPUs only.
- **NPU models are W8A8, while llama.cpp models are 4-bit GGUF.** This compares the same base models, not identical quantization.
- **Takeaway:** with the patched driver, the NPU is close to the CPU's best text generation on Llama 1B (15.00 versus 20.00 tokens/s on the 4 A76 cores), and it is much faster at prompt reading and first token, at low temperatures (peak about 47 C). The CPU pinned to the 4 A76 cores stays a solid choice, including for bigger models like Qwen 3B.

### Reproducing the benchmarks

These commands let you check your own board against the numbers above. Where we did not keep the exact command that was used, the command is marked "for example" and is a reasonable equivalent, so your numbers may differ a little.

**NPU (ResNet18).** The NPU test used a small C program built against Rockchip's `rknn_api.h`, with the official ResNet18 RKNN model and a space shuttle sample image. It pins the model to each core in turn with `rknn_set_core_mask` and averages `rknn_run` over 2 seconds per core. The same test can be run with Rockchip's `rknn_model_zoo` ResNet18 example or with `rknn-toolkit-lite2` in Python. For example, with the toolkit lite:

```python
from rknnlite.api import RKNNLite
import numpy as np, time
from PIL import Image

rknn = RKNNLite()
rknn.load_rknn("resnet18_for_rk3588.rknn")
rknn.init_runtime(core_mask=RKNNLite.NPU_CORE_0)

img = np.expand_dims(np.array(Image.open("space_shuttle_224.jpg").resize((224, 224))), 0)
out = rknn.inference(inputs=[img])[0].flatten()
print("top class:", int(out.argmax()))

start = time.time()
n = 50
for _ in range(n):
    rknn.inference(inputs=[img])
print("avg ms:", (time.time() - start) * 1000 / n)
rknn.release()
```

Repeat with `RKNNLite.NPU_CORE_1` and `RKNNLite.NPU_CORE_2` to test the other cores. The model and image come from Rockchip's model zoo.

**GPU.** The GPU result came from a custom 5-second offscreen 1024x1024 render with pixel readback, not from a standard benchmark. For a standard offscreen check, for example:

```bash
sudo apt install -y glmark2-es2-drm
glmark2-es2-drm --off-screen --size 1024x1024
```

Check which driver is bound first:

```bash
readlink /sys/bus/platform/devices/fb000000.gpu/driver
```

Check OpenCL and Vulkan with:

```bash
clinfo
vulkaninfo --summary
```

`clinfo` is installed with `rk3588-board-support`. If `vulkaninfo` is missing, install it with `sudo apt install -y vulkan-tools`.

**CPU stress and temperatures.** The CPU test was 60 seconds of `stress-ng` on all 8 cores, with verification on. For example:

```bash
sudo apt install -y stress-ng
for z in /sys/class/thermal/thermal_zone*; do echo "$z $(cat $z/type) $(cat $z/temp)"; done   # idle
stress-ng --cpu 8 --verify --timeout 60s --metrics-brief
for z in /sys/class/thermal/thermal_zone*; do echo "$z $(cat $z/type) $(cat $z/temp)"; done   # after load
```

Temperatures are in thousandths of a degree Celsius, so `53000` means 53 C. To watch them during the test, run this in a second terminal:

```bash
watch -n 1 'paste /sys/class/thermal/thermal_zone*/type /sys/class/thermal/thermal_zone*/temp; cat /sys/devices/system/cpu/cpu*/cpufreq/scaling_cur_freq'
```

**NVMe.** The check measured an `hdparm` read and a direct read of 1 GiB. For example:

```bash
sudo hdparm -t /dev/nvme0n1
sudo dd if=/dev/nvme0n1 of=/dev/null bs=1M count=1024 iflag=direct
sudo apt install -y fio
sudo fio --name=read --filename=/dev/nvme0n1 --readonly --direct=1 --bs=1M --iodepth=32 --rw=read --runtime=30 --time_based
```

Reading the raw device is safe, but make sure the device name is the NVMe drive. Check the link speed with:

```bash
sudo lspci -vv | grep -E "^[0-9a-f:.]+ |LnkSta:"
```

**Video decode.** Hardware decoding was tested with GStreamer and the `v4l2codecs` plugin. For example, for HEVC:

```bash
sudo apt install -y gstreamer1.0-tools gstreamer1.0-plugins-bad gstreamer1.0-plugins-good
gst-inspect-1.0 | grep -i v4l2sl
gst-launch-1.0 filesrc location=hevc_1080p.mp4 ! qtdemux ! h265parse ! v4l2slh265dec ! fpsdisplaysink video-sink=fakesink sync=false
```

Swap the parser and decoder for the other codecs: `h264parse ! v4l2slh264dec` for H.264, and the matching `v4l2sl` decoder for AV1 and VP8 if `gst-inspect-1.0` lists one. For WebM clips such as VP8 and VP9, use `matroskademux` instead of `qtdemux`. For the software comparison, replace the hardware decoder with `avdec_h265` and measure CPU time with `time`.

### Known gaps and untested hardware

- The onboard EEPROM does not respond. Nothing answers on I2C3 at addresses `0x50` to `0x57`.
- The microphone input has not been verified with a real microphone.
- Mainline 7.0 lacks hardware VP9 decoding and hardware H.264 and HEVC encoding.
- Not tested yet on 26.04: a Wi-Fi card, an SD card, and the second Ethernet port (Realtek RTL8111) with a cable connected.
- Power draw has not been measured.

## Hardware reference and troubleshooting

| Problem | Cause | Fix |
| --- | --- | --- |
| Board does not boot from SD | The U-Boot ignored the Ubuntu card, and even with the eMMC loader blanked the boot ROM did not boot from SD (likely the slot's wiring or power). On the first 26.04 attempt, the SD card's ext4 filesystem also used features U-Boot 2017.09 cannot read | Write Linux directly to the eMMC over MaskROM |
| Ubuntu 24.04 (kernel 6.1) does not boot properly | Kernel and generic device trees do not match this board's wiring | Use the board's own device tree. The working 26.04 setup uses a mainline-style device tree ported from the board's own |
| Black screen | The board uses DisplayPort/eDP, and HDMI is disabled in its device tree | Use a DisplayPort monitor, try the other DisplayPort jack |
| Black screen on 26.04, no picture on DP1 | V0PLL stayed at 24 MHz, and so did the display clock sourced from it | Reparent `DCLK_VOP2_SRC` to GPLL ([fix 4](#4-display-clock-on-dp1)) |
| Solid green LED1, black screen, no network | Linux never reached the point of loading the Ethernet driver. LED1 shares GPIO3_B7 with the Ethernet PHY reset | Check the initrd modules and the ext4 features (see [Lessons](#lessons-from-the-first-ubuntu-2604--kernel-70-attempt-dec-30-2026)) |
| Network only works if plugged in at first setup | cloud-init configures only the port seen on first boot | netplan rule matching `e*` |
| Built-in Ethernet fails to start (5.10) | LED1 heartbeat on GPIO3 PB7, shared with the PHY reset | Disable the `leds` node in the device tree |
| NVMe: timeouts, `CSTS=0x1`, very slow boot | A bad SM2262 drive. ASPM, Gen2 and `pci=nomsi` did not change it | Replace the drive |
| NVMe missing after a warm reboot | The slot has no `vpcie3v3` regulator, so the drive is not reset | Cold power cycle |
| `pci=nomsi` | Did not help the NVMe and slowed the onboard Ethernet | Do not use it |
| U-Boot menu not visible | Menu does not show on the monitor | Only use boot changes that cannot stop the board booting, keep MaskROM recovery ready, use a [serial console](#serial-console) |
| USB ports do not enumerate on 26.04 | The USB PHY child ports are disabled by default in the mainline device tree | Enable `u2phy1_otg`, `u2phy2_host` and `u2phy3_host` ([fix 6](#6-usb)) |
| USB 3 hub reconnects periodically | A Genesys Logic GL3523 USB 3 hub disconnected and reconnected now and then (72 times in one boot) | Resolved on Ubuntu 26.04: USB 3 controller quirks (`snps,parkmode-disable-ss-quirk`, `snps,dis-u1-entry-quirk`, `snps,dis-u2-entry-quirk`), a udev rule setting `power/control=on`, and `usbcore.quirks=05e3:0620:k`. 0 drops, stable at 5 Gbps ([fix 6](#6-usb)) |
| GPU driver does not load on 26.04 | Missing Mali firmware, or `tyr` claiming the GPU | Install `linux-firmware-misc` and blacklist `tyr` ([fix 7](#7-gpu)) |
| Audio recording fails with `clear failed, reset txrx` | Bit clock and frame clock masters set to the codec | Set both masters to the CPU I2S ([fix 8](#8-audio)) |
| SSH broken after building the root filesystem | Wrong file ownership in the root filesystem | Fix owners, groups and permissions, and build in one `fakeroot` session ([fix 3](#3-file-ownership)) |

Other lessons:

- Change one thing at a time, and put every device tree change in a new DTB with a new boot entry, keeping the old entries.
- Rule out the hardware itself. A lot of time went into NVMe settings when the drive was faulty. Testing a suspect drive in another PC or a USB enclosure early would have saved time.
- Watch the LEDs, but do not rely on them. LED1 behaved differently in each failed boot, and later turned out to share a pin with the Ethernet PHY reset.
- Get a serial console before bootloader or kernel experiments. Blind testing hides where the boot stops.

## How the board boots

```mermaid
flowchart TD
    A[Power on] --> B[RK3588 boot ROM]
    B -->|valid loader at eMMC sector 64| C[First-stage loader on eMMC]
    B -->|no valid loader on eMMC| D{SD card bootable?}
    D -->|no, on this board| M[MaskROM over USB]
    C --> E[U-Boot 2017.09 on eMMC]
    E --> F[extlinux.conf]
    F --> G[Kernel 7.0.0-56-generic + custom initrd + custom DTB]
    G --> H[Ubuntu 26.04 root on eMMC]
    M -->|rkdeveloptool db loader| R[Read, write or restore eMMC]
```

Key points we learned about this boot chain:

- The boot ROM in the chip cannot be locked. It tries the eMMC first and only looks at the SD card if the eMMC has no valid loader.
- The eMMC runs Joshua Riek's U-Boot 2017.09 (`u-boot-radxa-rk3588`, built Aug 31 2024), the one that came with the Ubuntu 22.04 aio-3588l image, not the U-Boot that came with Android. It reads `extlinux.conf`, supports `fdtoverlays` and `devicetreedir`, but its boot menu does not appear on the display, and it has no automatic fallback.
- The vendor U-Boot adds its own boot arguments from the device tree `chosen` node (for example `earlycon` and `androidboot.fwver`) to the ones in `extlinux.conf`.
- The U-Boot menu never appeared on our monitor, so a broken default boot entry cannot be fixed from the console. Keep changes safe and keep the MaskROM route ready.

U-Boot load addresses:

| Variable | Address |
| --- | --- |
| `kernel_addr_r` | `0x00400000` |
| `kernel_addr_c` | `0x05480000` |
| `fdt_addr_r` | `0x08300000` |
| `ramdisk_addr_r` | `0x0a200000` |

## Serial console

A serial console shows exactly where a boot stops, and it lets you pick entries in the U-Boot menu, which never shows on the monitor. Get one before any bootloader or kernel experiments.

**Settings:** the RK3588 debug UART runs at 1,500,000 baud with 3.3 V logic.

**Two ways to get one:**

- A USB to TTL adapter with an FTDI FT232RL or CP2102N chip, set to 3.3 V. The older plain CP2102 is too slow for 1,500,000 baud.
- A Raspberry Pi 5's UART.

**Wiring**

| Adapter or Pi | Board |
| --- | --- |
| GND | GND |
| TX | RX |
| RX | TX |
| Power pins | Do not connect |

For a Raspberry Pi 5:

| Pi 5 pin | Function | Board |
| --- | --- | --- |
| Pin 6 | GND | GND |
| Pin 8 | GPIO14, TX | RX |
| Pin 10 | GPIO15, RX | TX |
| Any power pin | 3.3 V or 5 V | Do not connect |

```text
Adapter / Pi 5                 Board UART
-----------------              ----------
GND  (Pi pin 6)  ------------- GND
TX   (Pi pin 8)  ------------> RX
RX   (Pi pin 10) <------------ TX
power pins       (not connected)
```

TX and RX cross over: the adapter's transmit pin goes to the board's receive pin, and the other way round.

**Raspberry Pi 5 setup.** Enable the serial hardware (and disable the serial login shell) in `raspi-config`, add `dtparam=uart0=on` to `/boot/firmware/config.txt`, and reboot. A Pi on the network also lets you watch the console over SSH.

**Opening the console**

On the PC with a USB adapter:

```bash
sudo apt install -y picocom
picocom -b 1500000 /dev/ttyUSB0
```

On a Raspberry Pi 5:

```bash
picocom -b 1500000 /dev/ttyAMA0
```

Leave picocom with `Ctrl-A` then `Ctrl-X`. If the device is missing, check `ls /dev/ttyUSB*` or `dmesg | tail` after plugging in the adapter. Your user may need to be in the `dialout` group.

**What you should see.** With the console connected, power on the board. You should see the bootloader output, then the kernel messages, and finally a login prompt. If the boot stops, the last lines show where. On a failed boot, a solid green LED1 with a black screen means Linux never reached the point of loading the Ethernet driver, and the serial log shows why.

**Tips**

- Start the console before powering on the board, so you catch the first messages.
- If you see nothing or garbage, check that TX and RX are crossed, that GND is connected, and that the baud rate is 1500000.
- Use 3.3 V logic only. A 5 V adapter can damage the board.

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

### Fast recovery for extlinux.conf changes

This saved a lot of time. Before editing `extlinux.conf`:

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

## Safe updates

Most updates are safe. The risk is in the packages that control booting: a kernel or bootloader package can regenerate `/boot/extlinux/extlinux.conf` and wipe the custom entries, or replace device trees or the custom initrd.

### On Ubuntu 26.04

- The kernel packages are held, only to protect the custom initrd. The stock kernel itself boots fine.
- The custom initrd is also protected by `update_initramfs=no`, `dpkg` diversions on the tools and hooks that rebuild the initrd, and APT pins on `flash-kernel`, `u-boot-menu` and GRUB (see [fix 2](#2-custom-initrd)).
- Before updating, check the holds and simulate the upgrade:

```bash
  apt-mark showhold
  sudo apt update
  apt-get -s dist-upgrade | grep -E '^(Remv|Purg) |^Inst (linux-|u-boot|flash-kernel|grub)'
```

- Every device tree change gets a new DTB and a new `extlinux.conf` entry, with the older entries kept as fallbacks. Keep the fast `extlinux.conf` sector backup ready (see [Recovery](#fast-recovery-for-extlinuxconf-changes)).

**Testing a new kernel with a fallback entry.** The idea is to let kernel packages update without ever switching the default boot entry blindly:

1. A post-install hook in `/etc/kernel/postinst.d/` copies the new kernel and initrd into place, pairs them with the board's custom device tree, and adds a new, non-default entry to `extlinux.conf`. The current working entry stays the default and stays as a fallback.
2. The new kernel is tested by picking its entry once from the U-Boot menu over the [serial console](#serial-console). Without a UART, make the new entry the default only for one test boot, keep the known-good entry right below it, and have the fast `extlinux.conf` sector backup ready, so a failed boot can be undone over MaskROM in seconds.
3. Only after the new kernel passes checks (Ethernet, NVMe, GPU, NPU) is it promoted to the default entry, with the old one kept below it.

Testing with `kexec` (starting a new kernel straight from the running system) is not an option on the 5.10 vendor kernel, because it is built without `CONFIG_KEXEC`.

### On Ubuntu 22.04 (5.10)

These are the protections we set up on the earlier 22.04 system.

**1. Hold the boot-critical packages**

```bash
sudo apt-mark hold linux-image-5.10.0-1012-rockchip linux-image-rockchip \
  linux-modules-5.10.0-1012-rockchip linux-modules-extra-5.10.0-1012-rockchip \
  linux-headers-5.10.0-1012-rockchip linux-headers-rockchip linux-rockchip \
  linux-rockchip-headers-5.10.0-1012 rockchip-firmware u-boot-aio-3588l u-boot-menu \
  ubuntu-rockchip-settings ubuntu-rockchip-settings-server
apt-mark showhold
```

The kernel, U-Boot and boot-menu packages were held because U-Boot's boot menu does not appear on the display and it has no automatic fallback, and because a kernel package update could rewrite the boot menu and drop the custom device tree.

**2. Stop the boot menu from being regenerated**

In `/etc/default/u-boot`, set `U_BOOT_UPDATE="false"`. We also set `U_BOOT_FDT` to the custom Gen3 device tree and `U_BOOT_PARAMETERS` to our kernel parameters, and put the same parameters in `/etc/kernel/cmdline`, so even a manual rebuild would come out right. See [`configs/u-boot.default.snippet`](configs/u-boot.default.snippet).

**3. Keep custom device trees out of package folders**

We copied the custom DTBs to `/boot/dtbs-custom/` and pointed every `extlinux.conf` entry there, instead of the kernel package's device tree folder, which a package can overwrite.

```bash
ls -l /boot/dtbs-custom/
# rk3588-bcm-ar3588rk.dtb  rk3588-bcm-ar3588rk-v2.dtb  rk3588-bcm-ar3588rk-v3g3.dtb
```

**4. Backups to the NVMe**

The script `/usr/local/sbin/rk3588-backup` copies the root filesystem to `/data/backup/rootfs` with `rsync`, saves the boot configuration, device trees, `fstab`, netplan, APT settings and package lists in a timestamped `meta-` folder, and saves a read-only copy of the first 32 MiB of the eMMC (partition table and bootloader). It refuses to run if `/data` is not mounted or the filesystems are not the expected ones.

```bash
sudo rk3588-backup
```

An APT hook, `/etc/apt/apt.conf.d/05rk3588-backup`, runs `rk3588-backup --auto` before package changes, at most once every 24 hours. A failed backup never blocks APT. See [`configs/rk3588-backup`](configs/rk3588-backup) and [`configs/05rk3588-backup`](configs/05rk3588-backup).

Note: this backup lives on the NVMe in the same board. Keep the full MaskROM eMMC image on another computer as well.

**5. Automatic security updates, without reboots**

`/etc/apt/apt.conf.d/52rk3588-unattended-upgrades` turns on automatic security updates, blacklists the boot-critical packages, and disables automatic reboots. See [`configs/52rk3588-unattended-upgrades`](configs/52rk3588-unattended-upgrades).

**6. Dry run, then update**

Before upgrading, we simulated it and checked that nothing boot-related would be installed and nothing removed:

```bash
sudo apt update
apt-get -s dist-upgrade | grep -E '^(Remv|Purg) |^Inst (linux-|u-boot|flash-kernel|ubuntu-rockchip-settings)'
sudo apt-get -y -o Dpkg::Options::=--force-confold dist-upgrade
```

**Result:** all 262 updates installed, nothing was removed, and every check afterwards passed. The holds, the boot entries and the custom device trees were unchanged.

After updating, restart with a cold power cycle: `sudo poweroff`, unplug the power for a few seconds, then plug it back in.

## Updates

The signed RK3588 Board APT repository provides board-support updates for the BCM AR3588RK through Ubuntu's normal package tools. Install it with:

```bash
(d=$(mktemp -d) && trap 'rm -rf "$d"' EXIT && curl -fsSL -o "$d/rk3588-apt-source.deb" https://nokaangel.github.io/rk3588-guide/apt/pool/main/r/rk3588-apt-source/rk3588-apt-source_1.0.0_all.deb && sudo apt install -y "$d/rk3588-apt-source.deb" && sudo apt update && sudo apt install -y rk3588-board-support)
```

This first installs `rk3588-apt-source`, which adds the repository and its public signing key, and then installs `rk3588-board-support`. The signing key fingerprint is `BD04 E71C A987 C772 1798 46EF F2E5 6ACA A141 15D0`.

When a new version is published, check for updates and install them:

```bash
sudo apt update
apt list --upgradable
sudo apt upgrade
```

The `rk3588-board-support` package installs the device tree, the USB 3 hub power rule, driver blacklists for `tyr` and `rocket`, audio defaults and the eDP display watcher. It also pulls in the OpenCL and Vulkan userspace through its dependencies and recommended packages. OpenCL uses Ubuntu's `mesa-opencl-icd` package (Mesa's Rusticl driver) and needs no custom configuration files. The package restores its audio settings only if no saved ALSA state exists. It never changes the kernel, the initrd, kernel holds, APT pins, partitions or U-Boot, and it never reboots the board.

### Device tree boot entries

When the packaged device tree differs from the one used by the current default boot entry, the package installs it under a versioned name in `/boot/dtbs-custom/` and adds a new entry, such as `rk3588bsp-1.0.1`, directly after the current default. The current entry stays the default because this board's U-Boot has no automatic fallback. If the device tree is identical, no new entry is added. This is the case for version 1.0.0 on a board already using the final full-v2 device tree.

Both `/boot/extlinux/extlinux.conf` and `/extlinux/extlinux.conf` are backed up and updated together. If only one exists, only that one is updated. If they differ, the package updates `/boot/extlinux/extlinux.conf`, leaves `/extlinux/extlinux.conf` unchanged and prints a warning. Existing entries are never deleted.

To make a new entry the default, edit both files and change the `default` line to the new label, for example `default rk3588bsp-1.0.1`. To let future updates switch the default automatically, set the following in `/etc/default/rk3588-board-support`:

```text
RK3588_BSP_SET_DEFAULT=yes
```

With that setting, the new entry is placed above the previous default, which remains directly below it as a manual fallback. The boot configuration is replaced atomically, so its location on disk may change. Record the physical sectors and save a new [fast recovery backup](#fast-recovery-for-extlinuxconf-changes) after any update that changes `extlinux.conf`.

### Switching an existing eDP watcher to the packaged service

If `/etc/systemd/system/rk3588-edp-hpd.service` already exists, it overrides the packaged service. The package leaves the existing service and its binary alone. To switch to the packaged version:

```bash
sudo systemctl stop rk3588-edp-hpd.service
sudo systemctl disable rk3588-edp-hpd.service
sudo mkdir -p /var/backups/rk3588-board-support
sudo mv /etc/systemd/system/rk3588-edp-hpd.service /var/backups/rk3588-board-support/rk3588-edp-hpd.service.old
sudo systemctl daemon-reload
sudo systemctl enable --now rk3588-edp-hpd.service
```

After confirming that the display works, remove the old binary with `sudo rm /usr/local/sbin/rk3588-edp-hpd`.

### Removing the packages

```bash
sudo apt remove rk3588-board-support
```

Use `sudo apt purge rk3588-board-support rk3588-apt-source` to remove both packages and their configuration files. Neither removing nor purging edits the boot configuration or deletes device trees in `/boot/dtbs-custom/`, since the board may still boot from them. If you switched from the manually installed eDP watcher and want to go back to it, restore the saved service from `/var/backups/rk3588-board-support/` after removing the package. Keep the old `/usr/local/sbin/rk3588-edp-hpd` binary if you plan to do this.

### Publishing updates

New versions are published by rebuilding and signing the repository on the maintainer's own system. The private signing key is kept off GitHub. Only the signed packages, repository metadata and public key go into the `apt/` folder of this guide's repository. Boards see the new version at the next `sudo apt update`.

## FAQ

**Can I use the vendor kernel instead of mainline?**

Yes. Ubuntu 22.04 with the 5.10 vendor kernel worked well on this board (see [The journey](#the-journey-how-we-got-here)). The vendor kernel and Rockchip's MPP also provide hardware H.264 and HEVC encoding, which mainline 7.0 does not. Ubuntu 26.04 on the stock generic 7.0 kernel is the current recommended setup.

**Why is there no hardware H.264 or HEVC encoding, and no VP9 decoding?**

Mainline 7.0 only exposes the Hantro JPEG encoder, and it has no hardware VP9 decoder, so VP9 falls back to software. Hardware H.264 and HEVC encoding requires the Rockchip vendor kernel and MPP. The kernel also ignores 3 extra encoder cores, because it has no multi-core encoder support.

**How do I get board-support updates?**

Install `rk3588-board-support` from the signed APT repository, then use `sudo apt update && sudo apt upgrade`. The package also installs the OpenCL userspace. A new device tree is added as a separate boot entry and does not become the default unless you choose it. See [Updates](#updates).

**Does OpenCL work on Ubuntu 26.04?**

Yes. Mesa's Rusticl provides OpenCL 3.0 on the Mali-G610 and is enabled by default, so `RUSTICL_ENABLE` is not needed. Mesa does not provide fp64 compute or OpenGL ES 3.2, which was previously available through `libmali`. See [Benchmarks](#benchmarks-jan-1-2027).

**Can I update the kernel safely?**

Yes, with care. The kernel packages are held to protect the custom initrd, so do not remove those holds casually. Add a new kernel as a new, non-default `extlinux.conf` entry, keep the working entries as fallbacks, and test it over the serial console before making it the default. See [Safe updates](#safe-updates).

**What if it won't boot?**

Use MaskROM recovery (see [Recovery](#recovery-restoring-over-maskrom)). If only `extlinux.conf` changed, the fast sector restore writes back just those sectors in seconds. A full eMMC backup restores everything, including Android.

**Do Wi-Fi, the SD card and the second Ethernet port work?**

Not tested yet on 26.04. No Wi-Fi card was installed, no SD card was tested, and the second Ethernet port (Realtek RTL8111) was not tested with a cable connected. Earlier, SD card boot did not work on this board.

**How much power does it draw?**

Not measured yet.

## The journey: how we got here

This part is the record of how the board got from locked Android to Ubuntu 26.04. It keeps the commands, device tree changes, addresses and error messages from each step. The protections set up for updates on 22.04 are in [Safe updates](#safe-updates), and the problems and fixes are collected in [Hardware reference and troubleshooting](#hardware-reference-and-troubleshooting).

### Ubuntu 22.04 on the 5.10 vendor kernel

### Phase 1: Identify the board and back up the eMMC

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

**An earlier attempt.** A previous attempt had zeroed the start of the Android boot partition (sector 59392) and the recovery header. That stops Android from booting, but the U-Boot on the board still runs, and it did not boot from SD. If you find your board in that state, restoring those sectors from the backup brings Android back.

### Phase 2: The SD card route (failed)

**Goal:** boot Linux from a microSD card so the eMMC and Android stay untouched.

1. We wrote Ubuntu 24.04 Server for the Firefly AIO-3588L (kernel 6.1) to a microSD card:

   ```bash
   sudo umount /dev/sdX?* ; sudo wipefs -a /dev/sdX && sudo dd if=ubuntu-24.04-preinstalled-server-arm64-aio-3588l.img of=/dev/sdX bs=4M conv=fsync status=progress && sync
   ```

   Replace `/dev/sdX` with the card's real device.

2. With the card in the board, LED1 lit up green, which on this board usually means it did not boot. The board did not appear on the network or on USB. The U-Boot on the board stayed in control and did not hand off to the card. It appears to accept only cards in Rockchip's own factory format.

3. Next we blanked the first-stage loader on the eMMC (sectors 64 to 4760, about 2.4 MB) through MaskROM, so the boot ROM would skip the eMMC and try the SD card. The write read back as all zeros, and the rest of the eMMC was untouched.

4. After a power cycle with the card in, the board showed no lights at all. Plugged into the PC, it came up in plain MaskROM by itself. The boot ROM had looked at the SD card and rejected it, even though the card held a valid Rockchip loader in the right place. The likely cause is the SD slot itself, for example its wiring or its power switch, which the Android device tree shows is controlled by a GPIO. The large 238 GB card was a less likely factor.

**Result:** SD boot did not work on this board. We moved on to writing Linux directly to the eMMC.

### Phase 3: Ubuntu 24.04 on the eMMC (failed)

**Goal:** boot Linux from the eMMC, which the board always boots from.

#### Attempt 1: Ubuntu 24.04 with the Firefly AIO-3588L device tree

We wrote the Ubuntu 24.04 AIO-3588L image to the eMMC over MaskROM. The green light came on and then went off. The board was not in MaskROM, so the image's bootloader had started, but the monitor stayed black and the board never joined the network. The Ethernet jack showed only its orange light.

#### Attempt 2: Ubuntu 24.04 with the EVB4 device tree

The same image includes a device tree for Rockchip's RK3588 EVB4 reference board, which is the design this board's Android identifies as. We changed the boot config to load the EVB4 device tree and wrote the image again. This time LED1 stayed green, and there was still no network.

**Why it failed:** the board's Android runs Rockchip's 5.10 kernel with its own device tree. The 6.1 kernel and the generic device trees did not match how this board wires up power, Ethernet and display. Comparing the device trees showed that the generic one reset the Ethernet chip on the wrong pin, left the SD slot turned off, and sent video to the wrong output.

### Phase 4: Ubuntu 22.04 with the board's own device tree (worked)

**Goal:** use a kernel from the same family as the board's Android, with the board's own device tree.

#### What we used

- Joshua Riek's **Ubuntu 22.04 Server image for the AIO-3588L** (`ubuntu-22.04-preinstalled-server-arm64-aio-3588l.img`), kernel `5.10.0-1012-rockchip`, the same Rockchip 5.10 family as Android.
- The board's **own device tree**, taken from the Android boot image in the eMMC backup, with the Android `dtbo` overlay merged in. The overlay only carried reboot-mode settings, and the merged file was identical to the base device tree. We saved it as `rk3588-bcm-ar3588rk.dtb`.

#### Preparing the image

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

#### Writing it to the eMMC

Put the board in MaskROM, then:

```bash
./rkdeveloptool db ~/Downloads/rk3588-tools/rk3588_spl_loader_v1.15.113.bin
./rkdeveloptool wl 0 u2204-head.img
./rkdeveloptool wl 40960 u2204-root-bcm.img
```

The write took about 3 minutes. We read the device tree back from the board and confirmed it matched the prepared file.

Then unplug USB, connect Ethernet, plug the monitor into a DisplayPort jack, and power cycle the board. Give the first boot 2 to 3 minutes, because it resizes the filesystem and runs cloud-init.

**Result: it came up.** This was the first time Linux ran on this board. The default login for this image is `ubuntu` / `ubuntu`, and it asks you to set a new password.

### Phase 5: Getting on the network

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

### Phase 6: Fixing the built-in Ethernet port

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

### Phase 7: GPU and NPU

#### GPU (Mali-G610)

The kernel Mali driver was already present (`/dev/mali0`, kernel driver g18p0). We installed the firmware and the userspace driver from the image's repositories, plus `clinfo`:

```bash
sudo apt-get -y install mali-g610-firmware libmali-g610-x11
sudo apt-get install -y clinfo
clinfo
```

**Result:** OpenCL 3.0 on the Mali-G610, with 4 compute units and access to the full 8 GB of RAM, and a real compute job ran on it. Vulkan is not available with this driver, which only matters for some graphics applications.

#### NPU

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

### Phase 8: The M.2 NVMe slot

This took the longest, and the answer turned out to be simpler than it looked.

#### Symptoms with the first drive

After an NVMe drive was installed, the board booted very slowly. The drive was a Silicon Motion SM2262/SM2262EN controller. The kernel log showed:

- The PCIe link came up, and the drive was detected (`nvme nvme0: pci function 0000:01:00.0`).
- Admin setup worked, including a `missing or invalid SUBNQN field` message, which is harmless.
- The first real read timed out: `I/O ... timeout, aborting`, then `reset controller`.
- The reset failed too: `Device not ready; aborting reset, CSTS=0x1`.
- The drive was removed: `Removing after probe failure`, `unable to read partition table`.

Linux retried for minutes, which is why booting was so slow.

#### What we tried

| Change | Result |
| --- | --- |
| `pcie_aspm=off nvme_core.default_ps_max_latency_us=0` (power saving off) | Boot time dropped at first, but the drive still failed on a cold start |
| Limit the slot to PCIe Gen2 (`max-link-speed = <0x02>` on `pcie@fe150000`) | Link came up at Gen2, but the same timeout and `CSTS=0x1` |
| `pci=nomsi` boot entry (`l0v3`) | Same failure, and it slowed down the onboard Ethernet |

Other observations:

- After a warm reboot the drive did not link at all. The NVMe controller's device tree node has no `vpcie3v3` regulator (`no vpcie3v3 regulator found`), so the slot is not power cycled on reboot and the drive is not reset. **NVMe tests need a cold power cycle.**
- The drive reported a partition table larger than the drive, which hinted it might be in a bad state.
- Research found the same `CSTS=0x1` failure reported by others on RK3588 boards, so it is not unique to this board. The PCIe link trained cleanly with no errors, and the drive answered its setup commands, then locked up on its first real read and ignored resets. That pointed at the drive's own firmware.

#### The fix: a different drive

We installed a new M.2 drive, a 240 GB Transcend (SM2262 controller). It passed every read test with no errors, timeouts or resets, read at about 1.2 to 1.3 GB/s at Gen2, and its health report was clean. **The slot, its power and the PCIe link were fine all along. The first drive was bad.**

#### Setting up the new drive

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

#### Back to Gen3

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


### Moving to a newer kernel

After 22.04 was working, the next goal was a newer kernel and Ubuntu 26.04. The 5.10 vendor kernel only gets small fixes. Earlier attempts had shown that generic RK3588 device trees (Firefly, EVB4) do not boot this board, so the work was to port this board's own device tree. Two paths were considered:

| Path | Pros | Cons |
| --- | --- | --- |
| Rockchip vendor 6.1 kernel | Same code base as 5.10, so the NPU driver, Mali libraries and RKNN/RKLLM tools should carry over | Still a vendor kernel with limited long-term updates |
| Mainline kernel | Long-term upstream updates, open source Mali driver (`panthor`) with Vulkan through Mesa | The newer open source NPU driver is less mature. The device tree has to be written in upstream style |

The mainline path is the one that worked. Rockchip's RKNN NPU tools still run on it, because the setup uses Rockchip's `rknpu` driver as an out-of-tree module instead of the mainline `rocket` driver.

Replacing U-Boot was also considered, either with a newer Rockchip U-Boot built with the RK3588 EVB settings, or with mainline U-Boot, which pairs best with a mainline kernel. Both still need Rockchip's DDR (memory) initialization blob from `rkbin`. This was not needed: the existing U-Boot 2017.09 boots the stock 7.0 kernel through `extlinux.conf`. A failed U-Boot cannot permanently brick the board, because MaskROM is in the chip and the old bootloader can always be written back over USB (see [Recovery](#recovery-restoring-over-maskrom)).

### Lessons from the first Ubuntu 26.04 / kernel 7.0 attempt (Dec 30, 2026)

These notes come from the first real try at booting Ubuntu 26.04 with its generic 7.0 kernel. That attempt led to the working setup in [Ubuntu 26.04 LTS on the mainline 7.0 kernel](#ubuntu-2604-lts-on-the-mainline-70-kernel).

**The bootloader on the eMMC.** The board boots Joshua Riek's `u-boot-radxa-rk3588` (U-Boot 2017.09), the one that came with the Ubuntu 22.04 aio-3588l image. Its features and load addresses are listed in [How the board boots](#how-the-board-boots).

**Maximum kernel size.** Rockchip U-Boot 2017.09 sets `CONFIG_SYS_BOOTM_LEN` to 64 MiB, and a kernel over that size fails with `Image too large: increase CONFIG_SYS_BOOTM_LEN`. Ubuntu 26.04's generic 7.0 kernel `Image` is about 69.4 MiB, so at first we expected to need a smaller kernel or a newer U-Boot. That limit does not apply to the `extlinux.conf` (sysboot) boot path this U-Boot uses for the kernel. The stock Ubuntu generic 7.0 kernel boots unmodified, with no recompression and no custom kernel build, and normal kernel packages work.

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

**kexec is not available on 5.10.** The 5.10 vendor kernel is built without `CONFIG_KEXEC`, so kexec can't be used to test new kernels from the current system. New kernels have to be tested through the boot menu instead, which makes the [fast recovery trick](#fast-recovery-for-extlinuxconf-changes) and a [serial console](#serial-console) more important.

**Reading the LEDs.** A solid green LED1 with a black screen and no network means Linux never reached the point of loading the Ethernet driver. LED1 shares GPIO3_B7 with the Ethernet PHY reset, so it only changes once that driver takes over the pin.

**Fast recovery and serial console.** The fast `extlinux.conf` sector backup is described in [Recovery](#fast-recovery-for-extlinuxconf-changes), and the serial console setup in [Serial console](#serial-console). Before any more bootloader or kernel experiments, connect a serial console. Blind testing hides where the boot stops, and every failure above would have been much quicker to diagnose with boot messages on screen.

## Example files

| File | What it is |
| --- | --- |
| [`data/llm-benchmarks.csv`](data/llm-benchmarks.csv) | AI / LLM benchmark aggregates from Jan 2, 2027, including stock and patched NPU rows |
| [`patches/rknpu-0.9.8-dvfs-fix.patch`](patches/rknpu-0.9.8-dvfs-fix.patch) | Experimental `rknpu` 0.9.8 frequency and power-domain fix |
| [`configs/rk3588-bcm-ar3588rk-full-v2.dts`](configs/rk3588-bcm-ar3588rk-full-v2.dts) | Final device tree source for Ubuntu 26.04 on kernel 7.0 (`full-v2`) |
| [`configs/99-usb-hub-power.rules`](configs/99-usb-hub-power.rules) | udev rule keeping the USB 3 hub and the xHCI root hubs out of runtime power saving (26.04) |
| [`configs/extlinux-26.04.conf`](configs/extlinux-26.04.conf) | Example `extlinux.conf` entry for Ubuntu 26.04 on kernel 7.0 |
| [`configs/extlinux.conf`](configs/extlinux.conf) | Ubuntu 22.04 boot menu with the Gen3 default and fallbacks |
| [`configs/99-all-ports.yaml`](configs/99-all-ports.yaml) | netplan config for all wired ports |
| [`configs/fstab.snippet`](configs/fstab.snippet) | Root and `/data` mount lines |
| [`configs/u-boot.default.snippet`](configs/u-boot.default.snippet) | `/etc/default/u-boot` settings that stop boot menu regeneration |
| [`configs/kernel-cmdline`](configs/kernel-cmdline) | `/etc/kernel/cmdline` (22.04) |
| [`configs/dts-diffs.md`](configs/dts-diffs.md) | Device tree changes for the Ethernet fix and NVMe link speed (22.04) |
| [`configs/rk3588-backup`](configs/rk3588-backup) | Backup script |
| [`configs/05rk3588-backup`](configs/05rk3588-backup) | APT pre-invoke backup hook |
| [`configs/52rk3588-unattended-upgrades`](configs/52rk3588-unattended-upgrades) | Automatic security update settings |

Placeholders: `<ROOT-UUID>` and `<DATA-UUID>` stand for filesystem UUIDs, and `192.168.1.x` stands for the board's address.
