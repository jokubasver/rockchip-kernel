# ArkOS4Clone kernel package

`build.sh` builds `clone_defconfig` out of tree and lays the result out
exactly like the ArkOS4Clone OS repository: `dist` holds only
`boot/dArkOS` and `rootfs/dArkOS` files, at the paths the OS uses. The OS
keeps its two 4.4.189 kernels and their DTBs; the Image of this kernel goes
in the `5.10.252` folder of `consoles/kernel/`, its DTBs in the `5.10.252`
folder of `consoles/dtb/`, and the DTB selector picks one kernel.

```
tools/arkos4clone/build.sh --os ../arkos4clone
```

`--os` defaults to `../arkos4clone` next to this repository. For every DTB in
`boot/dArkOS/consoles/dtb/4.4.189/` of the OS repository the dist
tree gets a matching DTB in `boot/dArkOS/consoles/dtb/5.10.252/`.
The build fails if any matching DTB is missing.

The compiler is pinned to Linaro GCC 6.3.1 (`6.3-2017.05`), the one the
releases use; `build.sh` stops if it finds another. It looks in
`/opt/toolchains/gcc-linaro-6.3.1-2017.05-x86_64_aarch64-linux-gnu` first, then
for `aarch64-linux-gnu-gcc` in `PATH`; `CROSS_COMPILE` overrides both. Modules
only load reliably on a kernel built by the same compiler, so never mix them.
`ANY_COMPILER=1` skips the check for test builds.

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
| `dist/boot/dArkOS/consoles/kernel/5.10.252/Image` | the kernel |
| `dist/boot/dArkOS/consoles/dtb/5.10.252/<dtb>` | one DTB per console |
| `dist/boot/dArkOS/consoles/dtb/5.10.252/dtbo/rk3326-oc-voltage.dtbo` | overclock voltage overlay for this kernel |
| `dist/rootfs/dArkOS/usr/lib/modules/<release>/` | stripped modules, depmod run |
| `extra/dtbs/` | every RK3326 DTB, including boards outside the OS menu |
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

## Keys of the `rockchip,key` node

The 4.4 kernel of these consoles has `rk_keys.c` for the `rockchip,key`
node of a DT: GPIO keys and ADC keys on the first entry of `io-channels`,
the ADC values tunable at runtime
(`adc_value_<label>` under `/sys/devices/platform/<node>/`) and
`repeat-delay-ms` / `repeat-period-ms`. This tree had no driver for the
node, so its DTBs described ADC keys as `adc-keys` (thresholds in
microvolts) where the 4.4 DTBs use `rockchip,key` (raw values). The driver
is here now: `drivers/input/keyboard/rk_keys.c`,
`CONFIG_KEYBOARD_ROCKCHIP=y` in `clone_defconfig`. It is the 4.4 driver
with the API of 5.10 (`timer_setup()`, `devm_iio_channel_get()`, a
`remove` that returns an `int`) and two corrections: the key capabilities
and the repeat delays are set before the input device is registered (in
4.4 the delays were never applied, as they were written only if autorepeat
was enabled before the device tree was read), and a probe without a wake
up key no longer passes an uninitialised flag to `device_init_wakeup()`.
The drivers that call `rk_send_power_key()` and `rk_send_wakeup_key()` had
the empty stubs of `rk_keys.h`; with the driver in the kernel they send
the keys, as on 4.4.

The DT of the E6 has the node of its 4.4 DT in both kernels: its volume
keys share SARADC channel 2 with the ADC keys of the joypad. Not run on a
device yet.
