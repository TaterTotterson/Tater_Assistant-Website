<div align="center">
  <a href="https://taterassistant.com">
    <img src="images/tater-repo-logo.png" alt="Tater Website" width="460"/>
  </a>
</div>
<h3 align="center">
  <a href="https://taterassistant.com">taterassistant.com</a>
</h3>

<p align="center">
  <a href="https://taterwakewords.com/">
    <img alt="Tater Wake Words: browse or request a wake word" src="https://img.shields.io/badge/Tater%20Wake%20Words-Browse%20and%20Request-F28C28?style=for-the-badge&amp;logo=googlechrome&amp;logoColor=white" />
  </a>
</p>

# Tater Assistant Website

Static website with a visitor-friendly homepage, installation picker, and searchable documentation. The Python generator keeps the detailed reference in sync with the Tater projects.

This repo is set up for a Linux host with this layout:

```text
/home/taterassistant/
  public_html/
    assets/
    ...
  scripts/
    build_wiki.py
    sync_wiki_sources.py
    Tater/
    Tater_Shop/
    Tater_Integrations/
    Tater-Native-Firmware/
```

## What it does

- builds the website into `public_html`
- reads core runtime and portal info from `Tater`
- reads Verbas inventory from `Tater_Shop/manifest.json`
- reads optional integration inventory from `Tater_Integrations/manifest.json`
- reads plugin detail metadata from the actual plugin files in `Tater_Shop/plugins`
- builds the Tater-themed HTTPS USB Flasher page with automatic, verified latest firmware plus Factory and OTA Keep Settings modes
- mirrors the current official firmware release into the website so browsers can download it without leaving the Tater flasher
- can clone/update all source repos automatically and rebuild the site when they change

## Main files

- `scripts/site_content.py`
  Homepage, installation picker, and Docs directory copy and markup. Edit these pages here so automatic rebuilds preserve changes.
- `scripts/build_wiki.py`
  Generates the HTML site in `public_html`, including the shared navigation and footer
- `scripts/sync_wiki_sources.py`
  Clones or updates `Tater`, `Tater_Shop`, `Tater_Integrations`, and `Tater-Native-Firmware`, then runs the wiki build when source heads change
- `scripts/.wiki-sync-state.json`
  Stores the last built source heads so unchanged runs can skip the rebuild
- `public_html/assets/`
  Shared CSS, JS, images, and the locally bundled USB flashing engine used by the generated site
- `public_html/assets/refresh.css`
  Shared visual system and responsive marketing layouts; technical component layouts remain in `site.css`
- `public_html/assets/site.js`
  Mobile navigation, accessible example/install tabs, Docs search, and technical directory filters

## Local preview

After generating the site, serve it from this checkout:

```bash
python3 -m http.server 8765 --bind 127.0.0.1 --directory public_html
```

Open `http://127.0.0.1:8765`. No Node build or frontend dependency install is required. The Nunito font is self-hosted under `public_html/assets/fonts` with its OFL license.

For source repos that live beside this checkout rather than inside `scripts/`, use:

```bash
TATER_WIKI_TATER_DIR=../Tater TATER_WIKI_TATER_SHOP_DIR=../Tater_Shop python3 scripts/build_wiki.py
```

The existing sync/rebuild command and `public_html` deployment layout still work. The homepage's macOS download and version come from Tater's release metadata.

## Requirements

- Python 3
- Git

## Manual build

If `scripts/Tater`, `scripts/Tater_Shop`, and `scripts/Tater_Integrations` already exist:

```bash
python3 /home/taterassistant/scripts/build_wiki.py
```

## Manual sync and rebuild

This is the normal command to run by hand:

```bash
python3 /home/taterassistant/scripts/sync_wiki_sources.py
```

What it does:

- clones `Tater` into `scripts/Tater` if missing
- clones `Tater_Shop` into `scripts/Tater_Shop` if missing
- clones `Tater_Integrations` into `scripts/Tater_Integrations` if missing
- clones `Tater-Native-Firmware` into `scripts/Tater-Native-Firmware` if missing
- fast-forwards clean repos
- skips rebuilds when nothing changed
- blocks rebuilds if a source repo is dirty or diverged

To let the website repo update itself before rebuilding, use:

```bash
python3 /home/taterassistant/scripts/sync_wiki_sources.py --self-update
```

With `--self-update`, the script fetches the current website checkout, fast-forwards it when possible, and re-runs the freshly pulled script before syncing `Tater` and `Tater_Shop`.
If a previous autostash left unresolved conflicts only in generated `public_html` files, the next self-update restores those generated files from `HEAD` and continues. Source-file conflicts still block the run.

Useful flags:

```bash
python3 /home/taterassistant/scripts/sync_wiki_sources.py --force-build
python3 /home/taterassistant/scripts/sync_wiki_sources.py --skip-fetch
python3 /home/taterassistant/scripts/sync_wiki_sources.py --allow-dirty-build
python3 /home/taterassistant/scripts/sync_wiki_sources.py --self-update
```

## Force rebuild

To force a rebuild even when the repo heads did not change:

```bash
python3 /home/taterassistant/scripts/sync_wiki_sources.py --force-build
```

To reset the sync state and let the next normal run rebuild:

```bash
rm -f /home/taterassistant/scripts/.wiki-sync-state.json
```

## Cron / Webmin

For a headless Linux server, use cron.

Cron line:

```cron
0 4,16 * * * /bin/bash -lc '/usr/bin/python3 /home/taterassistant/scripts/sync_wiki_sources.py --self-update >> /home/taterassistant/scripts/wiki-sync.log 2>&1'
```

Webmin cron job values:

- user: `taterassistant`
- minute: `0`
- hour: `4,16`
- command: `/bin/bash -lc '/usr/bin/python3 /home/taterassistant/scripts/sync_wiki_sources.py --self-update >> /home/taterassistant/scripts/wiki-sync.log 2>&1'`

For the Linux-specific sync notes, see `docs/auto-sync-linux.md`.

## Notes

- Keep `public_html/assets` in place. The generator writes HTML pages, but the site assets live there.
- Generated HTML should be treated as build output.
- The source of truth for plugin inventory is `Tater_Shop`.

## License and trademarks

This project is licensed under the [GNU Affero General Public License v3.0](LICENSE).

The Tater name and logo are governed by the [Tater Trademark Policy](TRADEMARKS.md).\n