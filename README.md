# Rock ColorOS Customizer

Brand-new standalone customization app for **OPPO / ColorOS, realme / realme UI, OnePlus / OxygenOS — and every Android phone** (Android 8.0+, built for Android 15, forward-compatible with 16/17). Free, no ads, no fake toggles: every option really works, opens the real brand/Android surface, or is honestly labelled Not supported / Needs root.

## Every option (old ColorOS Themes Rock README covered)

| README capability | In this app |
|---|---|
| Theme modules (Magisk/KernelSU/APatch ZIP) | Theme → Export module ZIP (systemless, rollback by disabling) |
| Theme inspection (.theme ZIP) | Theme → Inspect .theme package (entries + themeInfo.xml really read) |
| Systemless overlays (android / SystemUI / Settings) | Root → Overlay list; module ZIP; honest needs-testing label |
| Wallpaper / icons / fonts / sounds / previews | Photo + gradient wallpaper Home/Lock/Both; launcher + Theme Store icons/fonts; ringtone/notification/alarm picker; gradient previews |
| Rootd foundation | Root tab: permission flow, real root commands with output, systemless-only policy |
| LSPosed visibility | Home → LSPosed status + open manager |
| Diagnostics | Copy/share report: device, skin, root, settings, launcher, packages |
| Rollback | Reset choices, DPI reset, icon restore, module disable guidance |
| Release channels | Home → Stable/Beta/Nightly releases link |
| Performance | Battery/RAM/storage live values, no fake booster |
| Permissions | Write-settings flow, root permission flow, Shizuku/ADB honest path |

## No-root real options
Wallpaper (photo/gradient/clear), Theme Store, launcher, font size, battery %, 12/24-hour, brightness + auto, screen timeout, auto-rotate, touch vibration, sounds, lock/AOD surfaces, backup/restore choices, diagnostics, theme inspection, module ZIP export, Easy mode, accent/mode.

## Root extra options
First-launch root permission prompt when a root manager is detected. Overlay list, grant write-settings, DPI 360/420/reset, animation 0.5x/1x/off, night mode on/off/auto, hide/restore status icons, restart SystemUI, reboot, open Magisk/KernelSU/APatch/LSPosed. Every command shows real output.

> **Magisk 31.1 — no root pop-up:** Magisk 31.1, released on 24 October 2026, removed the root pop-up, so an app you have not allowed is refused without a prompt. If Magisk is the root manager on your phone, add/allow **Rock-ColorOS-Customizer** in Magisk's **Superuser** tab first, then tap Root check in the app — do not judge its root options before allowing it there.
>
> **മലയാളം:** Magisk 31.1-ൽ root ചോദിക്കുന്ന pop-up ഇല്ല. Allow ചെയ്യാത്ത app-ന് prompt ഇല്ലാതെ തന്നെ root കിട്ടില്ല. Magisk ആണ് root manager എങ്കിൽ Magisk → **Superuser** tab-ൽ **Rock-ColorOS-Customizer** allow ചെയ്ത ശേഷം app-ൽ Root check അമർത്തൂ.

## Honest limits
System font, SystemUI restyle and silent icon-pack changes are blocked by Android/OEM without a tested root overlay module — those buttons open Theme Store / real settings and are labelled, never faked. No direct /system, /vendor, /product or /system_ext writes.

## Build
CI builds a debug APK artifact on every push/PR. Local: `gradle :app:assembleDebug` (JDK 17, Android SDK 35).

MIT License. Made by Sayanth Rock.
