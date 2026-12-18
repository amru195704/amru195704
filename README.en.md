<h1 align="center">y4u</h1>

<p align="center"><em><a href="README.md">日本語</a> ｜ English</em></p>

<p align="center">
  I build non-business software, mainly in the CAD / GIS and engineering domains.<br>
  Currently building surveying / geodesy apps for iOS and desktop tools for searching and comparing huge files (the UwView series).
</p>

<p align="center">
  <img alt="C" src="https://img.shields.io/badge/C-00599C?logo=c&logoColor=white">
  <img alt="C++" src="https://img.shields.io/badge/C++-00599C?logo=cplusplus&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white">
  <img alt="C#" src="https://img.shields.io/badge/C%23-512BD4?logo=csharp&logoColor=white">
  <img alt="Swift" src="https://img.shields.io/badge/Swift-F05138?logo=swift&logoColor=white">
</p>

---

## 📱 Released apps

> This page is the front door. Details, install steps and measurements are in each repository's README and `docs/`; articles are on the official sites.

### Search and compare huge files — the UwView series (Windows, macOS, Linux)

**Search with UwView, compare with UwDiff.** Each ships a GUI and a CLI in one package. Website: [uvp.y42u.net](https://uvp.y42u.net/en/)

| App | CLI | What it does | Get it |
| --- | --- | --- | --- |
| **[UwView](https://github.com/amru195704/UwView)** | `uvf` | A viewer for opening and searching huge logs and text. Search from the CLI and send the hits straight to the window with `-open`. Also searches inside 7 compression formats (gz, bz2, xz, lzma, zst, lz4, br) and the text of Word, Excel and PDF files | [Download](https://uvp.y42u.net/en/uw-downloads-en/#uwview) · [Releases](https://github.com/amru195704/UwView/releases/latest) · Homebrew · Scoop · Snap · [try it in the browser](https://amru195704.github.io/UwView/) |
| **[UwVGrep](https://tech-en.y42u.net/uwvgrep/)** (formerly UwView Pro) | `uvg` | The paid edition of UwView (formerly UwView Pro; `uvp` still works). It saves an index (`.uwvz`), so from the second time on files open instantly and searches are faster; keep originals at about 1/9 the size and still read them. Editing via the Edit Upgrade. With MCP for AI tools (`uvg mcp`) | [Download](https://uvp.y42u.net/en/uw-downloads-en/#uwvgrep) · [Product page](https://tech-en.y42u.net/uwvgrep/) (7-day trial) |
| **[UwVCmp](https://tech-en.y42u.net/uwvcmp/)** | `uvc` | The step up from UwDiff: compares indexes (`.uwvz`) as they are and saves the result so you can ask it again and again. With MCP for AI tools (`uvc mcp`) | [Download](https://uvp.y42u.net/en/uw-downloads-en/#uwvcmp) · [Product page](https://tech-en.y42u.net/uwvcmp/) (7-day trial) |
| **[UwDiff](https://github.com/amru195704/UwDiff)** | `uvd` | Compares two files or two folders: text, CSV/TSV/Excel matched by key columns (row order may differ), compressed files, and the text of Word/Excel/PDF; UTF-8, Shift-JIS, EUC-JP and UTF-16 | [Download](https://uvp.y42u.net/en/uw-downloads-en/#uwdiff) · [Releases](https://github.com/amru195704/UwDiff/releases/latest) · Homebrew · Scoop · Snap · [Overview](https://uvp.y42u.net/en/uwdiff-en/) |

```bash
# Install UwView (this also gives you the uvf command)
brew install --cask amru195704/uwview/uwview                                         # Mac (Homebrew)
scoop bucket add uwview https://github.com/amru195704/scoop-uwview; scoop install uwview   # Windows (Scoop)
sudo snap install uwview                                                             # Linux (Snap Store)
# Install UwDiff (this also gives you the uvd command)
brew install --cask amru195704/uwview/uwdiff                                         # Mac (Homebrew)
scoop install uwdiff                                                                 # Windows (Scoop, once the bucket above is added)
sudo snap install uwdiff                                                             # Linux (Snap Store)
```

### Check what fills your disk — UwDChk (Windows, macOS and Linux)

| App | CLI | What it does | Get it |
| --- | --- | --- | --- |
| **[UwDChk](https://tech-en.y42u.net/uwdchk/)** | `udchk` (alias `udc`) | Sorts what fills your disk into deletable, review, keep and unclassified, with what each item is and what breaks if you delete it. From the second scan it reads only what changed. GUI, CLI and MCP for AI tools (`udchk mcp`, with no tool that deletes) | [Download](https://uvp.y42u.net/en/uw-downloads-en/#uwdchk) · [Product page](https://tech-en.y42u.net/uwdchk/) · [Polar](https://buy.polar.sh/polar_cl_8frOnMrnqOht96glw92hWeZVQ1hOA9QXSGPTU4YJsuK) (7-day trial) |

### Surveying and geodesy (iOS)

A family of apps specialized for Japan's geodetic systems, supporting fieldwork and learning in surveying and geodesy.

| App | Description | Links |
| --- | --- | --- |
| **JP-GeoConverter Pro** | Dedicated coordinate-conversion app. World geodetic / Japan plane-rectangular systems, with semi-dynamic and steady-state crustal-movement correction. File-format conversion reads 18 formats and writes 13 — over 600,000 combinations of format and coordinate system | [App Store](https://apps.apple.com/jp/app/geoconverter-pro/id6761740960) ・ [Web](https://gcpro.y42u.net/) |
| **JP-GeoPrism** | Learning app that visualizes datum shifts and the geoid on maps and heatmaps | [App Store](https://apps.apple.com/app/id6780149823) ・ [Web](https://gmp.y42u.net/) |
| **GeoDiveExa** | High-precision RTK-GNSS survey app (the origin of the coordinate-conversion engine) | [Web](https://y42u.net/tec001/) |

> **JP-GeoConverter Pro** and **JP-GeoPrism** share **GeoCoreJP** (a Swift Package), the coordinate-conversion engine extracted from GeoDiveExa.

### Surveying and geodesy (Windows, macOS, Linux)

| App | CLI | What it does | Get it |
| --- | --- | --- | --- |
| **[UwGCnv](https://tech.y42u.net/uwgcnv/)** | `ugc` | The desktop version of JP-GeoConverter Pro (same calculation core as the iPhone app). Converts Japanese datums and coordinate systems (reads 18 file formats, writes 13), measures distances and areas, and looks up the geoid height and earthquake corrections at a point. GUI, CLI and MCP for AI tools (`ugc mcp`) | [Download](https://uvp.y42u.net/en/uw-downloads-en/#uwgcnv) · [Product page](https://tech.y42u.net/uwgcnv/) (Japanese; trial available) |

---

## 📚 Kindle books (now on sale)

Four books — read / build / play / handle — explaining how Japan's geodetic systems work, now available on Kindle (in Japanese, Kindle Unlimited eligible):

- [*Understanding Japan's Geodetic Systems*](https://www.amazon.co.jp/dp/B0H971W8WX) — why Japan's map coordinates keep shifting, told as one story from TOKYO to JGD2024
- [*Understanding Japan's Geodetic Systems — Implementation*](https://www.amazon.co.jp/dp/B0H97LPNH3) — build a coordinate-conversion engine in Python and match GSI's official results to 1 mm
- [*Japan's Geodetic Systems Q&A*](https://www.amazon.co.jp/dp/B0HF4SJC1L) — 147 quiz questions (2nd edition) on maps, GPS and coordinates; test yourself, then dive into vol. 1
- [*Japan's Geodetic Systems — Data Formats*](https://www.amazon.co.jp/dp/B0HRDW8RQM) — which "ruler" are the coordinates in that file written with? CSV, Shapefile, SIMA, DXF and more, compared format by format

> 🎁 All four volumes are included in **Kindle Unlimited** (free to read for members).

The test Python scripts used in the "Run it in Python to verify" sections of the Implementation volume are published under [geodetic-book-py](geodetic-book-py/README.md), and the code (`geofs`) for the Data Formats volume under [geodetic-book4-py](geodetic-book4-py/README.md) (both MIT-licensed).

---

## 📝 Note (alternate-history fantasy, in Japanese)

*Shin Nirenkanki* — an alternate-history fantasy that ties 400 years of Japan, from the Warring States period to the modern World Cup, together through a "prophecy of the ring." Japanese only.

**📖 Now on Kindle.** The main story is complete in six volumes, with side stories following — each narrative volume pairs with an "answer-check" companion that sorts fact from fiction. Start with [vol. 1](https://www.amazon.co.jp/dp/B0HC2Y5T6L). (The old paid note.com content has been taken down and folded into the Kindle edition.)

Free pieces on note.com (in Japanese):

- A 5-minute intro for newcomers [note.com](https://note.com/amru1957/n/nec43a60fb81d)
- To mark the finale: a first-time AI reads all six volumes in one go — praise and pans as they came [note.com](https://note.com/amru1957/n/ncf1ea19b6ffe)
- Making-of: "I published eight novels in twelve days (and every cost involved)" [note.com](https://note.com/amru1957/n/n2cc8755586a2)

---

## 🧰 Projects (GitHub)

| Repository | Description | License |
| --- | --- | --- |
| [**UwView**](https://github.com/amru195704/UwView) | Viewer for gigantic text and logs, plus the `uvf` CLI (Avalonia / .NET 10 · Windows / macOS / Linux / WASM). Automatic encoding detection, full-text search, real-time tail. **Verified up to 258.68 GB / 4,509,830,821 lines** (OpenStreetMap for the whole USA expanded to XML, measured with UwView Pro) | [UwView License](https://github.com/amru195704/UwView/blob/main/LICENSE) |
| [**UwDiff**](https://github.com/amru195704/UwDiff) | Tool for comparing two files or folders, plus the `uvd` CLI (.NET 10 · Windows / macOS / Linux). Key matching of two 10 GB CSV files in about 21 s, two 10 GB text files in about 21 s (measured on a Mac mini M4; [full tables, conditions and losses](https://github.com/amru195704/UwDiff/blob/main/docs/benchmarks.md)) | [UwDiff License](https://github.com/amru195704/UwDiff/blob/main/LICENSE) |
| [homebrew-uwview](https://github.com/amru195704/homebrew-uwview) · [scoop-uwview](https://github.com/amru195704/scoop-uwview) · [snap-uwview](https://github.com/amru195704/snap-uwview) | Package definitions for installing UwView with Homebrew, Scoop and the Snap Store | — |
| [**geodetic-book-py**](geodetic-book-py/README.md) | Python scripts for checking the results in *Understanding Japan's Geodetic Systems — Implementation* | MIT |
| [**geodetic-book4-py**](geodetic-book4-py/README.md) | Python examples for *Japan's Geodetic Systems — Data Formats* (the `geofs` intermediate format, per-chapter examples, readers/writers) | MIT |
| [**runlogger**](https://github.com/amru195704/runlogger) | A Flutter test app partially recreating the old Objective-C iOS app "RunLogger" (for evaluating AI features) | Open source |
| [**RunloggerSWUI**](https://github.com/amru195704/RunloggerSWUI) | The same "RunLogger" partially recreated in SwiftUI (for evaluating AI features) | Open source |

> **UwView / UwDiff license**: PolyForm Internal Use License 1.0.0 plus a permission to redistribute the official binaries as packages. Free for personal and internal business use; redistribution or bundling needs a separate commercial license; not open source. See each repository's [LICENSE](https://github.com/amru195704/UwView/blob/main/LICENSE) and the [License](https://github.com/amru195704/UwView/blob/main/README.en.md#license) section of its README.
>
> **Measured numbers** (against klogg, ripgrep and others, on three OSes) live in the [UwView README](https://github.com/amru195704/UwView/blob/main/README.en.md) and the [benchmark index](https://uvp.y42u.net/en/benchmarks-en/).

---

## 🧭 How it evolved

My personal iOS / cross-platform apps grew out of **RunLogger**, a GPS-logging app.

```mermaid
flowchart LR
    CADGIS["CAD/GIS<br/>C/C++"] --> RL["RunLogger<br/>Objective-C<br/>GPS logging"]
    CADGIS --> UW1995
    RL --> GDE["GeoDiveExa<br/>C# / .NET MAUI<br/>RTK-GNSS"]
    GDE --> NAVI["Pedestrian nav<br/>for the visually<br/>impaired<br/>(contract)"]
    GDE --> TEST["runlogger<br/>RunLoggerSWUI<br/>AI feature tests"]
    TEST --> SWIFT["JP-GeoConverter<br/>Pro<br/>JP-GeoPrism<br/>Swift"]
    SWIFT --> UGC["UwGCnv<br/>desktop version<br/>C# / Avalonia<br/>with MCP"]
    UW1995["UwView 1995<br/>C++<br/>on Vector"] --> UW2026["UwView 2026<br/>C# / Avalonia<br/>full rebuild"]
    UW2026 --> UWPRO["UwVGrep<br/>formerly<br/>UwView Pro<br/>fast edition<br/>with MCP"]
    UW2026 --> UVD["UwDiff<br/>C# / Avalonia<br/>comparison tool"]
    UVD --> UVC["UwVCmp<br/>step-up from<br/>UwDiff<br/>with MCP"]
```

Starting from RunLogger (GPS logging), I built **GeoDiveExa** (C#). I then developed, under contract, a **pedestrian navigation app for the visually impaired** (an iOS app that uses *image recognition* as a substitute for sight and *voice* for control). As an **AI feature study** I prototyped runlogger / RunLoggerSWUI, and applied what I learned to build **JP-GeoConverter Pro / JP-GeoPrism** in Swift, followed by **UwGCnv**, the desktop version of JP-GeoConverter Pro (Windows, macOS, Linux; same calculation core as the iPhone app).

**UwView** has a separate origin: a large text viewer I first wrote in **C++** in 1995 (published on Japan's "Vector" archive), fully rebuilt in **C# / Avalonia** in 2026, and now extended into the high-speed **UwVGrep** (formerly UwView Pro), the sister comparison tool **UwDiff** and its step-up **UwVCmp**. In December 2026, after letting an AI clean up my disks, I released **UwDChk** (macOS), a tool for checking what fills a disk.

---

## 👤 Background

- **Experience**: 40+ years of software development. I specialize in non-business engineering domains, from CAD / GIS to radio and geodesy.
- **Highlights**:
  - **A CAD system I developed ~40 years ago (early 1980s) on an Apollo workstation is still in use today as a CATV (cable-TV) design CAD** ([the story from back then](https://y42u.net/tec001/2024/06/17/1980/))
  - **Developed a radio-wave propagation simulator during the transition to terrestrial digital broadcasting**
  - Developed a CAD system for creating car-navigation map data
- **Main field**: CAD / GIS and engineering software (non-business)
- **Qualification**: First-Class Radio Engineer (now First-Class Technical Radio Operator for On-The-Ground Services)
- **Now**: developing surveying / geodesy apps for iOS and desktop tools for huge files (the UwView series)

## 🛠 Tech stack

- **Languages**: C / C++ / Python / C# / Swift
- **iOS**: Swift / SwiftUI / MapKit
- **Cross-platform**: .NET MAUI (field apps) · Avalonia UI (desktop / WASM) · Flutter
- **Domains**: CAD (CATV design / car-navigation map data) · GIS · RTK-GNSS positioning · geodetic-datum conversion (TKY2JGD / semi-dynamic / pos2jgd) · coordinate projection · image recognition · speech recognition

---

<p align="center"><sub>🌐 <a href="https://y42u.net/">y42u.net</a></sub></p>
