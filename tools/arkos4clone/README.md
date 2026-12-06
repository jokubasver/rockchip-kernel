# ArkOS4Clone kernel package

`build.sh` builds `clone_defconfig` out of tree and lays the result out
exactly like the ArkOS4Clone OS repository: `dist` holds only
`boot/dArkOS` and `rootfs/dArkOS` files, at the paths the OS uses. The OS
keeps its 4.4 kernel; each 5.10 file goes in a `5.10` folder next to the
4.4 file it stands in for, and the DTB selector picks one kernel.

```
tools/arkos4clone/build.sh --os ../arkos4clone
```

`--os` defaults to `../arkos4clone` next to this repository. Each console
folder in its `boot/dArkOS/consoles` gets the 5.10 DTB of the same name as
its 4.4 DTB; the build fails if this kernel does not build one of them.

The source tree must be clean of in-tree builds (no `.config`,
`include/config` or `arch/arm64/include/generated`), or Kbuild refuses `O=`.
Uncommitted changes are built but flagged in `build.json`.

## Updating the OS repository

`dist` drops straight in. The module directory keeps its name between
builds, so replace it rather than copying over it, or modules removed from
the kernel stay behind:

```
rm -rf ../arkos4clone/rootfs/dArkOS/usr/lib/modules/5.10.*-arkos4clone
cp -a out/arkos4clone/dist/. ../arkos4clone/
```

## Output (`out/arkos4clone`)

| Path | Contents |
| --- | --- |
| `dist/boot/dArkOS/consoles/kernel/5.10/Image` | the kernel |
| `dist/boot/dArkOS/consoles/<console>/5.10/<dtb>` | the DTB each OS console folder uses |
| `dist/boot/dArkOS/consoles/dtbo/5.10/rk3326-oc-voltage.dtbo` | overclock voltage overlay for this kernel |
| `dist/rootfs/dArkOS/usr/lib/modules/<release>/` | stripped modules, depmod run |
| `extra/dtbs/` | every RK3326 DTB, including ones no console folder uses |
| `extra/modules-<release>.tar.gz` | the same modules as a tarball |
| `extra/kernel.config`, `extra/System.map` | build configuration and symbols |
| `extra/build.json`, `extra/SHA256SUMS` | release, commit, compiler and counts; checksums of `dist` |

The release is `<version>-arkos4clone` (for example `5.10.252-arkos4clone`),
which names the module directory. `LOCALVERSION=-test1` in the environment
appends to it, for test builds that must not clash with an installed release.

## Battery gauge

The RK817 battery uses the standard Rockchip gauge, `rk817_battery.c`. The
ArkOS4Clone gauge and its `rk817_gauge=` parameter are gone: a
`rk817_gauge=arkos4clone` left in `boot.ini` does nothing, and
rk817-calibrationd does not start, as its unit needs the ArkOS4Clone gauge's
`rk817_calibration` attribute.

At its first boot the gauge sets FCC, the full charge capacity, back to the
DT `design_capacity` once (`fcc A -> B mAh, saved ... counter ...`), scaling
the saved capacity and the counter with it so the percentage does not jump.
The ArkOS4Clone gauge shrank FCC at power offs under load, down to 2263 mAh
on an R36S clone whose cell gives about 2650 mAh, and this gauge never
raises it. The PMIC's 0xA7 register, which nothing else uses, records that
it happened.

Below `power_off_thresd` under load for a minute, or 50 mV below it at
once, the gauge powers the system off cleanly (`battery V mV at I mA: below
T mV, power off, dsoc N%`); before, nothing did, and the system ran until
the cell could no longer hold it up. `rk817_battery.lowpwr_poweroff=0`
turns this off. Under a game's load on the R36S clone's 0.3 Ohm cell this
comes with up to about 40 % of the charge still in the cell, which a menu
or a lighter game could have used.
