# LinuxPhone

postmarketOS (Nura) on the **OnePlus 6T** (`oneplus-fajita`, SDM845) with
Plasma Mobile and the `sdm845-next` kernel, plus what the stock port lacks: the
in-display fingerprint reader, disk unlock through the phone's TEE, deep sleep,
and Waydroid with desktop-integration features.

## Hardware status

✅ works · 🟡 partial · ❌ does not work · ✨ added or fixed by this project

Rows without ✨ come from the [postmarketOS wiki](https://wiki.postmarketos.org/wiki/OnePlus_6T_(oneplus-fajita))
and were not re-tested here.

| Area | Feature | Status | Notes |
|---|---|---|---|
| Device | Flashing | ✅ | |
| | USB networking | ✅ | |
| | Internal storage | ✅ | |
| | Battery | ✅ | |
| | Screen | ✅ | |
| | Touchscreen | ✅ | |
| | Deep sleep | ✅ ✨ | ≈ 7 mA overnight in airplane mode |
| Multimedia | 3D acceleration | ✅ | |
| | Audio | ✅ | |
| | Camera | 🟡 | |
| | Camera flash | ✅ | |
| Connectivity | Wi-Fi | ✅ | |
| | Bluetooth | ✅ | |
| | GPS | 🟡 | |
| | NFC | 🟡 | |
| Modem | Calls | 🟡 | |
| | SMS | ✅ | |
| | Mobile data | ✅ | |
| Security | Full-disk encryption | ✅ ✨ | passphrase, or unlocked automatically by the TEE |
| | Fingerprint | ✅ ✨ | enroll, verify, unlock the lock screen |
| Miscellaneous | USB OTG | 🟡 | |
| | Waydroid | ✅ ✨ | runs on kernel 7.4; media controls, shared folders, network |
| Sensors | Accelerometer | ✅ | |
| | Magnetometer | ✅ | |
| | Ambient light | ✅ | |
| | Proximity | ✅ | |
| | Hall effect | ❌ | |
| | Haptics | ✅ | |

## Repositories

| Repository | Contents |
|---|---|
| [pmaports](https://codeberg.org/LinuxPhone/pmaports/src/branch/fajita), branch `fajita` | the kernel (`sdm845-next` 7.4 + patches), the device package and all extra packages (`temp/`) |
| [linux-phone-patches](https://codeberg.org/LinuxPhone/linux-phone-patches) | kernel patches, package sources, install scripts |
| [fingerprint-spot](https://codeberg.org/LinuxPhone/fingerprint-spot) | lights the in-display sensor for fprintd, lock screen included |
| [oneplus-6t-tee-fde](https://codeberg.org/LinuxPhone/oneplus-6t-tee-fde) | TEE disk unlock: details and keymaster protocol |
| [julesjux/waydroid](https://github.com/julesjux/waydroid/tree/appsupport-bridge), branch `appsupport-bridge` | Waydroid with the companion app |

## Installation

You need a PC with [pmbootstrap](https://wiki.postmarketos.org/wiki/Pmbootstrap)
and a phone with an **unlocked bootloader** (see the
[OnePlus 6T wiki page](https://wiki.postmarketos.org/wiki/OnePlus_6T_(oneplus-fajita))).
Installing **erases the phone**.

### 1. Use the LinuxPhone pmaports

```sh
git clone -b fajita https://codeberg.org/LinuxPhone/pmaports.git ~/linuxphone-pmaports
pmbootstrap init        # vendor: oneplus, device: fajita, UI: plasma-mobile
pmbootstrap config aports ~/linuxphone-pmaports
```

### 2. Build the packages

```sh
pmbootstrap build linux-postmarketos-qcom-sdm845 device-oneplus-fajita \
    qseecom-supplicant km-tools initramfs-tee-unlock libfprint fingerprint-spot
```

### 3. Install and flash

Put the phone in fastboot mode (hold Volume Up + Volume Down + Power), plug it
in, then:

```sh
pmbootstrap install --fde --add xwayland,bindfs,fprintd,qseecom-supplicant,km-tools,initramfs-tee-unlock,libfprint,fingerprint-spot
pmbootstrap flasher flash_rootfs
pmbootstrap flasher flash_kernel
fastboot reboot
```

The phone asks for the disk passphrase you chose, then starts Plasma Mobile.
On the phone, start the TEE listener service:

```sh
sudo systemctl enable --now qseecom-supplicant
```

### 4. Fingerprint

The sensor's firmware is proprietary: copy it from the phone's own partitions.

```sh
# trusted app, from the modem partition
sudo mkdir -p /mnt/modem
sudo mount -o ro /dev/disk/by-partlabel/modem_a /mnt/modem
sudo cp /mnt/modem/image/gfp9508.* /lib/firmware/
sudo umount /mnt/modem

# anti-spoof model, from the vendor partition
sudo apk add binutils e2fsprogs-extra
sudo debugfs -R "dump /lib64/libgf_ud_hal.so $HOME/libgf_ud_hal.so" /dev/disk/by-partlabel/vendor_a
wget https://codeberg.org/LinuxPhone/linux-phone-patches/raw/branch/main/dev/extract-fake-params.sh
sh extract-fake-params.sh ~/libgf_ud_hal.so | sudo tee /lib/firmware/gfp9508-fake-params.bin >/dev/null
```

Let the lock screen accept a fingerprint:

```sh
echo 'auth required pam_fprintd.so' | sudo tee /etc/pam.d/kde-fingerprint
```

Then enroll a finger in **Settings → Users** (or with `fprintd-enroll`). The
sensor lights up green under your finger.

### 5. Unlock the disk with the TEE (optional)

The disk then opens at boot without the passphrase, with a key only this
phone's TEE can produce. It binds the disk to the phone; it does not protect a
stolen phone. Your passphrase keeps working as a fallback. Details:
[oneplus-6t-tee-fde](https://codeberg.org/LinuxPhone/oneplus-6t-tee-fde).

```sh
sudo dd if=/dev/disk/by-partlabel/keymaster_a of=/lib/firmware/keymaster64.mbn

sudo systemctl stop qseecom-supplicant    # the self-test runs its own
sudo tee-unlock-selftest                  # must end with a working round-trip
sudo systemctl start qseecom-supplicant

dev=$(sudo blkid -t TYPE=crypto_LUKS -o device)
sudo mkdir -p /usr/share/kmluks
sudo km-configure
sudo sh -c 'f=$(mktemp /dev/shm/kmkey.XXXXXX)
  km-wrap wrap /usr/share/kmluks/kmluks.bin > "$f" &&
  cryptsetup luksAddKey '"$dev"' "$f"; rm -f "$f"'   # asks for your passphrase

sudo mkinitfs
sudo reboot
```

After the reboot, `sudo dmesg | grep tee-unlock` shows
`key unwrapped (32 bytes)`.

### 6. Waydroid

On the PC. Building the companion app needs a JDK and the Android SDK
(build-tools and a platform ≥ 33; set `ANDROID_HOME`). The phone must be
reachable over SSH (default: USB cable, `user@172.16.42.1`).

```sh
git clone https://codeberg.org/LinuxPhone/linux-phone-patches.git
cd linux-phone-patches
git clone -b appsupport-bridge https://github.com/julesjux/waydroid.git waydroid
dev/deploy-pmos.sh user@172.16.42.1 download    # the phone downloads Android (≈ 1 GB)
```

Then on the phone, as your user: `waydroid session start`.

## Known issues

- **Never run `apk upgrade -a`**: it replaces the LinuxPhone packages with the
  repository's versions (older kernel, stock libfprint). Plain `apk upgrade` is
  fine.
- **Power and volume keys dead after a Plasma update**: run
  `sudo setcap -r /usr/sbin/kwin_wayland` and reboot (until the fix lands in
  pmaports).
- **Keep `xwayland` installed**: without it, KDE daemons and PulseAudio hang
  (dead volume keys, higher battery drain in sleep).
- **An open SSH session prevents sleep.**
- **The kernel only loads its own modules**: always install a new kernel as a
  package (`pmbootstrap sideload` or install), never with `fastboot boot` alone.
- The fingerprint spot is drawn slightly too high and to the left.

## Credits

- [wrobelda](https://github.com/wrobelda/linux/tree/qcom-qseecom-tee): QSEECOM
  TEE driver and Goodix fingerprint driver.
- [Henry Hiles](https://git.federated.nexus/Henry-Hiles): `qseecom-supplicant`
  and the `goodixqsee` libfprint driver.
- [mojavemesa-lgtm](https://github.com/mojavemesa-lgtm/oneplus6t-pmos-fixes):
  deep sleep patches.
- [alien-everywhere](https://github.com/alien-everywhere): the Jolla
  AppSupport reverse-engineering this project started from.
- The postmarketOS and `sdm845-mainline` communities.
