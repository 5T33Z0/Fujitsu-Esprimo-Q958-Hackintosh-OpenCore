# Build a slimmed IntelBTUnified kext for Intel AC-9260

No Xcode required. Only the Command Line Tools are needed.

- Download and extract the [**IntelBTUnified**](https://github.com/laguillo/IntelBTUnified) source code.
- Open Terminal and enter the following commands:
  ```bash
  # Navigate to the kext source directory
  cd ~/Downloads/IntelBTUnified-main

  # Download build dependencies
  make deps

  # Build with firmware for Intel AC-9260
  make FW="ibt-17-16-1.*"
  ```
- The resulting `IntelBTUnified.kext` will be located in:
  ```text
  ~/Downloads/IntelBTUnified-main/build/
  ```
- Add the kext to `EFI/OC/Kexts` and your `config.plist` (or create an OC Snapshot with ProperTree)
- Save your `config.plist`, reboot your system and test it.

> [!NOTE]
> 
> If you change the firmware selection after a previous build, run `make clean` before rebuilding.
