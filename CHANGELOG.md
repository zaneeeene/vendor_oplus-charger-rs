# Changelog — POCO M4 Pro 5G (evergreen / evergo) adaptation

## Credits

- **Original project:** [hoshikv/vendor_oplus-charger-rs](https://github.com/hoshikv/vendor_oplus-charger-rs) by **hoshikv** — Rust AIDL V10 `vendor.oplus.hardware.charger.ICharger` HAL, including the original `antikang_or_die()` watermark gate (retained unchanged).
- **License:** MIT (upstream `LICENSE` retained). The LineageOS AIDL snapshots remain Apache-2.0.
- **Device references:** [Xiaomi-MT6833/kernel_xiaomi_evergo](https://github.com/Xiaomi-MT6833/kernel_xiaomi_evergo) (`drivers/power/supply/mediatek/{charger,battery}`) and [Xiaomi-MT6833/device_xiaomi_everpal](https://github.com/Xiaomi-MT6833/device_xiaomi_everpal).

## Changes for evergreen / evergo

- Added MediaTek MT6833 power-supply paths ahead of the existing Qualcomm fallbacks:
  - `usb/apdo_max`, `usb/quick_charge_type`, `usb/real_type`
  - `charger/online` (fallback `ac/online`, `usb/online`, battery status)
  - `battery/soc_decimal`, `battery/input_suspend`, `battery/current_now`, `battery/voltage_now`
- Added live wattage fallback for non-PD MTK chargers: `battery/current_now` (µA) × `battery/voltage_now` (µV) / 1e12.
- MTK `battery/soc_decimal` is already `0..99`, so the QCOM `charge_full`/`charge_full_design` rescale is skipped on MTK.
- Charge limit writes `/sys/class/power_supply/battery/input_suspend` (`1` suspend, `0` resume) in addition to the QCOM node.
- Data-only USB ports (`USB`/`CDP`/`SDP`) are rejected before wattage/charge classification.
- **Unchanged:** the author's `antikang_or_die()` gate and `ro.hoshikv.support=1` / `ro.kvports.wattage=1` watermark requirement. Provision both properties before starting the service.
- Build-tested with `cargo check`; on-device testing is still required.
