1. Follow the [instructions for FP5](https://wiki.lineageos.org/devices/FP5/build/#build-lineageos) until, and including, the step "Preparing the build environment".
2. Prepare the FP6 device code, we need to add the necessary repositories as a local manifest by creating this file:
`.repo/local_manifests/fairphone_FP6.xml`:
<details>
  <summary>lineage-23.2</summary>

```
<?xml version="1.0" encoding="UTF-8"?>
<manifest>
  <!-- Device trees -->
  <project name="ArianK16a/android_device_fairphone_FP6" path="device/fairphone/FP6" remote="github" />

  <!-- Kernel -->
  <project name="ArianK16a/android_kernel_fairphone_sm7635" path="kernel/fairphone/sm7635" remote="github"  />
  <project name="ArianK16a/android_kernel_fairphone_sm7635-devicetrees" path="kernel/fairphone/sm7635-devicetrees" remote="github"  />
  <project name="ArianK16a/android_kernel_fairphone_sm7635-modules" path="kernel/fairphone/sm7635-modules" remote="github"  />

  <!-- Vendor -->
  <remote fetch="https://git.mainlining.org" name="mainlining" revision="lineage-23.1" clone-depth="1" />
  <project name="ArianK16a/proprietary_vendor_fairphone_FP6" path="vendor/fairphone/FP6" remote="mainlining" />

  <!-- NFC -->
  <project name="LineageOS/android_hardware_samsung_slsi_nfc" path="hardware/samsung_slsi/nfc" remote="github" />
</manifest>

```
</details>

<details>
  <summary>lineage-23.0</summary>

```
<?xml version="1.0" encoding="UTF-8"?>
<manifest>
  <!-- Device trees -->
  <project name="ArianK16a/android_device_fairphone_FP6" path="device/fairphone/FP6" remote="github" revision="lineage-23.0" />

  <!-- Kernel -->
  <project name="ArianK16a/android_kernel_fairphone_sm7635" path="kernel/fairphone/sm7635" remote="github" revision="lineage-23.0"  />
  <project name="ArianK16a/android_kernel_fairphone_sm7635-devicetrees" path="kernel/fairphone/sm7635-devicetrees" remote="github" revision="lineage-22.2"  />
  <project name="ArianK16a/android_kernel_fairphone_sm7635-modules" path="kernel/fairphone/sm7635-modules" remote="github" revision="lineage-23.0"  />

  <!-- Vendor -->
  <remote fetch="https://git.mainlining.org" name="mainlining" revision="lineage-23.0" clone-depth="1" />
  <project name="ArianK16a/proprietary_vendor_fairphone_FP6" path="vendor/fairphone/FP6" remote="mainlining" revision="lineage-23.0" />

  <project name="ArianK16a/android_packages_apps_AlertSlider" path="packages/apps/AlertSlider" remote="github" revision="lineage-22.2" />
</manifest>
```
</details>

<details>
  <summary>lineage-22.2</summary>

```
<?xml version="1.0" encoding="UTF-8"?>
<manifest>
  <!-- Device trees -->
  <project name="ArianK16a/android_device_fairphone_FP6" path="device/fairphone/FP6" remote="github" revision="lineage-22.2" />

  <!-- Kernel -->
  <project name="ArianK16a/android_kernel_fairphone_sm7635" path="kernel/fairphone/sm7635" remote="github" revision="lineage-22.2"  />
  <project name="ArianK16a/android_kernel_fairphone_sm7635-devicetrees" path="kernel/fairphone/sm7635-devicetrees" remote="github" revision="lineage-22.2"  />
  <project name="ArianK16a/android_kernel_fairphone_sm7635-modules" path="kernel/fairphone/sm7635-modules" remote="github" revision="lineage-22.2"  />

  <!-- Vendor - not pushed anywhere yet-->
  <!-- <project name="ArianK16a/proprietary_vendor_fairphone_FP6" path="vendor/fairphone/FP6" remote="mainlining" revision="lineage-23.0" /> -->

  <project name="ArianK16a/android_packages_apps_AlertSlider" path="packages/apps/AlertSlider" remote="github" revision="lineage-22.2" />
</manifest>
```
</details>
After that, run `repo sync` again

3. (optional on lineage-23.0 and above, useful to ensure the integrity of vendor/fairphone/FP6) Extract the proprietary files from the stock OS (make sure to use the version mentioned at the top of proprietary-files.txt for the branch you are building):
`cd device/fairphone/FP6 && ./extract-files.py https://fairphone-android-builds.ams3.digitaloceanspaces.com/FP6/A15/FP6.QREL.15.122.0.20250718182448_VS1E-factory.zip && cd ../../../`
This generates the vendor/fairphone/FP6 repository and should be re-run everytime proprietary-files.txt or extract-files.py changed.
4. (only for lineage-23.0 if you ran step 3) Extract the proprietary files for WFD from Xiaomi 15's Android 16 ROM
`./extract-files.py --section "*dada*" --kang https://bn.d.miui.com/OS2.0.217.0.WOCMIXM/dada_global-ota_full-OS2.0.217.0.WOCMIXM-user-16.0-0be7332545.zip`
5. Start the build: `brunch FP6
`