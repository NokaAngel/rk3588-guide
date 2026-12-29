# Device tree changes

Diffs of the decompiled custom device trees (`dtc -I dtb -O dts`). Phandle values are shown as stored in the binary.

## v1 to v2: limit NVMe to PCIe Gen2 and disable the LED that shares the Ethernet PHY reset pin

```diff
--- rk3588-bcm-ar3588rk.dts
+++ rk3588-bcm-ar3588rk-v2.dts
@@ pcie@fe150000 (PCIe 3.0 x4, the M.2 NVMe slot) @@
-		max-link-speed = <0x03>;
+		max-link-speed = <0x02>;
@@ leds @@
 	leds {
+		status = "disabled";
 		compatible = "gpio-leds";
 		phandle = <0x493>;
 
 		work {
 			gpios = <0x10c 0x0f 0x00>;
 			linux,default-trigger = "heartbeat";
```

The `work` LED (LED1) uses GPIO3 PB7, and so does the reset line of the built-in Ethernet PHY:

```dts
/* ethernet@fe1c0000 (gmac1) */
snps,reset-gpio = <0x10c 0x0f 0x01>;
snps,reset-active-low;
```

## v2 to v3g3: put the NVMe slot back to PCIe Gen3

```diff
--- rk3588-bcm-ar3588rk-v2.dts
+++ rk3588-bcm-ar3588rk-v3g3.dts
@@ pcie@fe150000 (PCIe 3.0 x4, the M.2 NVMe slot) @@
-		max-link-speed = <0x02>;
+		max-link-speed = <0x03>;
```

The LED node stays disabled in v3g3, so the Ethernet fix is kept.
