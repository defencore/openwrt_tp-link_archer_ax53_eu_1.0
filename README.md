# OpenWrt 25.12.4 for TP-Link Archer AX53 (EU) v1.0

This bundle adds a draft OpenWrt 25.12.4 board port for TP-Link Archer AX53
(EU) v1.0 / IPQ5018 + QCN6122.

It is arranged like `openwrt_rbmetalg-52shpacn`:

- `files/` is copied over an OpenWrt source tree.
- `patches/*.patch` are applied with `patch -p1`.

The DTS is based on OpenWrt 25.12.4 IPQ5018 board files and TP-Link's
published `Archer AX53_V1_GPL` archive. It is not hardware validated.

## Files

- `files/target/linux/qualcommax/files/arch/arm64/boot/dts/qcom/ipq5018-tplink-archer-ax53-v1.dts`
- `patches/01-ipq50xx-image.patch`
- `patches/02-ipq50xx-network.patch`
- `patches/03-ath11k-caldata.patch`
- `patches/04-ipq50xx-upgrade.patch`
- `patches/05-ipq-wifi.patch`
- `patches/06-ipq50xx-leds.patch`

## Apply to OpenWrt

```sh
cd /home/ubuntu/openwrt
ax53=/path/to/openwrt_tp-link_archer_ax53_eu_1.0

cp -r "$ax53/files/." .

for p in "$ax53"/patches/*.patch; do
	patch -p1 < "$p"
done

find . -name '*.rej'
```

The last command must print nothing.

## Configure and build

```sh
cd /home/ubuntu/openwrt
./scripts/feeds update -a
./scripts/feeds install -a

cat > .config <<'EOF'
CONFIG_TARGET_qualcommax=y
CONFIG_TARGET_qualcommax_ipq50xx=y
CONFIG_TARGET_qualcommax_ipq50xx_DEVICE_tplink_archer-ax53-v1=y
EOF

make defconfig
make target/linux/clean
make -j"$(nproc)"
```

Expected images are under:

```text
bin/targets/qualcommax/ipq50xx/
```

## Flashing notes

The generated `openwrt-qualcommax-ipq50xx-tplink_archer-ax53-v1-squashfs-sysupgrade.bin`
is an OpenWrt sysupgrade image. It is meant for flashing from OpenWrt, for
example with LuCI or:

```sh
sysupgrade -n /tmp/openwrt-qualcommax-ipq50xx-tplink_archer-ax53-v1-squashfs-sysupgrade.bin
```

Do not upload this `sysupgrade.bin` to the stock TP-Link web interface. TP-Link
stock firmware for AX53 v1 uses signed vendor images (`*_sign.bin`) and rejects
plain OpenWrt sysupgrade images with a generic upload/upgrade error.

Initial installation from stock firmware still needs a validated install path,
such as serial/TFTP/initramfs boot or another device-specific recovery/exploit
method. The build also produces `initramfs-uImage.itb`, which is the safer image
to test first when booting OpenWrt without writing NAND.

### Stock firmware telnet path

There is a possible no-UART path through stock firmware command execution,
similar to the AX80 v1 EU method described here:

- https://forum.openwrt.org/t/tp-link-ax80-v1-eu-enable-telnet-to-install-openwrt-without-uart/247036
- https://github.com/aaronsvk/CVE-2022-30075/blob/main/tplink.py
- https://openwrt.org/inbox/toh/tp-link/archer_ax53_eu_1.0
- https://www.exploit-db.com/exploits/51677

This is not the stock TP-Link web UI accepting OpenWrt. It uses a vulnerable
stock firmware config import path to run a command, starts telnet, then uses the
router shell. On AX80 the forum method first downgrades to a vulnerable vendor
firmware via TP-Link recovery. AX53 v1 has not been validated with this method,
and newer vendor firmware may already be patched.

The OpenWrt wiki AX53 page notes a separate AX53-specific shell-access route:
`Archer AX53(RU)_V1_221019.zip` plus Exploit-DB 51677 / CVE-2023-1389. That PoC
is an unauthenticated web command injection example, not the same config-import
method as `tplink.py`. Treat both approaches only as ways to start a temporary
shell. The known stock flash layout is recorded in
`docs/stock-layout-reference.md`.

Safe first test, without writing flash:

```sh
python3 tplink.py -t 192.168.0.1 -p '<admin-password>' -b
```

Inspect the decrypted config produced by the script. If the DDNS interface is
not `internet`, patch the script command template to use the interface name from
the config, for example `wan`. The WAN link should be up because the payload is
triggered through the DDNS service.

Then try starting telnet:

```sh
python3 tplink.py -t 192.168.0.1 -p '<admin-password>' -c '/usr/sbin/telnetd -l /bin/login.sh'
telnet 192.168.0.1
```

### Install from an existing stock shell

This path is for the case where a root shell is already available on stock
firmware. It is still experimental and should be tested only when UART recovery
or vendor recovery back to stock is available.

Do not write the whole `sysupgrade.bin` to flash. It is a tar archive. Extract
its `kernel` and `root` payloads on a PC first:

```sh
mkdir -p ax53-openwrt
tar -xf openwrt-qualcommax-ipq50xx-tplink_archer-ax53-v1-squashfs-sysupgrade.bin -C ax53-openwrt
ls -lh ax53-openwrt/sysupgrade-tplink_archer-ax53-v1/kernel \
       ax53-openwrt/sysupgrade-tplink_archer-ax53-v1/root
```

Copy those two files to the router `/tmp`. Stock firmware may not run SSH, so a
plain HTTP server from the PC is often simpler. Replace `192.168.0.2` below
with the PC address reachable from the router.

```sh
cd ax53-openwrt/sysupgrade-tplink_archer-ax53-v1
python3 -m http.server 8000
```

On the router shell:

```sh
cd /tmp
wget http://192.168.0.2:8000/kernel -O kernel
wget http://192.168.0.2:8000/root -O root
wc -c kernel root
```

Before writing, confirm the active slot and save diagnostics:

```sh
cat /proc/cmdline
cat /proc/mtd
ubinfo -a
fw_printenv > /tmp/fwenv-before-openwrt.txt
```

The OpenWrt wiki stock dump showed stock booting from `ubi.mtd=rootfs`, with an
inactive `rootfs_1` partition. The script below writes only the inactive slot.
It stops if the active slot cannot be detected. This destroys the inactive
vendor firmware slot.

```sh
set -e

for c in ubidetach ubiformat ubiattach ubimkvol ubiupdatevol ubinfo fw_printenv fw_setenv; do
	command -v "$c" >/dev/null 2>&1 || { echo "Missing required tool: $c"; exit 1; }
done

active="$(tr ' ' '\n' < /proc/cmdline | sed -n 's/^ubi.mtd=//p' | head -n1)"
case "$active" in
	rootfs)
		target="rootfs_1"
		tp_boot_idx="1"
		boot_part="2"
		;;
	rootfs_1)
		target="rootfs"
		tp_boot_idx="0"
		boot_part="1"
		;;
	*)
		echo "Unknown active slot: $active"
		exit 1
		;;
esac

echo "active=$active target=$target"

mtdnum="$(grep "\"$target\"" /proc/mtd | sed 's/^mtd\([0-9]*\):.*/\1/')"
[ -n "$mtdnum" ] || { echo "Cannot find MTD partition $target"; exit 1; }

for d in /sys/class/ubi/ubi[0-9]*; do
	[ -f "$d/mtd_num" ] || continue
	if [ "$(cat "$d/mtd_num")" = "$mtdnum" ]; then
		ubidetach -m "$mtdnum"
	fi
done

ubiformat "/dev/mtd$mtdnum" -y
ubiattach -m "$mtdnum"

ubidev="$(
	for d in /sys/class/ubi/ubi[0-9]*; do
		[ -f "$d/mtd_num" ] || continue
		[ "$(cat "$d/mtd_num")" = "$mtdnum" ] && basename "$d"
	done | head -n1
)"
[ -n "$ubidev" ] || { echo "Cannot attach UBI on $target"; exit 1; }

ksize="$(wc -c < /tmp/kernel)"
rsize="$(wc -c < /tmp/root)"

ubimkvol "/dev/$ubidev" -N kernel -s "$ksize"
ubimkvol "/dev/$ubidev" -N rootfs -s "$rsize"
ubimkvol "/dev/$ubidev" -N rootfs_data -m

kvol="$(
	for v in /sys/class/ubi/${ubidev}_*; do
		[ -f "$v/name" ] || continue
		[ "$(cat "$v/name")" = kernel ] && basename "$v"
	done | head -n1
)"
rvol="$(
	for v in /sys/class/ubi/${ubidev}_*; do
		[ -f "$v/name" ] || continue
		[ "$(cat "$v/name")" = rootfs ] && basename "$v"
	done | head -n1
)"

[ -n "$kvol" ] && [ -n "$rvol" ] || { echo "Cannot find new UBI volumes"; exit 1; }

ubiupdatevol "/dev/$kvol" -s "$ksize" /tmp/kernel
ubiupdatevol "/dev/$rvol" -s "$rsize" /tmp/root
ubinfo "/dev/$ubidev" -a
```

Only after all writes succeed, switch boot to the flashed slot. TP-Link
Qualcomm devices commonly use either `tp_boot_idx` or `boot_part`; check which
one exists in `fw_printenv` and use that one. If neither variable exists, stop
and use UART/U-Boot instead of guessing.

```sh
if fw_printenv tp_boot_idx >/dev/null 2>&1; then
	fw_setenv tp_boot_idx "$tp_boot_idx"
elif fw_printenv boot_part >/dev/null 2>&1; then
	fw_setenv boot_part "$boot_part"
	fw_printenv boot_part_ready >/dev/null 2>&1 && fw_setenv boot_part_ready 3
	fw_printenv auto_recovery >/dev/null 2>&1 && fw_setenv auto_recovery yes
else
	echo "No known TP-Link boot slot variable found; not changing boot slot"
	exit 1
fi

sync
reboot
```

After reboot, OpenWrt should answer on `192.168.1.1`. First boot checks:

```sh
ssh root@192.168.1.1
dmesg | grep -Ei 'ubi|mtd|rootfs|realtek|rtl|mdio|dsa|ath11k'
cat /proc/mtd
ubinfo -a
```

Do not copy the AX80 `ubirmvol`, `ubimkvol`, or `ubiupdatevol` commands to AX53.
AX80 v1 is a different MediaTek/Filogic platform; AX53 v1 is Qualcomm IPQ5018
with SMEM/UBI partitioning.

### TFTP initramfs boot

This has not been validated on real AX53 v1 hardware yet. Treat it as the
expected U-Boot flow for testing the port without writing NAND.

TP-Link button-triggered TFTP recovery is not the same thing as booting
initramfs. Recovery modes commonly download an image and write it to flash, and
may still require a TP-Link-signed/factory image. To boot OpenWrt only in RAM,
use the serial console and run TFTP commands from the U-Boot prompt.

Requirements:

- 3.3 V UART adapter connected to the router serial header: GND, TX, RX only.
  Do not connect the adapter VCC pin.
- Serial terminal at `115200 8N1`.
- Ethernet from the router to a PC running a TFTP server.
- PC static address, for example `192.168.1.2/24`.
- `openwrt-qualcommax-ipq50xx-tplink_archer-ax53-v1-initramfs-uImage.itb` in
  the TFTP root.

At the U-Boot prompt, use the addresses printed by `printenv` if they differ.
Common Qualcomm/OpenWrt examples use `0x44000000` as the load address:

```text
setenv ipaddr 192.168.1.1
setenv serverip 192.168.1.2
tftpboot 0x44000000 openwrt-qualcommax-ipq50xx-tplink_archer-ax53-v1-initramfs-uImage.itb
bootm 0x44000000
```

If U-Boot defines `loadaddr`, this variant is cleaner:

```text
printenv loadaddr
tftpboot ${loadaddr} openwrt-qualcommax-ipq50xx-tplink_archer-ax53-v1-initramfs-uImage.itb
bootm ${loadaddr}
```

After OpenWrt initramfs boots, do not immediately flash. First collect hardware
state:

```sh
dmesg | grep -Ei 'ipq|nss|mdio|realtek|rtl|dsa|ath11k|q6|ubi|smem|gpio'
cat /proc/mtd
fw_printenv ethaddr wifi0 wifi1
ip link
```

Only after the boot log, MTD layout, switch, MAC addresses, and radios look sane,
copy the sysupgrade image to `/tmp` and flash from the initramfs system:

```sh
scp openwrt-qualcommax-ipq50xx-tplink_archer-ax53-v1-squashfs-sysupgrade.bin root@192.168.1.1:/tmp/
ssh root@192.168.1.1
sysupgrade -n /tmp/openwrt-qualcommax-ipq50xx-tplink_archer-ax53-v1-squashfs-sysupgrade.bin
```

## Current hardware assumptions

- SoC: Qualcomm IPQ5018, profile `config@mp03.3`.
- External radio: QCN6122, OpenWrt `ipq5018-qcn6122.dtsi`.
- NAND: 128 MiB SPI-NAND, SMEM partitions, rootfs in UBI.
- OpenWrt wiki stock dump shows `rootfs` and `rootfs_1` as `0x02a00000`
  bytes each, mapped as `IMAGE_SIZE := 43008k`.
- WAN is modeled as `dp1` on internal GE PHY address 7.
- LAN is modeled as a Realtek RTL8367S-family DSA switch using the Linux
  `realtek,rtl8365mb` binding, MDIO1 address `0x1c`, reset GPIO 39, SGMII CPU
  port 6 to `dp2`.
- The OpenWrt wiki vendor DTB dump lists a QCA83xx switch, but the inspected
  board has a Realtek RTL8367S package. The physical marking is treated as the
  source of truth for the switch model.
- LED/button GPIOs match the OpenWrt wiki vendor DTB dump:
  reset GPIO 14, Wi-Fi/WPS GPIO 16, LEDs 10/11/12/13/22/32/33.

## Validate before flashing broadly

- Confirm the board is Archer AX53 v1. AX53 v2 is different.
- Confirm `cat /proc/mtd` matches SMEM names and active rootfs slot.
- Check Realtek RTL8367S/rtl8365mb switch probe, CPU port 6 vs 7, and LAN order
  in boot logs.
- Check WAN mapping; `dp1` is modeled as the internal GE PHY at MDIO address 7,
  while the external LAN switch is behind `dp2`.
- Check `fw_printenv ethaddr wifi0 wifi1`.
- Check whether board-specific BDF files for
  `ipq-wifi-tplink_archer-ax53-v1` are needed at runtime.
- Check LED polarity and names under `/sys/class/leds`.

Useful first boot commands:

```sh
dmesg | grep -Ei 'ipq|nss|mdio|realtek|rtl|dsa|ath11k|q6|ubi|smem|gpio'
cat /proc/mtd
fw_printenv ethaddr wifi0 wifi1
ip link
ls -l /sys/class/leds
```

---

**NOT TESTED**