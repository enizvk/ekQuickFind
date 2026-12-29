<div align="center">

<img src="docs/icon.png" width="96" alt="">

# ekScout

**Find anything on your phone in a keystroke, in one private search bar.**

Android · free and open source

**[Website](https://soft.eniz.eu/ekscout/)** · [Download](https://github.com/enizvk/ekScout/releases/latest)

<img src="docs/screenshots/search.png" width="200" alt="Results grouped into apps and settings, with a live switch">
<img src="docs/screenshots/toggles.png" width="200" alt="Switching Bluetooth on from the results">
<img src="docs/screenshots/answers.png" width="200" alt="Unit conversion answer as you type">
<img src="docs/screenshots/settings.png" width="200" alt="Frosted glass background with a live preview">

</div>

- Search apps, contacts, calendar, settings, files and photos
- Calculator, unit conversion, translation, weather and web search
- Typo-tolerant, learns what you use, and very customizable
- No accounts, analytics or ads. History stays on the phone. Web suggestions, weather, translation and update checks use the network, and each can be turned off.

All features are on the [website](https://soft.eniz.eu/ekscout/). See [SECURITY.md](SECURITY.md) to report a problem.

## Install

Needs Android 13 or newer on an arm64 phone.

ekScout comes from GitHub, not the Play Store, so Android asks you to allow it.

1. Download the APK from [Releases](https://github.com/enizvk/ekScout/releases/latest). If the browser warns you, tap **Download anyway**.
2. Tap the file. When Android blocks it, tap **Settings** and switch on **Allow from this source**.
3. Go back and tap **Install**.
4. If Play Protect asks, choose **Scan app**. If it then offers it, tap **More details > Install anyway**.
5. On first start, allow only the access for things you want to search.

On Samsung phones, turn off **Auto Blocker** while you install. ekScout asks to install unknown apps again so it can update itself. Updates are checked by SHA-256 and signing key.

[Step-by-step help](https://soft.eniz.eu/install/#ekscout-android)

## Development

```bash
./gradlew :app:assembleDirectDebug
./gradlew :core:search:test
```

`core/search` holds the search engine in pure Kotlin. `providers` talks to Android, `data` stores history and preferences, and `app` is the interface. See [docs/development.md](docs/development.md) for requirements and all commands.

Bug reports, ideas and pull requests are welcome.

## Releasing

```bash
scripts/release.sh 0.6.0 -n "What's new"
```

It builds, signs and publishes a GitHub release. See [docs/updates.md](docs/updates.md).

## License

[GPL-3.0](LICENSE). You can use, change and share it. If you distribute a changed version, publish its source under the same license.

Photo tags and offline translation use [Google ML Kit](https://developers.google.com/ml-kit) (image labelling, translation and language identification, plus the Google support libraries they bring with them). It runs on the phone, but Google distributes it under its own [terms](https://developers.google.com/ml-kit/terms) rather than an open-source license. ekScout's other libraries are open source. The result fonts Lora, JetBrains Mono, Roboto Condensed and Nunito are bundled under the [SIL Open Font License 1.1](app/src/main/assets/licenses/fonts). Weather data is by [Open-Meteo.com](https://open-meteo.com), under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Translations by Google Translate.
