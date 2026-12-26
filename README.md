# Patchboot (Beta)

Installs macOS 27 "Golden Gate" next to macOS 26 Tahoe on Intel and AMD PCs (Hackintosh), on its own volume and with graphics acceleration. Your Tahoe stays as it is.

Not made by or affiliated with Apple, AMD, NVIDIA, Intel, HAO, NullMoth or OpenCore Legacy Patcher.

![Patchboot window](screenshot.jpg)

## It works
macOS 27.2 (26B123) with an NVIDIA RTX 5050, Metal 4:

![macOS 27.2 with an RTX 5050](rtx5050.jpg)

The same installation with an AMD RX 570:

![macOS 27.2 with an RX 570](rx570.jpg)

Names and serial numbers are covered.

## How it works
macOS 27 is made for Macs with Apple chips. Patchboot takes Apple's 27.2 and adds what a PC needs:
- **Programs:** [HAO](https://github.com/lythka/hao-runtime) translates the programs that only exist for Apple chips. Where Tahoe still has an Intel version, that one is used.
- **Kernel:** Apple's kernel with repairs for Intel, and our own changes for AMD Ryzen.
- **Graphics:** the driver that fits your card, with our own fixes for macOS 27.
- **Network:** if Tahoe has no driver for your LAN card or Bluetooth adapter, the app can add the matching kext to your OpenCore EFI.

The app contains no macOS files and no graphics drivers. It downloads them from Apple, GitHub (dortania, NullMoth and the makers of the network kexts) or takes them from your own Tahoe, and checks them before use.

## Graphics cards
| Card | Driver comes from | Status |
| --- | --- | --- |
| AMD Polaris (RX 400/500) | your Tahoe | **Works** on an RX 570 |
| NVIDIA RTX 20 and newer, GTX 16 | NullMoth (download) | **Works** on an RTX 5050 |
| AMD Vega, RX 5000, RX 6000 | your Tahoe | Never tested on a real card |
| Intel Kaby Lake, Coffee Lake, Ice Lake | your Tahoe | Never tested on a real card |
| Intel Haswell, Broadwell, Skylake | OpenCore Legacy Patcher (download) | Never tested on a real card |
| Older AMD (GCN), NVIDIA Kepler | OpenCore Legacy Patcher (download) | Never tested on a real card |
| NVIDIA GTX 10, Ryzen graphics | none | No acceleration |

**Everything was tested on one PC only** (Ryzen 7 5700X). It has never been started on an Intel processor. If you try another PC or card, please open an issue and tell us what happened, also if it worked.

## Requirements
- An Intel or AMD Ryzen PC with AVX2 that already starts **macOS 26 Tahoe** with OpenCore. Every Tahoe version is allowed, but only 26.7.5 was tested. Stutters are possible with older versions, 26.7.5 or newer is recommended.
- `AMFIPass.kext` in OpenCore. If Test Run still says that the helper tool was blocked, also add the boot argument `amfi_get_out_of_my_way=1`. It turns off a macOS protection for Tahoe too, so remove it again when Patchboot is set up.
- SIP (filesystem protections) and authenticated-root turned off
- Apple's Command Line Tools: `xcode-select --install`
- About 155 GB of free space for the first build, and internet. macOS 27.2 alone is a download of 25.6 GB.

## LAN, Bluetooth and Wi-Fi
- **LAN and Bluetooth:** Test Run shows whether they work. If a driver is missing and the app knows the device, Prepare downloads the official kext and adds it to the EFI your PC started from. The confirmation names every kext first. Existing kexts and entries are not changed. The previous `config.plist` is kept in `EFI/OC` as `config-before-patchboot-….plist` and in `/Library/Patchboot/efi-backup`. If anything is unclear, the EFI is not changed.
- Tested on a real PC with a CSR8510 Bluetooth adapter, which now works in Tahoe. All other devices were only tested on copies.
- `BlueToolFixup` works up to Tahoe. In macOS 27 Bluetooth may stay off.
- **Wi-Fi:** the app only tells you if no card was found or if it is not compatible. Use a network cable.

Keep a USB stick with a working OpenCore at hand. If OpenCore has problems afterwards, rename the backup to `config.plist` again.

## Install
1. Make a backup **on another disk** and check that you can open it.
2. Download `Patchboot.dmg` from **Releases** and drag the app to Applications.
3. Open it in Tahoe and click **Test Run**. It checks your PC and changes nothing.
4. Choose the partition size and click **Prepare for Golden Gate**.
5. Restart and choose "Patchboot" in the OpenCore menu.

If macOS blocks the app: System Settings > Privacy & Security > Open Anyway.

To update, open the new version, click Test Run and then Prepare. Your files on Patchboot stay.

## Known problems
- Shutting down can take long.
- Two restarts without an error message happened with an early version. The cause is not known.
- Siri in Spotlight does not work. It seems to need Apple's AI services, which only exist for Apple chips.
- The fix for Spotlight's search service (new in 0.34) was only tested outside of a running macOS 27.
- Animated symbols are shown without movement.
- Do not install macOS updates inside Patchboot, they would remove the changes.

## Good to know
- The app adds two volumes, one folder on Preboot, a small record in `/Library/Patchboot`, Apple's Kernel Debug Kit in `/Library/Developer/KDKs`, and its downloads in `/Users/Shared/Patchboot`. It changes OpenCore only if a LAN or Bluetooth driver is missing (see above). Your other systems are not changed.
- On Patchboot only, macOS checks program signatures less strictly, because HAO needs that. Do not use it for sensitive work.

## Undo
Open the app in Tahoe and click **Remove**. Both Patchboot volumes are deleted, with everything saved on them. Network kexts in OpenCore stay, because Tahoe uses them too. The downloads stay, you can delete them yourself.

## Warning
This is experimental, use it at your own risk. Do not use it without a backup or on a computer you depend on.

## Build it yourself
Needs Apple's Command Line Tools. Unpack `source.zip` and run `bash source/patchboot/bauen.sh`, the app appears in `source`. Comments are in German.

## Credits
- [HAO](https://github.com/lythka/hao-runtime) by lythka (MIT, see [HAO-MIT.txt](HAO-MIT.txt)): translation of programs, kernel repairs and display helpers. Our changes to it are in `source.zip` under `hao/aenderungen` and `kern`.
- Apple's open source kernel [XNU](https://github.com/apple-oss-distributions/xnu) (Apple Public Source License 2.0): `IntelCommpage.kext`, built with HAO, contains code based on it.
- [AMD_Vanilla](https://github.com/AMD-OSX/AMD_Vanilla) and Shaneee: the "Fix PAT" idea for Ryzen
- [Dortania](https://github.com/dortania): Kernel Debug Kit downloads and the drivers of OpenCore Legacy Patcher
- [NullMoth](https://github.com/nullmoth/liberator): the NVIDIA driver
- Network kexts, downloaded from their makers only when needed: [AtherosE2200Ethernet](https://github.com/Mieze/AtherosE2200Ethernet), [LucyRTL8125Ethernet](https://github.com/Mieze/LucyRTL8125Ethernet), [RTL8111_driver_for_OS_X](https://github.com/Mieze/RTL8111_driver_for_OS_X), [RTL812xLucy](https://github.com/Mieze/RTL812xLucy), [IntelBluetoothFirmware](https://github.com/OpenIntelWireless/IntelBluetoothFirmware), [AppleIGC](https://github.com/SongXiaoXi/AppleIGC), [BrcmPatchRAM](https://github.com/acidanthera/BrcmPatchRAM), [IntelMausi](https://github.com/acidanthera/IntelMausi)

## License
Free for private use. **You may change it** for yourself and suggest your changes with a pull request, but you may not publish the project or changed versions of it again. See [LICENSE.md](LICENSE.md) for the details.
