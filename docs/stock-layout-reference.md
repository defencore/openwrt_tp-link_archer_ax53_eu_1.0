# TP-Link Archer AX53 v1 stock layout reference

This is the baseline extracted from the available stock shell dump / OpenWrt
wiki page. Use it as the reference for the install-from-stock-shell flow.

## Stock boot command line

```text
ubi.mtd=rootfs root=mtd:ubi_rootfs rootfstype=squashfs rootwait swiotlb=1
```

This means the captured stock boot was running from the `rootfs` slot, leaving
`rootfs_1` as the inactive slot.

## MTD layout

```text
dev:    size   erasesize  name
mtd0: 00080000 00020000 "0:SBL1"
mtd1: 00080000 00020000 "0:MIBIB"
mtd2: 00040000 00020000 "0:BOOTCONFIG"
mtd3: 00040000 00020000 "0:BOOTCONFIG1"
mtd4: 00100000 00020000 "0:QSEE"
mtd5: 00040000 00020000 "0:DEVCFG"
mtd6: 00040000 00020000 "0:CDT"
mtd7: 00080000 00020000 "0:APPSBLENV"
mtd8: 00140000 00020000 "0:APPSBL"
mtd9: 00100000 00020000 "0:ART"
mtd10: 00080000 00020000 "0:TRAINING"
mtd11: 02a00000 00020000 "rootfs"
mtd12: 02a00000 00020000 "rootfs_1"
mtd13: 00840000 00020000 "tp_data"
mtd14: 00440000 00020000 "radio"
mtd15: 00080000 00020000 "data"
mtd16: 0038f940 0001f000 "kernel"
mtd17: 012c5000 0001f000 "ubi_rootfs"
mtd18: 0064c000 0001f000 "tp_data"
mtd19: 0026c000 0001f000 "radio"
```

## Notes

- `rootfs` and `rootfs_1` are both `0x02a00000`, so the OpenWrt image profile
  uses `IMAGE_SIZE := 43008k`.
- The vendor DTB dump lists a QCA83xx switch, but the inspected board has a
  Realtek RTL8367S package. The DTS therefore uses the Linux
  `realtek,rtl8365mb` binding.
- Before writing from stock shell, only the active slot must be checked again
  with `/proc/cmdline`, because the active/inactive slot can differ between
  devices or after recovery/downgrade.
