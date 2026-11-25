# GreenHouse firmware releases

Firmware updates for GreenHouse grow boxes. This repository holds releases
only, no source code.

Each release carries:

- `greenhouse-<version>.bin` — the firmware image, **encrypted and signed**.
  It installs only on GreenHouse boxes; on any other device it is useless.
- `manifest.json` — version, size, checksum and release notes that the box
  reads when you press «Проверить обновления» / "Check for updates".

## How to update a box

- **From the internet:** open the box dashboard → «Об устройстве» / About →
  «Проверить обновления» / Check for updates → «Установить» / Install.
- **From a file:** download `greenhouse-<version>.bin` from the latest release
  on your phone, then «Об устройстве» → «Обновить из файла» / Update from a file.

Update only while the box is being serviced, with no crop inside: all loads
are switched off for the whole update.
