# formcms for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for formcms 0.6.9,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/formcms/formcms
Help / documentation: https://github.com/formcms/formcms
Source repository: https://github.com/fe2131-art/tos-formcms
Publisher: fe2131-art

## Package contents

The submitted package (`formcms-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `formcms-fe2131art.lang`, `formcms-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-formcms#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-formcms (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: FormCMS sends no telemetry and makes no update check, and Google Analytics is off unless you enable it with your own measurement ID. The AI assistant sends nothing outside until you enter your own OpenAI or Gemini API key in the settings; then your prompts and the schema or content they refer to go to that provider (api.openai.com or generativelanguage.googleapis.com). Importing the optional demo data, if you choose it, downloads a zip from the upstream GitHub repository. GitHub sign-in, SMTP and external databases are only used if you configure them. The admin panel and API at http://<NAS>:19047/mate/ are plain HTTP: no fixed, default or demo account is packaged, so open it immediately after first start and complete the Create Super Admin setup before anyone else who can reach the port claims it; anyone who can reach the port can also self-register a normal user account, so keep it on a trusted LAN only and never expose it to the internet.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: FormCMS sends no telemetry and makes no update check, and Google Analytics is off unless you enable it with your own measurement ID. The AI assistant sends nothing outside until you enter your own OpenAI or Gemini API key in the settings; then your prompts and the schema or content they refer to go to that provider (api.openai.com or generativelanguage.googleapis.com). Importing the optional demo data, if you choose it, downloads a zip from the upstream GitHub repository. GitHub sign-in, SMTP and external databases are only used if you configure them. The admin panel and API at http://<NAS>:19047/mate/ are plain HTTP: no fixed, default or demo account is packaged, so open it immediately after first start and complete the Create Super Admin setup before anyone else who can reach the port claims it; anyone who can reach the port can also self-register a normal user account, so keep it on a trusted LAN only and never expose it to the internet.
