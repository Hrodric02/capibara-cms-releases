# Capibara CMS — Official Releases

Official public distribution repository for **Capibara CMS** installable release packages (`.zip`), SHA-256 checksums, and cryptographically signed update manifests (`release.json`).

Capibara CMS is a lightweight, headless/API-first PHP 8.2+ / MariaDB / MySQL content management system designed for shared hosting without Node.js in production, featuring Astro-based precompiled themes, Builder V2, built-in SEO/AEO/GEO metadata, and an MCP server.

---

## Current Status: Alpha (Pre-release)

Capibara CMS is currently in **Alpha**. Releases tagged as `alpha` / `*-alpha*` are **pre-releases** intended for testing, evaluation, and controlled deployments. Always back up your database and files before upgrading.

---

## Downloading the Installer

> **Important:** GitHub's automatic **"Source code (zip)"** and **"Source code (tar.gz)"** archives are **NOT** the Capibara CMS installer. They only contain repository metadata files from this distribution repository and cannot install Capibara CMS.

To install Capibara CMS:

1. Open the **[Releases](https://github.com/Hrodric02/capibara-cms-releases/releases)** page.
2. Under **Assets**, download the official installable archive named **`capibara-cms-<version>.zip`** (for example, `capibara-cms-1.0.0-alpha.1.zip`).
3. Verify the archive integrity using the published **SHA-256** checksum before uploading it to your server.
4. Extract the ZIP on your PHP 8.2+ hosting (Apache `public_html/` or Nginx/CloudPanel with webroot `public/`) and complete the web installer.

---

## In-Panel Updates & Cryptographic Verification

Capibara CMS supports signed in-panel updates from **Admin → Updates** with two restricted official channels:

- **Stable (`stable`):** tracks official final releases (`releases/latest/download/release.json`). Never offers Alpha/pre-release builds.
- **Alpha / Testing (`alpha`):** tracks pre-release builds (`releases/download/alpha/release.json`), clearly labeled as preliminary in the admin panel.

Every `release.json` manifest is signed offline with **ECDSA P-256 (`SHA-256`)**. The CMS verifies both the cryptographic signature (authenticity) and the package SHA-256 hash and size (integrity) before modifying any file.

---

## License & Third-Party Notices

- **License:** Capibara CMS is licensed under **`GPL-2.0-or-later`** (GNU General Public License v2.0, or at your option, any later version). See [`LICENSE`](LICENSE) for the full text of GNU GPL version 2.
- **Third-Party Software:** Bundled third-party components and their respective licenses are documented in [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md).
