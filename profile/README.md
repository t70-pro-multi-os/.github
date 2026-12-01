# T70 Pro Multi-OS

> **AI slop.** Nearly all of the code and text in this organization was
> written by AI coding agents, with one person directing them and trying the
> results on the tablet. Expect mistakes, and read before you flash anything.

Windows and Ubuntu Touch on the **Teclast T70 Pro** tablet (MediaTek Helio
G100, MT6789; stock firmware G3D1 V1.08, Android 16).

Everything here is work in progress, for people who can bring a MediaTek
device back on their own: it needs an unlocked bootloader, and a wrong write
can leave the tablet unable to boot.

## Boot menu

**[lk](https://github.com/t70-pro-multi-os/lk)**: a boot menu inside the
tablet's own bootloader (MediaTek's LK), in the spirit of lk2nd. Press a key
while the boot logo shows to pick slot A or B, recovery, fastboot, factory
mode or USB download mode, or to change the wait. The source is generated at
build time from your own `lk.img`, so the repository holds no MediaTek code.
In use on the tablet.

## Windows through UEFI (EDK2)

**[Mu-Silicium](https://github.com/t70-pro-multi-os/Mu-Silicium/tree/t70pro)**
(branch `t70pro`): UEFI firmware for the tablet, built on Project Mu
(Microsoft's EDK2) through Project Silicium. The bootloader starts it from a
boot partition the way it starts a kernel; the firmware then boots Windows.

- `Platforms/Teclast/t70proPkg`: the board (memory map, display, USB host,
  storage, touch)
- `Windows/`: Windows drivers for the chip: UFS and SD storage, USB, GPIO,
  I²C, touch, buttons, battery, CPU power and more
- `Windows/Setup`: the install kit, which turns the official Windows 11 ISO
  and these drivers into an installer USB stick, on Windows, macOS or Linux
- [Silicium-ACPI](https://github.com/t70-pro-multi-os/Silicium-ACPI/tree/t70pro)
  (ACPI tables) and [mu_basecore](https://github.com/t70-pro-multi-os/mu_basecore/tree/t70pro)
  (Project Mu's base)

Status, December 2026: the UEFI firmware runs on the tablet, and Windows
Setup starts from the USB stick and sees the internal disk. Windows does not
install yet: it comes up with one CPU core, because the stock hypervisor
(GenieZone) drops the context ID that PSCI `CPU_ON` hands to a starting core.
A fix is ready for its first test on the tablet.

Related: [wddm-mali-g52](https://github.com/t70-pro-multi-os/wddm-mali-g52),
a Windows GPU driver for the Arm Mali-G52 (on a Rockchip RK3576 board) with
Mesa's Panfrost as the user-mode driver.

## Ubuntu Touch

A port of Ubuntu Touch on Halium 16 (LineageOS 23.2 with the tablet's stock
vendor image), on Ubuntu 26.04. It is installed on the internal storage;
Wi-Fi, Bluetooth, sound and phone calls work. Android apps run in Waydroid
with an Android 16 image (in progress).

The forks keep their upstream history, with the T70 Pro's changes on the
`t70pro` branch. The device port itself (kernel, rootfs recipe, build
scripts) is not public yet.

| Area | Repositories |
|---|---|
| Shell | [lomiri](https://github.com/t70-pro-multi-os/lomiri), [lomiri-app-launch](https://github.com/t70-pro-multi-os/lomiri-app-launch), [lomiri-notifications](https://github.com/t70-pro-multi-os/lomiri-notifications), [lomiri-url-dispatcher](https://github.com/t70-pro-multi-os/lomiri-url-dispatcher), [lomiri-indicator-network](https://github.com/t70-pro-multi-os/lomiri-indicator-network), [lomiri-indicator-location](https://github.com/t70-pro-multi-os/lomiri-indicator-location), [ayatana-indicator-sound-packaging](https://github.com/t70-pro-multi-os/ayatana-indicator-sound-packaging), [ayatana-indicator-bluetooth-packaging](https://github.com/t70-pro-multi-os/ayatana-indicator-bluetooth-packaging) |
| Settings | [lomiri-system-settings](https://github.com/t70-pro-multi-os/lomiri-system-settings), [lomiri-system-settings-cellular](https://github.com/t70-pro-multi-os/lomiri-system-settings-cellular), [lomiri-system-settings-phone](https://github.com/t70-pro-multi-os/lomiri-system-settings-phone), [lomiri-system-settings-extras](https://github.com/t70-pro-multi-os/lomiri-system-settings-extras), [lomiri-schemas](https://github.com/t70-pro-multi-os/lomiri-schemas) |
| Display and graphics | [lomiri-system-compositor](https://github.com/t70-pro-multi-os/lomiri-system-compositor), [mir1-packaging](https://github.com/t70-pro-multi-os/mir1-packaging), [mir2-packaging](https://github.com/t70-pro-multi-os/mir2-packaging), [qtmir](https://github.com/t70-pro-multi-os/qtmir), [mir-android2-platform](https://github.com/t70-pro-multi-os/mir-android2-platform), [libhybris](https://github.com/t70-pro-multi-os/libhybris), [libhybris-packaging](https://github.com/t70-pro-multi-os/libhybris-packaging), [hybris-vulkan](https://github.com/t70-pro-multi-os/hybris-vulkan) |
| Input and Korean | [lomiri-keyboard](https://github.com/t70-pro-multi-os/lomiri-keyboard), [lomiri-keyboard-dict-ko](https://github.com/t70-pro-multi-os/lomiri-keyboard-dict-ko), [maliit-framework-packaging](https://github.com/t70-pro-multi-os/maliit-framework-packaging), [t70pro-input](https://github.com/t70-pro-multi-os/t70pro-input), [ubuntu-touch-korean](https://github.com/t70-pro-multi-os/ubuntu-touch-korean) |
| Phone, power, sound, system | [lomiri-telephony-service](https://github.com/t70-pro-multi-os/lomiri-telephony-service), [ofono-apndb-plugin](https://github.com/t70-pro-multi-os/ofono-apndb-plugin), [repowerd](https://github.com/t70-pro-multi-os/repowerd), [pulseaudio-modules-droid-packaging](https://github.com/t70-pro-multi-os/pulseaudio-modules-droid-packaging), [lxc-android-config](https://github.com/t70-pro-multi-os/lxc-android-config), [halium_bootable_recovery](https://github.com/t70-pro-multi-os/halium_bootable_recovery/tree/t70pro) |
| Apps | [libertine](https://github.com/t70-pro-multi-os/libertine), [lomiri-filemanager-app](https://github.com/t70-pro-multi-os/lomiri-filemanager-app), [lomiri-appimage](https://github.com/t70-pro-multi-os/lomiri-appimage), [widevine-arm64](https://github.com/t70-pro-multi-os/widevine-arm64) |
| Android apps (Waydroid) | [waydroid-packaging](https://github.com/t70-pro-multi-os/waydroid-packaging), [waydroid-sensors](https://github.com/t70-pro-multi-os/waydroid-sensors/tree/t70pro), [waydroid-bt-proxy](https://github.com/t70-pro-multi-os/waydroid-bt-proxy) |

## License

Each repository keeps its own license (the forks, their upstream's).
