# Post-install hardware checks and patches

The [linux-gaokun support table](https://github.com/right-0903/linux-gaokun) lists USB, USB-PD and USB-C DisplayPort Alt Mode as working, and notes possible UCSI PPM initialization issues for DP. These are observations from one GK-W7X (BIOS 2.18) with local kernels. Results depended on the port, plug orientation and connection order.

## Capture a baseline

Record the kernel release, DTS/DTB revision, left or right port, plug orientation and charger state. The commands below show USB speed and driver, disk registration, Type-C partners, DRM status and EDID, and monotonic kernel timestamps. Run the last command before plugging or unplugging and stop it with Ctrl+C. A sysfs glob may return no match when the device is absent.

~~~sh
uname -r
lsusb -t
lsblk -o NAME,TRAN,MODEL,SIZE,MOUNTPOINTS
ls -l /sys/class/typec/
grep -H . /sys/class/drm/card*-DP-*/status
wc -c /sys/class/drm/card*-DP-*/edid
sudo journalctl -kf -o short-monotonic
~~~

## Diagnose by symptom

| Observation | Next check |
| --- | --- |
| USB disk appears briefly and disappears | Compare 480M/5000M and driver in `lsusb -t` with `lsblk`. Look for re-enumeration, reset or `HC died`. Confirm a read separately after disk enumeration. |
| HDMI attach produces no Type-C partner | Compare with an empty USB-A adapter on the same port. We observed detach notifications without corresponding reattach notifications. In some failures a direct UCSI query also reported disconnected. |
| Partner appears but EDID is empty | Check whether the EC reported right-port DP state and HPD high arrived. Disconnecting the charger with HDMI still attached restored the update and video in some runs and failed in others. |
| EDID is present but LG reports no signal | Compare AUX lane status, link training timeouts (`-110`), and EC/QMP orientation. We captured a failure with EC `REVERSE` and QMP `NORMAL`, then working output after a same-orientation reattach with both values matching. |
| A connection remains after HDMI detach | Check partner removal, HPD low and EDID clearing to zero bytes separately. Also compare `lsusb -t`; stale USB state can remain even when DRM has detached. |

Record first attach and same-orientation reattach separately, then repeat with the plug flipped 180 degrees. Compare timestamps along the Type-C → EC DP state → HPD → AUX/EDID → link training → visible video path. Change one cable at a time.

## Patch references

- **Project PR #9 · merged** — Changed the left USB0 HS PHY PLL supply (`vdda-pll-supply`) from L6D to L9D. The L6D test lost xHCI; in one matched L9D test the disk re-enumerated at 480 Mbps and passed a 32 KiB direct read. The first connection still dropped once. Mainline DTS already used L9D at the time, so check the source of the DTB actually in use. [PR #9](https://github.com/right-0903/linux-gaokun/pull/9)
- **Linux xHCI RFC** — Reports the controller becoming unresponsive after the `USB3_ONLY` transition and asks about further instrumentation. [RFC](https://lore.kernel.org/r/CA+m4KrAQZeEUL68dwJnVpO_ftJSS1ed86_XgnbW1g=EN=xKRcA@mail.gmail.com/)
- **Linux A/B/C v1 · submitted, merge unverified** — A handles short EC I²C transfers and invalid PAN ACK bit indices. B distinguishes empty EC updates from errors and handles deferred per-connector updates. C forwards HPD low on physical detach and applies orientation before switching to DP. Local testing still found first attaches that produced no Type-C partner. [A](https://lore.kernel.org/r/CA+m4KrC5=QzYthdWOyeJy68OrgTCrKdYFRovD3vRC+V26NkqGw@mail.gmail.com/) · [B](https://lore.kernel.org/r/CA+m4KrA14J-3ovbau1EGjvwc1R4Maya3wzqD+n-_khotDhcRFQ@mail.gmail.com/) · [C](https://lore.kernel.org/r/CA+m4KrCtvNdz8o0abjKONb0Ys78VPk54egzCDydpvgyZs0pWuQ@mail.gmail.com/)

## Correct display orientation, but touch clusters in a corner

The Himax SPI coordinate range can be wrong even when the display layout is correct. Rebuilding the DTB for the `venusdec2` trial omitted an earlier correction. Touch clustered toward the lower right. The live DT had X/Y sizes of `25600/16000`, and `evtest` reported multitouch maxima of `15999/25599`.

- Locate the touchscreen with `grep -i -A8 himax /proc/bus/input/devices` and inspect `ABS_MT_POSITION_X/Y` in `sudo evtest /dev/input/eventN`. Event numbers can change between boots.
- The verified DTB for this unit uses `touchscreen-size-x = <2560>` and `touchscreen-size-y = <1600>` on the Himax SPI node. Keep the axis swap and inversion properties. The expected maxima after the swap are `1599/2559`.
- Recheck both values with each DTB rebuild and test all four corners in a trial boot. If the display orientation itself changes, inspect the GDM and user-session layouts separately.

This range applies to the Himax SPI driver used by our Arch test kernel and the Ubuntu-based easy-for-gaokun build. The original linux-gaokun DKMS driver uses its own `25600 × 16000` coordinate range. For a modular driver, check the bound module with `readlink -f /sys/bus/spi/devices/spi0.0/driver/module`. We closed the DTS-only PR after confirming the driver-specific difference. [Original driver change](https://github.com/right-0903/linux-gaokun/commit/de126d3a886d9a790dc18c0f54d690b3a4607137) · [PR #10](https://github.com/right-0903/linux-gaokun/pull/10)
