# Pi 4 Stratum 1 NTP Server on Trixie (Uputronics GPS/RTC HAT)

Last updated: 2026-12-11

## Overview

This guide takes a freshly flashed Raspberry Pi OS Lite (Trixie) on a Raspberry Pi 4 Model B to a working Stratum 1 NTP server. Do the steps in order, and pass each step's check before moving on.

**End state:** chrony is disciplined by the HAT's PPS pulse on GPIO18. gpsd supplies NMEA for the coarse time, and public NTP pools act as a sanity check and fallback. The Pi serves time to your LAN, and the HAT's RV3028 RTC holds time across reboots. On this build, the clock holds about 100–230 ns RMS against PPS (see [Results on this build](#results-on-this-build)).

| Item | Assumed |
| --- | --- |
| Board | Raspberry Pi 4 Model B (built on 8 GB; any RAM size works), wired Ethernet |
| HAT | Uputronics GPS/RTC HAT: u-blox M8 receiver, RV3028 RTC, PPS on GPIO18 |
| Mounting | HAT seated directly on the Pi's header. A defective GPIO header extender caused intermittent serial, I2C and power faults on this build. |
| Antenna | Active GPS antenna with a clear view of the sky |
| OS | Raspberry Pi OS Lite 64-bit (Trixie), SSH enabled, a sudo user |
| LAN | `192.168.1.0/24` in the examples; replace it with your subnet |

**Design choices:**

- chrony reads the PPS pulse directly from the kernel (`/dev/pps0`). gpsd only supplies NMEA over shared memory, which avoids gpsd/chrony start-order problems.
- Bluetooth is turned off so the Pi 4's full UART, not the clock-dependent mini UART, drives GPIO14/15.
- The receiver's settings are re-applied at every boot, because the HAT can't store them permanently.
- Performance tuning is a separate, optional last step, applied only after the base setup works.

## Step 1: Prepare the base system

Update the system, install the timing packages, and make sure nothing else is managing the clock.

**1. Update and install the packages.**

```bash
sudo apt update && sudo apt full-upgrade -y
sudo apt install -y chrony gpsd gpsd-clients gpsd-tools pps-tools i2c-tools util-linux-extra setserial
```

Installing chrony removes `systemd-timesyncd`. On Trixie, `hwclock` comes from `util-linux-extra`, which some images already include.

**2. Confirm timesyncd is gone.**

```bash
systemctl is-active systemd-timesyncd
```

It should print `inactive`. If it prints `active`, run `sudo systemctl disable --now systemd-timesyncd`.

**3. Give the Pi a fixed address.** A DHCP reservation on your router is the simplest way. Your LAN clients will point at this IP.

**4. Reboot.**

```bash
sudo reboot
```

**Check before moving on:** `systemctl is-active chrony` prints `active`.

## Step 2: Free the GPIO serial port

The HAT's receiver talks to the Pi over the UART on GPIO14/15, so the Linux serial console has to release that port.

**1. Turn off the serial console in raspi-config.** Run `sudo raspi-config`, then go to Interface Options → Serial Port.

- "Would you like a login shell to be accessible over serial?" → **No**
- "Would you like the serial port hardware to be enabled?" → **Yes**

Exit without rebooting, since Step 3 reboots.

**2. Check `cmdline.txt`.**

```bash
cat /boot/firmware/cmdline.txt
```

The file is a single line, and it must not contain `console=serial0,115200`, `console=ttyAMA0,115200` or `kgdboc=ttyAMA0,115200`. If one is there, remove just that entry and leave the rest of the line alone, including `console=tty1`.

**3. Stop any login prompt on the port.**

```bash
sudo systemctl disable --now serial-getty@ttyAMA0.service
```

If it reports that the unit doesn't exist or isn't loaded, that's fine.

**4. Stop the Bluetooth modem service.** On a Pi 4, Bluetooth uses the full UART on GPIO14/15 by default. Step 3 turns Bluetooth off to free that UART, so disable the service that starts the modem:

```bash
sudo systemctl disable --now hciuart
```

If it reports that `hciuart.service` doesn't exist, that's fine. Current images may not ship it, and the `disable-bt` overlay in Step 3 is what actually frees the UART. This guide assumes the time server doesn't need Bluetooth.

## Step 3: Enable the UART, PPS and RTC in config.txt

These lines put the full UART on GPIO14/15 and turn on the PPS input and the HAT's RTC. The Pi 4 has no RTC of its own, so the HAT's RTC becomes `rtc0`.

**1. Back up the file, then edit it.**

```bash
sudo cp /boot/firmware/config.txt /boot/firmware/config.txt.orig
sudo nano /boot/firmware/config.txt
```

**2. Add this block at the very end of the file.**

```ini
[all]
# --- GPS/PPS time server ---
# Full PL011 UART on GPIO14/15 -> /dev/ttyAMA0 (Bluetooth off)
enable_uart=1
dtoverlay=disable-bt
# Uputronics TIME PULSE on GPIO18 -> /dev/pps0
dtoverlay=pps-gpio,gpiopin=18
# I2C bus for the HAT's RV3028 RTC (address 0x52)
dtparam=i2c_arm=on
dtoverlay=i2c-rtc,rv3028,wakeup-source,backup-switchover-mode=3
```

`disable-bt` turns off Bluetooth, so the full UART moves from the Bluetooth chip to GPIO14/15 as `/dev/ttyAMA0`. Without it, the GPIO pins get the mini UART (`ttyS0`), whose speed follows the CPU clock, which is bad for GPS. The leading `[all]` keeps an earlier model filter, such as `[cm4]`, from swallowing these lines. `backup-switchover-mode=3` lets the RV3028 run from the HAT's supercaps when the power drops.

**3. Load the I2C device driver.** `dtparam=i2c_arm=on` turns the bus on, but `i2cdetect` also needs the `i2c-dev` module. Enabling I2C in raspi-config adds it for you. Editing `config.txt` by hand doesn't.

```bash
echo i2c-dev | sudo tee /etc/modules-load.d/i2c-dev.conf
```

**4. Reboot.**

```bash
sudo reboot
```

**If `/dev/ttyAMA0` doesn't appear after the reboot,** or `ls -l /dev/serial0` points to `ttyS0`, the `disable-bt` line isn't in effect. Make sure the block is at the very end of the file, then reboot again.

Performance options such as `force_turbo=1` and `nohz=off` come later, in Step 9.

## Step 4: Check the hardware layer

Confirm the Pi can see the serial port, the PPS pulse and the RTC before configuring any software. Every later step depends on these.

**1. The device files exist.**

```bash
ls -l /dev/ttyAMA0 /dev/pps0 /dev/rtc0
```

All three should be listed. `/dev/ttyAMA0` and `/dev/pps0` exist even with no HAT attached, so the next three checks are what prove the HAT is connected.

**2. The receiver is sending NMEA.** The datasheet default is 9600 baud, but a receiver that has been configured before may already run at 115200. This build's did.

```bash
sudo systemctl stop gpsd.socket gpsd 2>/dev/null
sudo stty -F /dev/ttyAMA0 raw 9600 -echo
sudo timeout 5 cat /dev/ttyAMA0
```

You should see lines starting with `$GNRMC`, `$GNGGA` and similar. Garbage means the baud rate doesn't match, so try `115200` in place of `9600`. If nothing prints at all, count the bytes instead, because data at the wrong speed can be invisible:

```bash
sudo timeout 5 cat /dev/ttyAMA0 | wc -c
```

If you get `0` at both 9600 and 115200, the receiver isn't powered. See Troubleshooting.

**3. The PPS pulse is arriving.**

```bash
sudo ppstest /dev/pps0
```

You should get one `source 0 - assert ...` line per second. Press Ctrl+C to stop. The pulse only starts once the receiver has a fix, when the HAT's time-pulse LED blinks once a second. On u-blox firmware 3.00 or later, this can take up to 12.5 minutes from a cold start, even though a position fix usually comes within 30 seconds.

**4. The GPS and RTC are on the I2C bus.**

```bash
sudo i2cdetect -y 1
```

You should see `42` (the GPS) and `UU` at `52`. `UU` means the RV3028 driver has claimed the RTC. If `i2cdetect` can't open `/dev/i2c-1`, the `i2c-dev` module from Step 3 isn't loaded yet. Run `sudo modprobe i2c-dev`.

**Check before moving on:** all four checks pass. If one fails, find it under Troubleshooting before going further.

## Step 5: Configure gpsd

gpsd reads the receiver's NMEA output and passes the time to chrony through shared memory. In this setup gpsd only supplies the coarse time, and chrony reads the PPS pulse itself.

**1. Replace `/etc/default/gpsd`.**

```bash
sudo tee /etc/default/gpsd >/dev/null <<'EOF'
START_DAEMON="true"
USBAUTO="false"
DEVICES="/dev/ttyAMA0"
GPSD_OPTIONS="-n -r"
EOF
```

`-n` (`--nowait`) makes gpsd read the receiver without waiting for a client, which chrony needs. `-r` (`--badtime`) keeps it publishing time even without a current fix.

`/dev/pps0` isn't listed, because chrony reads it directly. There's no `--speed` option, so gpsd detects the baud rate on its own. Step 6 explains why that matters.

**2. Enable and start gpsd.**

```bash
sudo systemctl enable --now gpsd.socket gpsd
sudo systemctl restart gpsd
```

**3. Watch for a fix.**

```bash
cgps -s
```

Wait for `3D FIX` in the Status field, then press `q`. `gpsmon` shows the same data in more detail.

**Check before moving on:** `cgps` shows `3D FIX` and the time field is ticking.

## Step 6: Tune the u-blox receiver

Set the receiver to 115200 baud and the stationary dynamic model. The faster serial speed shortens the NMEA delay, and the stationary model suits an antenna that never moves.

**1. Find the receiver's protocol version.**

```bash
ubxtool -p MON-VER | grep -i protver
```

Note the number after `PROTVER=`, then set it for the commands that follow. This build reports `18.00`. Until it's set, ubxtool prints a "protVer is 10.00" warning.

```bash
export UBXOPTS="-P 18.00"
```

`export` only lasts for the current shell, so set it again in a new session.

**2. Apply the settings.**

```bash
ubxtool -S 115200     # serial speed
sleep 10              # give gpsd time to re-sync at the new speed
ubxtool -p MODEL,2    # stationary dynamic platform model
ubxtool -p SAVE       # keep the settings in battery-backed RAM
```

**3. Confirm gpsd followed the change.** `gpsmon` should show 115200 in its header, and `cgps -s` should still show `3D FIX`.

**Why gpsd isn't locked to 115200:** the HAT has no EEPROM for receiver settings. Uputronics says settings must be sent at power-up or saved to battery-backed RAM, which the supercaps keep alive. After a long power cut, the receiver can come back at 9600 baud with default settings. gpsd detects the baud rate on its own, so time keeps flowing, and item 4 puts the settings back at every boot.

**4. Re-apply the settings at every boot.** The receiver can't store them permanently, so this unit sends them each time the Pi starts. If the settings are still in place, it changes nothing. Use your own `PROTVER` number:

```bash
sudo tee /etc/systemd/system/ubx-reapply.service >/dev/null <<'EOF'
[Unit]
Description=Re-apply u-blox receiver settings (115200 baud, stationary model)
After=gpsd.service
Wants=gpsd.service

[Service]
Type=oneshot
Environment="UBXOPTS=-P 18.00"
ExecStartPre=/bin/sleep 20
ExecStart=/usr/bin/ubxtool -S 115200
ExecStart=/bin/sleep 10
ExecStart=/usr/bin/ubxtool -p MODEL,2
ExecStart=/usr/bin/ubxtool -p SAVE

[Install]
WantedBy=multi-user.target
EOF
sudo systemctl daemon-reload
sudo systemctl enable --now ubx-reapply.service
```

The 20-second wait gives gpsd time to find the receiver at whatever speed it came up at. `journalctl -u ubx-reapply` should show the unit finishing without errors.

**Check before moving on:** `gpsmon` shows 115200 and a fix.

## Step 7: Configure chrony

chrony uses NMEA from gpsd to number the seconds and the kernel PPS pulse to mark exactly where each second starts. Public pools act as a sanity check.

**1. Back up the default file.**

```bash
sudo cp /etc/chrony/chrony.conf /etc/chrony/chrony.conf.orig
```

**2. Replace the contents of `/etc/chrony/chrony.conf` with this.** Change `allow` to your subnet. On a new build, start with `offset 0.090` on the `SHM 0` line and tune it in item 4. `0.059` is this build's tuned value.

```ini
# --- Reference clocks ---
# Coarse time from gpsd (NMEA via shared memory); only numbers the PPS seconds
# offset: tuned for this build at 115200 baud (start at 0.090 on a new build)
refclock SHM 0 refid GPS poll 8 precision 1e-1 offset 0.059 delay 0.2 noselect
# PPS straight from the kernel, paired with the GPS seconds above
refclock PPS /dev/pps0 lock GPS maxlockage 2 poll 4 refid kPPS precision 1e-7 prefer

# --- Internet servers: sanity check and fallback ---
pool 0.pool.ntp.org iburst minpoll 5 maxpoll 5 polltarget 16 maxdelay 0.030 maxdelaydevratio 2 maxsources 6
pool 1.pool.ntp.org iburst minpoll 5 maxpoll 5 polltarget 16 maxdelay 0.030 maxdelaydevratio 2 maxsources 6

# --- Clock control ---
makestep 1 3
maxupdateskew 100.0
rtcsync
lock_all
leapseclist /usr/share/zoneinfo/leap-seconds.list

# --- Serving the LAN ---
allow 192.168.1.0/24
ratelimit interval 1 burst 16 leak 2
dscp 48

# --- Standard Debian paths ---
confdir /etc/chrony/conf.d
sourcedir /etc/chrony/sources.d
keyfile /etc/chrony/chrony.keys
driftfile /var/lib/chrony/chrony.drift
ntsdumpdir /var/lib/chrony
logdir /var/log/chrony
log tracking measurements statistics refclocks
```

Notes on this file:

- There's no `hwtimestamp *` line, because the Pi 4's Ethernet doesn't support hardware timestamping.
- `allow` limits the server to your LAN.
- `leapseclist` reads the leap-second list from tzdata. If chrony logs that it can't read the list, use `leapsectz right/UTC` instead. On Trixie that may also need `sudo apt install tzdata-legacy`.
- Debian's `sourcedir /run/chrony-dhcp` line is left out, so NTP servers advertised by your router's DHCP are ignored.

**3. Restart chrony and watch the sources.**

```bash
sudo systemctl restart chrony
watch -n 2 chronyc sources -v
```

Within a few minutes, `kPPS` should be marked `*`. Allow at least 15 minutes for the offset to settle below a millisecond.

**4. Check the NMEA offset (optional, after about an hour).** Run `chronyc sourcestats` and find the `GPS` row. The GPS refclock only adds a sample every 256 seconds (`poll 8`), so wait until `NP` is 8 or more. Before that, its `Offset` and `Std Dev` are noise. The `Offset` column is in `us` (microseconds) or `ms`, so read the unit.

- **GPS offset within about ±20 ms:** leave it alone. PPS supplies the precision, and NMEA only has to pick the right second.
- **Further off:** add the GPS offset to the current `offset` value on the `refclock SHM 0` line. A GPS offset of −41 ms at `offset 0.090` means changing it to `offset 0.049`. Restart chrony with `sudo systemctl restart chrony`, not a reboot, and check again after another hour. If the offset moves away from zero, go the other way.
- **Expect it to wander.** The NMEA delay moves several ms between restarts and after CPU tuning. On this build it went from −41 ms to +1.3 ms, +9.9 ms and then about −7 ms across two adjustments. Tune once or twice, then leave it.
- **Ignore the pool servers here.** They often all sit a few milliseconds off PPS while agreeing closely with each other. That pattern comes from uneven upload and download delay on your Internet connection, not from a PPS error. On this build they ranged from −4.6 ms to +0.2 ms over a single day. Trust `kPPS`.

To change the value without opening an editor (the example changes 0.049 to 0.059):

```bash
sudo sed -i '/^refclock SHM 0/s/offset 0\.049/offset 0.059/' /etc/chrony/chrony.conf
grep '^refclock SHM 0' /etc/chrony/chrony.conf
sudo systemctl restart chrony
```

**Check before moving on:** `chronyc tracking` shows `Reference ID` ending in `(kPPS)` and `Stratum : 1`.

## Step 8: Set up the HAT's RTC

Once chrony is locked to PPS, write the correct time into the RV3028 and have the Pi read it back at boot. Then the clock is right from the start of a reboot, before GPS has a fix. chrony's `rtcsync` line keeps the RTC updated from then on.

**No `/dev/rtc0`?** Skip this step until I2C works, and don't remove fake-hwclock. The server runs fine without the RTC. The clock just starts from the last shutdown time until GPS or NTP corrects it.

**1. Confirm `rtc0` is the HAT's RTC.**

```bash
cat /sys/class/rtc/rtc0/name
```

The output should mention `rv3028`. If it doesn't, the RTC overlay from Step 3 didn't load. Check `dmesg | grep -i rtc`.

**2. Remove fake-hwclock.** The real RTC replaces it. If apt says it isn't installed, that's fine, because current images may not include it.

```bash
sudo apt purge -y fake-hwclock
```

**3. Write the system time to the RTC and read it back.**

```bash
sudo hwclock --systohc --utc
sudo hwclock -r
```

If `hwclock -r` returns an ioctl "Invalid argument" error, the RTC has never been set. Use this instead:

```bash
sudo hwclock --systohc --noadjfile --utc --verbose && sudo hwclock -r
```

`hwclock -r` printing about a second behind `date` is normal. hwclock waits for the RTC's next second to tick over before it reads. It shows local time, but the RTC stores UTC.

**4. Load the RTC time at boot.** This unit sets the system clock from the RTC at boot, without relying on udev's `hwclock-set` helper script. It waits up to 10 seconds for `/dev/rtc0`, then sets the system clock before chrony starts.

```bash
sudo tee /etc/systemd/system/rtc-hctosys.service >/dev/null <<'EOF'
[Unit]
Description=Set system clock from the HAT RTC (rtc0)
DefaultDependencies=no
After=systemd-udevd.service systemd-remount-fs.service
Before=time-set.target chrony.service
Wants=time-set.target

[Service]
Type=oneshot
ExecStartPre=/bin/sh -c 'for i in $(seq 1 100); do [ -e /dev/rtc0 ] && exit 0; sleep 0.1; done; exit 1'
ExecStart=/usr/sbin/hwclock --rtc=/dev/rtc0 --hctosys --utc

[Install]
WantedBy=sysinit.target
EOF
sudo systemctl daemon-reload
sudo systemctl enable rtc-hctosys.service
```

**5. Test it.** Reboot, then check how far chrony had to correct the clock at startup:

```bash
journalctl -b -u chrony | grep -i "wrong by"
```

If the RTC loaded, any correction is a fraction of a second. A jump of minutes or years means the boot unit didn't run.

**Check before moving on:** `journalctl -b -u rtc-hctosys` shows the unit finished without errors, and `sudo hwclock -r` is within about a second of `date`.

## Step 9: Optional tuning

Get Steps 1–8 stable first. Then apply these one at a time, rebooting and checking `chronyc tracking` after each. They trade power and heat for steadier timing, so use a case with a fan or a good heatsink. On this build they cut the RMS offset from about 540 ns to 110–230 ns.

**1. Keep the CPU at full speed.** Add this to the `[all]` block in `/boot/firmware/config.txt`:

```ini
force_turbo=1
```

Once it has warmed up, check the temperature and throttling:

```bash
vcgencmd measure_temp
vcgencmd get_throttled
```

Under about 70–75 °C with `throttled=0x0` is fine. The Pi 4 starts throttling at 80 °C. This build settled at 63–67 °C with no throttling. If `vcgencmd` isn't found, `cat /sys/class/thermal/thermal_zone0/temp` reports millidegrees.

**2. Use the performance CPU governor.** This systemd unit sets it at every boot:

```bash
sudo tee /etc/systemd/system/cpu-performance.service >/dev/null <<'EOF'
[Unit]
Description=Set CPU governor to performance
After=raspi-config.service

[Service]
Type=oneshot
ExecStart=/bin/sh -c 'for g in /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor; do echo performance > "$g"; done'

[Install]
WantedBy=multi-user.target
EOF
sudo systemctl daemon-reload
sudo systemctl enable --now cpu-performance.service
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
```

The last command should print `performance`.

**3. Turn off tickless idle.** `nohz=off` is a kernel option, so it goes in `cmdline.txt`. The `sed` command adds it to the end of the single line:

```bash
sudo cp /boot/firmware/cmdline.txt /boot/firmware/cmdline.txt.orig
sudo sed -i '1 s/$/ nohz=off/' /boot/firmware/cmdline.txt
```

After the next reboot, `cat /proc/cmdline` should include `nohz=off`.

**4. Turn off Wi-Fi** if the Pi is on wired Ethernet. If you're connected over Wi-Fi, skip this, or you'll lose SSH after the reboot. Bluetooth is already off from Step 3. Add this to the `[all]` block in `config.txt`:

```ini
dtoverlay=disable-wifi
```

**5. Request low-latency serial.** Add this udev rule:

```bash
echo 'ACTION=="add", SUBSYSTEM=="tty", KERNEL=="ttyAMA0", RUN+="/usr/bin/setserial /dev/ttyAMA0 low_latency"' | sudo tee /etc/udev/rules.d/gps.rules
```

The Pi's UART driver may not support this flag. If `sudo setserial /dev/ttyAMA0 low_latency` returns an error, delete the rule.

**6. Reboot and compare.** Keep a change only if the RMS offset in `chronyc tracking` improves or holds steady. Compare after a couple of hours, not straight away. Right after a reboot, the RMS figure still includes the startup corrections and reads high. This build showed 440 µs at first, then settled to 110 ns.

## Step 10: Final checks and pointing clients at it

After about an hour of running, every row below should look like the right-hand column.

| Command | What good looks like |
| --- | --- |
| `chronyc tracking` | `Reference ID` ends in `(kPPS)`, `Stratum : 1`, RMS offset under about 1 µs |
| `chronyc sources -v` | `kPPS` marked `*`; pool servers within a few milliseconds |
| `sudo ppstest /dev/pps0` | One pulse per second, no timeouts |
| `cgps -s` | `3D FIX` |
| `sudo hwclock -r` | Within about a second of `date` |
| `chronyc clients` | Your LAN machines, once they start syncing |

A one-line snapshot to save and compare later:

```bash
vcgencmd measure_temp && vcgencmd get_throttled && chronyc sourcestats && chronyc tracking
```

**Point a LAN client at the Pi.** On another chrony machine, add a sources file, replacing the IP with your Pi's:

```bash
echo 'server 192.168.1.50 iburst minpoll 4 maxpoll 4' | sudo tee /etc/chrony/sources.d/pi-stratum1.sources
sudo chronyc reload sources
chronyc sources
```

The Pi should show up as stratum 1, marked `*` or `+`.

Add the Pi alongside any existing local time servers instead of replacing them. With two local stratum 1 servers, chrony can check one against the other, and three let it outvote a bad one. For devices you can't configure one by one, hand out the Pi's IP as the NTP server over DHCP (option 42), if your router supports it.

## Results on this build

Measured with `chronyc tracking` and `chronyc sourcestats` on a Pi 4 Model B (8 GB) with the Uputronics HAT, once each stage had settled.

| Metric | After Step 7 | After Step 9 |
| --- | --- | --- |
| RMS offset | 542 ns | 110–232 ns |
| System time vs PPS | 375 ns | 55–126 ns |
| Skew | 0.013 ppm | 0.002–0.014 ppm |
| `kPPS` Std Dev | 820 ns – 1.2 µs | 130–225 ns |
| CPU temperature | — | 63–67 °C, `throttled=0x0` |
| `GPS` (NMEA) offset | −41 ms at `offset 0.090` | about −7 ms at `offset 0.059` |

The skew and RMS offset move a little with CPU temperature, because the Pi's crystal speeds up slightly as it warms.

## Troubleshooting

Work from the hardware up. A failure in an early layer shows up as confusing symptoms in every layer above it.

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `/dev/ttyAMA0` missing | Bluetooth still holding the full UART | Make sure the Step 3 block is at the end of `config.txt` and `hciuart` is disabled (Step 2). `ls -l /dev/serial0` should point to `ttyAMA0`. |
| No bytes from `/dev/ttyAMA0` (`wc -c` prints `0` at 9600 and 115200) | Serial console or gpsd holding the port, or the GPS has no power | Recheck `cmdline.txt` (Step 2) and stop gpsd while testing. If the HAT's red LED is on and there's still nothing, 3.3V on pin 1 isn't connecting. Swap out any GPIO header extender first, because a defective one caused exactly this on this build. Otherwise power off, reseat the HAT, and check pin 1 for a bent pin. |
| Garbage or invisible characters from `cat` | Baud mismatch | Try both `9600` and `115200` with `stty`. The receiver may already be set to 115200. |
| `/dev/pps0` missing | PPS overlay not loaded | Run `dmesg \| grep -i pps` and check the `pps-gpio,gpiopin=18` line. |
| `ppstest` times out | No fix yet, or the receiver is still waiting for UTC data | Wait up to 12.5 minutes. Check the antenna and the HAT's time-pulse LED. |
| `i2cdetect` can't open `/dev/i2c-1` | `i2c-dev` module not loaded | Run `sudo modprobe i2c-dev`, and add it to `/etc/modules-load.d/` (Step 3). |
| Empty `i2cdetect` grid while NMEA is flowing | Header pins 3 and 5 (SDA/SCL) not connecting, often because of a bad header extender | Replace any GPIO header extender first. A defective one caused this on this build. Otherwise check for a heatsink, case or standoff lifting the HAT, or bridge pins 1, 2, 3, 5, 6, 8, 10 and 12 with male-to-female jumpers. |
| `42` shows but `52` doesn't | RTC not answering | Make sure the board is the GPS/RTC version. Older Uputronics GPS boards had no RTC. |
| `52` shows as a number, not `UU` (`dmesg` shows rv3028 error -121) | RTC didn't answer when the driver loaded at boot | Check the `i2c-rtc,rv3028` line, then reboot or run `echo 1-0052 \| sudo tee /sys/bus/i2c/drivers/rtc-rv3028/bind`. |
| `hwclock`: ioctl "Invalid argument" | RTC has never been set | Use the fix in Step 8, item 3. |
| `hwclock -r` about a second behind `date` | hwclock waits for the RTC's next tick | Nothing. This is normal. |
| ubxtool warns "protVer is 10.00, should be 18.00" | `UBXOPTS` not set in this shell | Run `export UBXOPTS="-P 18.00"` (Step 6). |
| No fix; NMEA `GSV` lines show `00` satellites | Antenna disconnected or no sky view, or a cold start | Check the antenna connection and move it to a clearer view of the sky. A cold start can take several minutes. |
| `GPS` shows `?` in `chronyc sources` | chrony isn't getting gpsd's shared memory | Restart gpsd, then chrony. `ipcs -m` should list key `0x4e545030`. |
| `kPPS` never selected, or marked `x` | NMEA offset so far off that pulses pair with the wrong second | Recheck the `offset` value (Step 7, item 4). Confirm the `GPS` line is reachable. |
| `GPS` offset moves several ms between restarts | Normal NMEA timing jitter | Nothing, as long as it stays within ±20 ms (Step 7, item 4). |
| Pool servers all a few ms off PPS, but close to each other | Uneven upload and download delay on the Internet path, which changes through the day | Nothing. `kPPS` steers the clock, and the pools are only a sanity check. |
| RMS offset high right after a reboot or chrony restart | Startup corrections still in the average | Wait a couple of hours before comparing. |
| No GPS data after a power cut | Receiver went back to its 9600-baud defaults | The `ubx-reapply` unit (Step 6, item 4) restores the settings at boot. Without it, re-run Step 6. |
| chrony can't read the leap-seconds list | List file missing | Use `leapsectz right/UTC` and run `sudo apt install tzdata-legacy`. |
| LAN clients can't sync | `allow` doesn't match the subnet, or UDP 123 is blocked | Fix the `allow` line. Open UDP 123 on any firewall in the path. |
| Big clock jump at boot | RTC boot unit didn't run | Check `journalctl -b -u rtc-hctosys` and `/sys/class/rtc/rtc0/name`. |

## References

- [Uputronics Raspberry Pi GPS/RTC Expansion Board datasheet](https://cdn.shopify.com/s/files/1/0176/3274/files/Uputronics_Raspberry_Pi_GPS_RTC_Board_Datasheet_cf75a05b-d348-4145-ad51-d525bc7e2ae7.pdf): pinout, I2C addresses, default baud, settings retention
