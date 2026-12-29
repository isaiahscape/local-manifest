# local-manifest

Local manifest for the Samsung Galaxy A52s 5G (`a52sxq`).

## What it pulls

| Path | Source | Branch |
|---|---|---|
| `device/samsung/a52sxq` | isaiahscape/android_device_samsung_a52sxq | `pixel` |
| `device/samsung/sm7325-common` | isaiahscape/android_device_samsung_sm7325-common | `pixel` |
| `kernel/samsung/sm7325` | isaiahscape/android_kernel_samsung_sm7325-5.4 | `pixel` |
| `vendor/samsung/a52sxq` | Simon1511/android_vendor_samsung_a52sxq | `lineage-24.0` |
| `vendor/samsung/sm7325-common` | isaiahscape/proprietary_vendor_samsung_sm7325-common | `lineage-24.0` |
| `hardware/samsung` | isaiahscape/android_hardware_samsung | `pixel` |
| `hardware/samsung_slsi/nfc` | LineageOS/android_hardware_samsung_slsi_nfc | `lineage-24.0` |
| `hardware/lineage/generic-ims` | isaiahscape/android_hardware_lineage_generic-ims | `pixel` |
| `frameworks/base` | isaiahscape/android_frameworks_base | `pixel` |
| `frameworks/opt/telephony` | isaiahscape/android_frameworks_opt_telephony | `pixel` |
| `packages/modules/ImsMedia` | isaiahscape/android_packages_modules_ImsMedia | `pixel` |
| `packages/modules/ImsStack` | isaiahscape/android_packages_modules_ImsStack | `pixel` |
| `packages/apps/Updater` | isaiahscape/android_packages_apps_Updater | `pixel` |
| `packages/apps/NectarlinkServices` | isaiahscape/nectarlink-services | `main` |

## Usage

From the root of your ROM source:

```sh
curl -L --create-dirs -o .repo/local_manifests/a52sxq.xml \
  https://raw.githubusercontent.com/isaiahscape/local-manifest/main/a52sxq.xml
repo sync -c --no-tags --force-sync
```

If your `sm7325-common` branch ships NectarLink (`pixel` currently does not), stage its APKs before building:

```sh
packages/apps/NectarlinkServices/aosp/fetch-client-apk.sh --channel stable --with-service
```

## Notes

- If your ROM manifest already has `hardware/samsung` or `hardware/lineage/generic-ims`, add a `<remove-project>` for it, or `repo sync` will complain about a duplicate path.
- The device tree signs with keys from `vendor/lineage-priv/keys`; that repo isn't included here.
