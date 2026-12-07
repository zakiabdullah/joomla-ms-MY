# Changelog

All notable changes to the Malay (ms-MY) language pack are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Tags use `<Joomla 5 version>v<n>`; every release ships both the Joomla 5
and the Joomla 6 package.

## [Unreleased]

## [5.4.12v3] - 2026-12-07

Packages: `ms-MY_joomla_lang_full_5.4.12v3.zip` 5.4.12.3 (Joomla 5.4.12) and
`ms-MY_joomla_lang_full_6.2.2v3.zip` 6.2.2.3 (Joomla 6.2.2).

### Changed
- Istilah teknikal yang masih dalam bahasa Inggeris kini diterjemah: *Output Buffering* →
  **Penimbal Output** (Maklumat Sistem, sama seperti pemasang), *Script hashes* / *Style hashes* →
  **Hash skrip** / **Hash gaya** (pemalam Sistem - HTTP Headers). Kedua-dua istilah direkodkan dalam GLOSSARY.md.

## [5.4.12v2] - 2026-12-07

Packages: `ms-MY_joomla_lang_full_5.4.12v2.zip` 5.4.12.2 (Joomla 5.4.12) and
`ms-MY_joomla_lang_full_6.2.2v2.zip` 6.2.2.2 (Joomla 6.2.2).

### Added
- Terjemahan awal untuk pemalam baharu Joomla 7.0, **Kelakuan - Keserasian Ke Belakang 7**
  (`plg_behaviour_compat7`). Liputan 100% berbanding `7.0-dev`.

### Fixed
- Pakej Joomla 6: penerangan pemalam **Kelakuan - Keserasian Ke Belakang 6** kini mengikut teks
  Joomla 6 (keserasian ke belakang dengan Joomla 5). Sebelum ini ia memaparkan teks Joomla 5,
  "Pemalam ini hendaklah didayakan sebelum mengemas kini kepada Joomla 6."
- Nama pemalam itu ialah "… Ke Belakang 6" seperti en-GB (sebelum ini "6.0").

### Tooling
- The weekly sync check also compares with `7.0-dev` (against the `j6` tree; not part of the badge).

## [5.4.12v1] - 2026-12-07

Packages: `ms-MY_joomla_lang_full_5.4.12v1.zip` 5.4.12.1 (Joomla 5.4.12) and
`ms-MY_joomla_lang_full_6.2.2v1.zip` 6.2.2.1 (Joomla 6.2.2).

### Changed
- Pakej disasarkan kepada Joomla 5.4.12 dan 6.2.2. Kedua-dua keluaran Joomla ini tidak mengubah
  sebarang rentetan bahasa, jadi terjemahan sama seperti 5.4.11v3 dan kekal 100% lengkap.

## [5.4.11v3] - 2026-11-27

Packages: `ms-MY_joomla_lang_full_5.4.11v3.zip` 5.4.11.3 (Joomla 5.4.11) and
`ms-MY_joomla_lang_full_6.2.1v3.zip` 6.2.1.3 (Joomla 6.2.1).

### Added
- Terjemahan awal untuk 11 kunci baharu Joomla 6.3: pemilih fail, folder, imej dan video
  (`JLIB_FORM_SELECT_*`, `JLIB_FORM_CHANGE_*`), dua ralat jenis menu, dan saiz ubah saiz imej
  mengikut folder (`plg_media-action_resize`). Liputan 100% berbanding `6.3-dev`.
- Changelog pakej boleh dilihat dalam Joomla: **Sistem → Urus → Sambungan → Changelog**.

### Changed
- Istilah diseragamkan merentas semua fail (147 baris dalam 34 fail) dan direkodkan dalam GLOSSARY.md:
  - *Associations*: **Perkaitan** (bukan *Persatuan*, yang bermaksud kelab); *dikaitkan*, *berkaitan*.
  - *Featured*: **Ditampilkan** (bukan *Pilihan*, yang juga bermaksud *Options*); *Feature*: **Tampilkan**,
    *Unfeature*: **Nyahtampil**, *Unfeatured*: **Tidak Ditampilkan**.
  - *Hits*: **Tontonan** (bukan *Capaian* / *Jumlah Dilihat*); *Access Levels*: **Tahap Akses**.
  - *Checked out*: **Didaftar Keluar** (bukan *Disemak Keluar*); *Ordering*: **Susunan** (bukan
    *Pengaturan* / *Pengisihan*); *Contact*: **Kenalan**; *Mobile*: **Telefon Bimbit**.
- Penerangan pakej dan sub-pakej dalam bahasa Melayu, sama seperti pakej rasmi Joomla.
- Nama fail pakej mengikut pakej bahasa rasmi dan menunjukkan versinya, contohnya
  `ms-MY_joomla_lang_full_6.2.1v3.zip` (sebelum ini `pkg_ms-MY_j6.zip`).

### Fixed
- Kemas kini 5.4.11.2 / 6.2.1.2 sentiasa muncul semula selepas dipasang: pakej v2 di
  downloads.joomla.org mengandungi manifest bertanda 5.4.11.1 / 6.2.1.1. Pakej v3 mempunyai versi
  yang betul, jadi kemas kini berhenti selepas dipasang.
- Pakej v2 juga memasang `installation_ms-MY.zip`, yang mencipta semula folder `installation/`
  pada laman. Pakej v3 hanya mengandungi laman, pentadbir dan API.

### Tooling
- `build/changelog-xml.php` generates `changelog.xml` (Joomla changelog format) from this file;
  `pkg_ms-MY.xml` points `<changelogurl>` to it and CI fails when it is out of date.
- GitHub Release packages use the repository manifests as they are, like Joomla core-translations
  does. Only `<version>` and `translationlist_<major>` change per target, as in the `j6` branch.
  The build fails when `pkg_ms-MY.xml` does not list exactly the sub-packages it built.
- `pkg_ms-MY.xml` has a `<creationDate>`. `build/bump.php` also updates it and the version table in
  the README. `build/build.config.json` only holds the language tag and the targets.
- `SHA256SUMS.txt` is written with LF line endings, so `sha256sum -c` works on Linux and macOS.
- CI bans *persatuan*, *disemak keluar*, *pengaturan*, *pengisihan*, *capaian* and *jumlah dilihat*.

## [5.4.11v1] - 2026-11-27

Packages: `pkg_ms-MY_j5.zip` 5.4.11.1 (Joomla 5.4.11) and `pkg_ms-MY_j6.zip` 6.2.1.1 (Joomla 6.2.1).

### Added
- Terjemahan untuk enam kunci en-GB yang diperkenalkan atau belum disertakan dalam Joomla 5.4.11 dan 6.2.1.

### Changed
- Pakej disasarkan kepada Joomla 5.4.11 dan 6.2.1.
- Pakej binaan tidak lagi menyertakan `installation_ms-MY.zip`. Client `installation` dipetakan
  ke folder `installation/`, jadi pemasangannya mencipta semula folder itu pada laman produksi.
- Manifest sumber `install.xml` menggunakan hak cipta Joomla! Malaysia dan `authorUrl` penuh.

### Removed
- 626 obsolete keys and `api/language/ms-MY/lib_joomla.ini`. None of them exist in Joomla 5.4.11,
  5.4-dev, 6.2.1 or 6.2-dev, including wrong `TPL_CASSIOPEIA_POSITION_*` duplicates with
  underscores instead of hyphens.

### Fixed
- Susun atur ZIP subpakej bahasa supaya sepadan dengan manifest rasmi Joomla (`<folder>/</folder>`).
- Manifest sumber `install.xml` (site, administrator, api) kini memasang seluruh folder seperti
  en-GB. Senarai fail lama merujuk `api/.../lib_joomla.ini` yang telah dipadam (pemasangan API
  gagal) dan tertinggal 12 fail pentadbir, termasuk lawatan berpandu Joomla 6 dan PoW Captcha.
- "baharu" instead of "baru" for *new* in the site language file, "Pemalam" instead of
  "Plugin" in plugin descriptions, "penerangan" in sample data.
- "Pembalut" for the Wrapper component (same as the module), "Skema" in the Schema.org plugin,
  "Sistem - HTTP Headers" plugin name (HTTP Headers stays untranslated as en-GB requires).

### Tooling
- Glossary rules (`build/glossary-rules.json`) are enforced in CI.
- QA fails when a language `install.xml` lists a missing file or, without `<folder>/</folder>`,
  leaves a file out.
- `build/compare-ini.ps1` is removed; `build/check-translation.php --ref` covers it.
- Every text file ends with a newline (`.editorconfig`), and new keys follow the en-GB order.
- The deprecated `getIgnoredSearchWords()` in the administrator `localise.php` returns Malay
  words (`dan`, `di`, `pada`) instead of the English ones.
- `build/prune-obsolete.php` removes keys that no supported Joomla version uses.
- The weekly sync check opens, updates and closes a `sync` issue per Joomla branch.
- `j6` is merged from `j5` automatically on every push.
- Translation QA runs on every push/PR and is required for merging into `j5`.
- QA enforces en-GB "Do not translate 'X'" notes.
- Reproducible packages: fixed zip entry order and timestamps (`SOURCE_DATE_EPOCH` / commit time),
  LF line endings, manifest dates from the commit, so local and CI builds are byte-identical.
- `build/bump.php` bumps both targets (config, package manifest, source manifests) in one command;
  the legacy `build/build.php` builder is removed.
- PHP lint covers every PHP file on 8.1–8.4; Dependabot keeps GitHub Actions up to date.
- README badge with the translation coverage against Joomla 5.4 and 6.2, updated by the sync
  check (data on the `badges` branch).
- The `j6` branch is generated from `j5` plus the Joomla 6 adjustments (overrides applied, 6.x
  manifests, `translationlist_6`, `minimumJoomla` 6.0), because Joomla core-translations reads it
  directly. CI runs on `j5` only.
- Release notes come from this CHANGELOG (`build/release-notes.php`); the release fails when the
  section is missing or the tag does not match the j5 package version. `RELEASE_NOTES_*.md` and
  `tests/validate.php` are removed (XML validation moved into the QA tool).

## [5.4.10v1] - 2026-11-15

Packages: `pkg_ms-MY_j5.zip` 5.4.10.1 (Joomla 5.4.10) and `pkg_ms-MY_j6.zip` 6.2.0.1 (Joomla 6.2.0).

### Added
- All new strings for Joomla 5.4.10 and 6.2.0. The pack is at 100 % key coverage against `5.4-dev` and `6.2-dev`.
- Early translations for strings coming in Joomla 6.2.1: Smart Search ARIA label,
  Cassiopeia Extended, scheduler orphan filter, keyboard-shortcut timeout and the TOTP QR code alt text.
- `title` attributes on links in user action log, privacy and consent messages (Joomla 6.2 accessibility change).
- Joomla 6 specific overrides (`overrides/j6/`) for strings whose placeholders differ from Joomla 5,
  so the uninstall messages show the extension type and name, and accessible media labels show the media type.

### Fixed
- `JACTION_ADMIN` now reads "Konfigurasi ACL & Pilihan" (it was truncated to "Konfigurasi").
- Installation password message uses `%d` like en-GB.
- Consistent terminology across the pack: "pengatasan" for *override*, "penerangan" for *description*,
  "didaftar masuk" for *checked in*, "Daftar Masuk" for *Check-in*.
- Labels that added words not in the source (e.g. "Fail Audio" → "Audio", "Hari Relatif" → "Tarikh Relatif").

### Tooling
- New `build/check-translation.php` QA tool. It checks UTF-8/BOM, the strict `KEY="value"` format,
  duplicate keys, unescaped quotes and placeholder parity, and compares with official en-GB files.
- CI runs the QA tool on every change and compares with Joomla `5.4-dev` and `6.2-dev`. The weekly sync also covers the next minor branch.
- Releases include `SHA256SUMS.txt`.
- Added `CONTRIBUTING.md`, `GLOSSARY.md`, issue/PR templates, `.editorconfig` and `.gitattributes`.

## [5.4.9v2] - 2026-10-11
- Translation fixes for Joomla 5.4.9 and 6.1.4.

## [5.4.9v1] - 2026-10-11
- Malay language pack for Joomla 5.4.9 and 6.1.4.

## [5.4.8v1] - 2026-08-21
- Malay language pack for Joomla 5.4.8 and 6.1.3.

[Unreleased]: https://github.com/zakiabdullah/joomla-ms-MY/compare/5.4.11v3...j5
[5.4.11v3]: https://github.com/zakiabdullah/joomla-ms-MY/compare/5.4.11v1...5.4.11v3
[5.4.11v1]: https://github.com/zakiabdullah/joomla-ms-MY/compare/5.4.10v1...5.4.11v1
[5.4.10v1]: https://github.com/zakiabdullah/joomla-ms-MY/compare/5.4.9v2...5.4.10v1
[5.4.9v2]: https://github.com/zakiabdullah/joomla-ms-MY/compare/5.4.9v1...5.4.9v2
[5.4.9v1]: https://github.com/zakiabdullah/joomla-ms-MY/compare/5.4.8v1...5.4.9v1
[5.4.8v1]: https://github.com/zakiabdullah/joomla-ms-MY/releases/tag/5.4.8v1
