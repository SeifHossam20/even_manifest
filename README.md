# LineageOS 24 (Android 17) for even - Linux 6.6 kernel

This branch is the 6.6 variant. The `lineage-24.0` branch is the normal variant with the 4.19 kernel. Only the kernel and vendor revisions differ.

Pinned in this branch:
- device: `Badmaneers/device_realme_even_rui4` @ `lineage-24.0`
- kernel: `Badmaneers/kernel_realme_even-6.6` @ `even-6.6-nongki`
- vendor: `Badmaneers/vendor_realme_even_rui4` @ `los-24.0-6.6`
- all other projects: LineageOS 24 branches

Build:

```
mkdir lineage-24-6.6
cd lineage-24-6.6
repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs
git clone https://github.com/SeifHossam20/even_manifest.git -b lineage-24.0-6.6 .repo/local_manifests
repo sync --force-sync --no-tags --no-clone-bundle -c -j4
. build/envsetup.sh
lunch lineage_even-userdebug
mka bacon
```

Flash boot.img, dtbo.img, vendor.img and system.img from the same build. No format, userdata is untouched.

Note: the kernel has KernelSU hooks, but the generated boot.img ramdisk is plain LineageOS. Patch the built boot.img with KernelSU manager after building if root is needed.
