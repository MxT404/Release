# AOSPA Calcite for Xiaomi veux

Unofficial Android 17 builds for the Redmi Note 11 Pro 5G, Redmi Note 11E Pro,
and POCO X4 Pro 5G. The release OTA accepts the `veux` and `peux` device codenames.

## Before you flash

- Confirm your device codename and unlock the bootloader. Keep it unlocked on
  this ROM.
- For a first install, start from the latest stock firmware for your exact
  model and region.
- Back up your files, including internal storage. Formatting data erases them.
- Install current [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools)
  on your computer for `adb` and `fastboot`.

## Download

Download the [release-signed build 1795765051](https://gofile.io/d/wZlY5gsK).
The folder contains:

- `aospa-calcite-unofficial-veux-20261127-user-release-keys-ksu.zip`
- `boot.img`, `vendor_boot.img`, and `vbmeta.img`
- `SHA256SUMS`

Verify the downloads against `SHA256SUMS` and use the three images from the
same release as the OTA. The OTA includes GApps. Keep the OTA ZIP intact for
sideloading. Recovery is bundled in `vendor_boot.img`.

## Clean install

Use this method for a first install, when coming from another ROM, or when
switching from a test-key AOSPA build to this release-signed build.

1. Power off the phone. Hold **Volume Down + Power** to enter bootloader Fastboot,
   then connect the phone to your computer.
2. Open a terminal in the folder containing your downloads. Confirm that
   Fastboot lists the phone and that the product is `veux` or `peux`.

   ```sh
   fastboot devices
   fastboot getvar product
   ```

3. Flash the matching images. Check that each command succeeds before running
   the next one.

   ```sh
   fastboot flash boot boot.img
   fastboot flash vendor_boot vendor_boot.img
   fastboot flash vbmeta vbmeta.img
   ```

4. Reboot into the recovery from this release.

   ```sh
   fastboot reboot recovery
   ```

5. In recovery, select **Apply update → Apply from ADB**.
6. On the computer, sideload the release OTA.

   ```sh
   adb sideload aospa-calcite-unofficial-veux-20261127-user-release-keys-ksu.zip
   ```

7. After recovery reports a successful installation, return to the main menu.
   Select **Factory reset → Format data / factory reset** and confirm the wipe.
   This erases apps and files in internal storage.
8. When the wipe finishes, select **Reboot system now**. Allow a few minutes for
   the first boot.

## Update an existing release-signed build

Use this method when the new build's release notes support updating from your
installed build and both builds use the same release keys. Back up your data
before updating.

1. Reboot into the installed AOSPA recovery.
2. Select **Apply update → Apply from ADB**.
3. Run `adb sideload <new-ota.zip>`, replacing the placeholder with the filename
   of the new release.
4. Reboot after recovery reports success. Follow the clean-install steps if the
   release notes require a clean flash or you are switching signing keys.

The release includes KernelSU. A compatible KernelSU Manager is needed to grant
root permissions to apps.

[Device source](https://github.com/MxT404/aospa_device_xiaomi_veux/tree/veux-calcite) ·
[RisingOS Revived veux guide, used as a reference](https://github.com/RisingOS-Revived/official_devices/blob/fifteen/OTA/guide/veux.md)
