# CAPod — Companion for AirPods

CAPod brings AirPods battery monitoring and smart features to Android. It reads Bluetooth LE broadcasts from your AirPods to show battery levels, trigger popups, and more — no Apple device required.

## What can CAPod do?

- **Battery levels** — Left, right, and case battery at a glance
- **Case-open popup** — See battery status the moment you open the lid
- **Home screen widget** — Battery info without opening the app
- **Auto pause/play** — Pause audio when you take an AirPod out
- **Auto connect** — Automatically connect when AirPods are nearby
- **Ear detection** — Know which pods are in use
- **Device settings** — Control ANC modes, stem actions, and more on phones with the updated Android Bluetooth stack (CAPod 5.0+; see [FAQ](FAQ#can-capod-control-anc-eq-or-tap-gestures))

## Supported devices

All official AirPods and Beats models are supported — see the [full list in the README](https://github.com/d4rken-org/capod#airpods). Some clone/fake AirPods work too, depending on the model.

## Get started

1. Install CAPod from [Google Play](https://play.google.com/store/apps/details?id=eu.darken.capod), [GitHub](https://github.com/d4rken-org/capod/releases), or [F-Droid](https://f-droid.org/en/packages/eu.darken.capod/)
2. Grant Bluetooth and location permissions (location is required by Android for BLE scanning — CAPod doesn't track you)
3. Open your AirPods case near your phone
4. Create a device profile matching your AirPods model

## Want more accurate battery readings?

By default, battery shows in 10% steps (an Apple protocol limitation). You can unlock 1% granularity by extracting your AirPods' identity and encryption keys — see the **[Key Extraction Guide](AirPod-Keys)**. On phones with AAP support, CAPod 5.0+ usually retrieves these keys automatically; manual extraction is the fallback if auto-retrieval doesn't complete.

## Get help

- Check the **[FAQ](FAQ)** for answers to common questions
- **Email:** support@darken.eu
- **GitHub Issues:** [d4rken-org/capod/issues](https://github.com/d4rken-org/capod/issues)
- **Discord:** [discord.gg/rrxxng35jq](https://discord.gg/rrxxng35jq)

## Contribute

- **Translate:** Help localize CAPod on [Crowdin](https://crowdin.com/project/capod)
- **Code:** Submit pull requests on [GitHub](https://github.com/d4rken-org/capod)
- **Support development:** [GitHub Sponsors](https://github.com/sponsors/d4rken) or upgrade to Pro in the app
