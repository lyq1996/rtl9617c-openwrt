# PT1570-H10-CU 2.5G radio tables

The default configuration uses the existing radio tables. To test the BB
and RF tables from the June 2026 OEM firmware, add this line to
`/etc/modules.conf` on an installed system and reboot.

```text
options rtw89_core pt1570_oem_2026_tables=1
```

If an `options rtw89_core` line already exists, add the option to that line.
The opt-in requires the PT1570-H10-CU 2.5G board compatible, the AP
variant, and RFE 54 for the RTL8852CE or RFE 50 for the RTL8192XBE.

The same per-device factory image supplies the radio calibration for
either table. After reboot, check the selected tables with:

```sh
dmesg | grep -F 'PT1570: June 2026 OEM RF tables'
```

Remove the option or set it to `0` and reboot to use the default tables
again. For an initramfs test, include the option in the image to apply
it at boot.
