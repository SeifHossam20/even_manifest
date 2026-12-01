# LineageOS 24 (Android 17) for even - stock 4.19 kernel

This is the normal variant. The `lineage-24.0-6.6` branch is the 6.6 variant. They share the same device tree and everything else, only the kernel and vendor revisions differ.

Pinned in this branch:
- device: `Badmaneers/device_realme_even_rui4` @ `lineage-24.0`
- kernel: `Badmaneers/kernel_realme_even` @ `rui4-clean` (4.19)
- vendor: `Badmaneers/vendor_realme_even_rui4` @ `los-24.0`
- all other projects: LineageOS 24 branches

Build:

```
mkdir lineage-24
cd lineage-24
repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs
git clone https://github.com/SeifHossam20/even_manifest.git -b lineage-24.0 .repo/local_manifests
repo sync --force-sync --no-tags --no-clone-bundle -c -j4
. build/envsetup.sh
lunch lineage_even-userdebug
mka bacon
```

Flash boot.img, dtbo.img, vendor.img and system.img from the same build. No format, userdata is untouched.
