# Xiaomi Redmi 8 (`xiaomi-olive`)

Snapdragon 439 (SDM439), Adreno 505, 720×1520 IPS (Ilitek ILI9881H TDDI),
3/4 GB RAM. 64-bit (aarch64). It uses the generic postmarketOS port
`qcom-msm89x7` (`linux-postmarketos-qcom-msm89x7`, 7.1.3), started by
[lk2nd](https://github.com/msm8916-mainline/lk2nd) (`lk2nd-msm8952`) from
the boot partition. Cheip OS lives on `userdata`.

Status: `port`, bring-up only. The mainline device tree
(`sdm439-xiaomi-olive.dts` in the msm89x7 kernel) is an early bring-up:
simple-framebuffer output, USB, Wi-Fi (wcn3620), ADSP/Venus, vibration,
IR LED, keys, eMMC and SD. There is **no panel node, no backlight, no
touchscreen, no charger or fuel gauge, no audio** yet, so nothing is
marked as working in `device.json`. See [Status](#status) for the plan.

## Install

Cheip OS replaces the ROM on the phone: everything on it is erased. Back
up first. Write only to `dtbo`, `boot` and `userdata`: never to `aboot`,
`sbl1`, `rpm`, `tz` or `modem`, which can brick the phone. Steps for the
installer are in [`install.json`](install.json). By hand:

1. Unlock the bootloader with Mi Unlock.
2. Get `lk2nd-msm8952.img` from the lk2nd releases (23.1 tested).
3. Get `dtbo-xiaomi-olive.img` from
   [armdebug/dtbo-lk2nd](https://github.com/armdebug/dtbo-lk2nd) (the
   minimal DTBO; without it the stock bootloader patches lk2nd's device
   tree with the stock overlay and refuses to start it).
4. Start fastboot: with the phone off, hold Volume Down + Power.
5. Write the DTBO, lk2nd and Cheip OS:

   ```
   fastboot flash dtbo dtbo-xiaomi-olive.img
   fastboot flash boot lk2nd-msm8952.img
   fastboot reboot                    # hold Volume Down: the lk2nd menu
   fastboot flash userdata xiaomi-olive.img
   fastboot reboot
   ```

Back to the stock ROM: flash a stock MIUI fastboot ROM for olive with Mi
Flash (it restores `dtbo`, `boot` and the rest).

## What's here

- [`device.json`](device.json): status and what works.
- [`install.json`](install.json): install steps for the installer.
- [`pkg/`](pkg): the `cheip-device-xiaomi-olive` package:
  - `shell.env`: the session settings. Today there is no render node
    (`/dev/dri/renderD128`), so the shell runs on `linuxkms-software`;
    once the display and the Adreno 505 work the same rule picks FemtoVG,
    then Skia OpenGL, as on the Redmi 4A. Scale factor 2 (360 points
    wide).
  - the post-install that turns on the services of the image
    (`cheip-shell`, `networkmanager`, `modemmanager`, `bluetooth`,
    `bluealsa`, `cheip-bootcheck`, `cheip-firmware`, `cheip-usb`).

## Status

Works (mainline bring-up in the generic kernel, not tested under Cheip
OS yet): eMMC and microSD, USB peripheral, Wi-Fi (wcn36xx / WCN3620),
vibration, IR LED, Volume Up/Down keys, ADSP and Venus.

Missing, in the order they should be brought up (see
[`docs/PORTING.md`](../../docs/PORTING.md)):

1. **Display and backlight.** Add a mainline panel node for the ILI9881H
    720×1520 video-mode panel (init sequence and timings are in the
    vendor tree, `dsi-panel-ili9881h-hdplus-video_c3i.dtsi`), the DSI
    output on SDM439, and the KTD3137 backlight on `i2c 5-0037`. Other
    olive units ship Novatek NT36525B or FocalTech FT8006S panels
    (`dsi-panel-nvt36525b-hdplus-video_c3i.dtsi`,
    `dsi-panel-ft8006s-hdplus-video_c3i.dtsi`).
2. **Touch.** Ilitek TDDI touch on SPI3.0 (reset GPIO 64, IRQ GPIO 65,
    10 MHz). The vendor node is `sdm439-ctp-olive.dtsi`; a mainline
    driver for the SPI TDDI part is still needed.
3. **Charging and battery.** PMI632 charger and fuel gauge with the
    olive battery profile (`sdm439-pmi632-olive.dtsi`,
    `pmi632-olive.dtsi`).
4. **GPU.** Adreno 505 (a5xx) with the a530 microcode.
5. **Audio.** The SDM439 internal codec plus the AW87519 speaker
    amplifier on `i2c 2-0058` (`sdm439-audio-olive.dtsi`).
6. **Modem**, camera, sensors, suspend.

Hardware of the porting unit (read with `adb` from the ROM that was on
it before, and from the vendor device tree):

- Touch: `ILITEK_TDDI` on SPI3.0; panel variant `ilitek_spi@00`
  (ILI9881H); reset GPIO 64, IRQ GPIO 65.
- Backlight: KTD3137 on `i2c 5-0037`.
- Speaker amplifier: AW87519 on `i2c 2-0058`.
- IR LED: `ir-spi` on SPI6.0.
- Battery: 5000 mAh (`qcom,olive-swd-5000mah`), PMI632 charger.
- Partition layout: eMMC, non-dynamic; `boot` mmcblk0p52, `dtbo`
  mmcblk0p39, `userdata` mmcblk0p62, `system` mmcblk0p59.

The vendor kernel source is
[MiCode/Xiaomi_Kernel_OpenSource](https://github.com/MiCode/Xiaomi_Kernel_OpenSource)
branch `olive-q-oss` (GPL); its `arch/arm64/boot/dts/qcom/` has the
complete olive device tree to port from. Vendor blobs are not committed
here.

## Notes for the image build

lk2nd starts the kernel through extlinux from the boot partition inside
the image, so `pmbootstrap export` gives the `qcom-msm89x7.img` image but
no `boot.img`. As for the Redmi 4A (`xiaomi-rolex`), lk2nd comes from the
lk2nd releases and the minimal DTBO from `armdebug/dtbo-lk2nd`, so the
port image workflow's `boot.img` step has to be skipped for this device.
