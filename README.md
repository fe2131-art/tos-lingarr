# lingarr for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for lingarr 1.5.0,
packaged unmodified from the official upstream Docker image.
Official site: https://lingarr.com
Help / documentation: https://lingarr.com/getting-started/configuration.html
Source repository: https://github.com/fe2131-art/tos-lingarr
Publisher: fe2131-art

## Package contents

The submitted package (`lingarr-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `lingarr-fe2131art.lang`, `lingarr-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-lingarr#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-lingarr (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: telemetry is disabled and no translation backend is configured by default, so this package makes no external connections by default. Connections happen only for features you configure yourself: subtitle text is sent to the translation service you add (a self-hosted LibreTranslate or LocalAI/Ollama endpoint you point it at, or a cloud provider such as OpenAI, Anthropic, Gemini, DeepSeek, Mistral, xAI, DeepL, Google, Bing, Microsoft or Yandex, with the API key you enter), the optional Radarr and Sonarr integrations talk to the instances and API keys you configure, and enabling embedded-subtitle extraction downloads ffmpeg into the config folder. Users, settings, encrypted API keys, databases, media copies and logs stay in the app data folder only.

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: telemetry is disabled and no translation backend is configured by default, so this package makes no external connections by default. Connections happen only for features you configure yourself: subtitle text is sent to the translation service you add (a self-hosted LibreTranslate or LocalAI/Ollama endpoint you point it at, or a cloud provider such as OpenAI, Anthropic, Gemini, DeepSeek, Mistral, xAI, DeepL, Google, Bing, Microsoft or Yandex, with the API key you enter), the optional Radarr and Sonarr integrations talk to the instances and API keys you configure, and enabling embedded-subtitle extraction downloads ffmpeg into the config folder. Users, settings, encrypted API keys, databases, media copies and logs stay in the app data folder only.
