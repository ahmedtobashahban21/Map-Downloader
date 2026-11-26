<!-- ═══════════════ HEADER ═══════════════ -->
<img width="100%" src="banner.png" alt="Map Tile Downloader" />

<div align="center">

![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white)
![WPF](https://img.shields.io/badge/WPF-Desktop-0078D4?style=for-the-badge&logo=windows&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Maps](https://img.shields.io/badge/Map_tiles-Offline-16A34A?style=for-the-badge&logo=openstreetmap&logoColor=white)
![Resume](https://img.shields.io/badge/Downloads-Resumable-0D9488?style=for-the-badge)

<br/>

**Pick the area, pick the zoom levels, press Start: get the map tiles you need for offline use.**

[Overview](#%EF%B8%8F-overview) · [Features](#-features) · [Screenshot](#-screenshot) · [How to use](#-how-to-use) · [How tiles work](#-how-map-tiles-work) · [Contact](#-contact)

</div>

---

## 🗺️ Overview

**Map Tile Downloader** is a Windows desktop application built with **C# and WPF**. It downloads **map tiles** for the locations you choose, across the **zoom levels** you choose, and saves them to a folder on your PC.

It's useful when an app or a team needs maps **without an internet connection**, for example in the field, in vehicles, or in closed networks. It can also **resume** an interrupted download: tiles already on disk are skipped, so you never start over after a long run.

<table>
<tr>
<td align="center" width="25%">📍<br/><b>Your area</b><br/><sub>Coordinates from a file</sub></td>
<td align="center" width="25%">🔍<br/><b>Zoom range</b><br/><sub>Minimum to maximum zoom</sub></td>
<td align="center" width="25%">💾<br/><b>Saved locally</b><br/><sub>In the folder you choose</sub></td>
<td align="center" width="25%">⏯️<br/><b>Resume</b><br/><sub>Skip tiles already downloaded</sub></td>
</tr>
</table>

---

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

### 📂 Input
- **Save path**: choose where the tiles are stored
- **Coordinate file**: upload the coordinates of the locations to download
- **Zoom levels**: set the **minimum** and **maximum** zoom

</td>
<td width="50%" valign="top">

### ⬇️ Download modes
- **Download from beginning**: fetch every tile from scratch
- **Continue downloading**: skip tiles that already exist and download only the missing ones
- One **Start** button to run the whole job

</td>
</tr>
</table>

---

## 📷 Screenshot

<div align="center">
<img src="Screenshot_1.png" alt="Map Tile Downloader UI" width="85%" />
</div>

---

## 🚀 How to use

| Step | Action |
|---|---|
| **1** | **Set the save path**: the folder where tiles will be stored |
| **2** | **Choose zoom levels**: the minimum and maximum zoom |
| **3** | **Upload coordinates**: a file with the locations of the area you want |
| **4** | **Select the mode**: *Download from beginning* or *Continue downloading* |
| **5** | **Start**: click the button and let it run |

> 💡 If a long download stops (lost connection, PC restart), run it again with **Continue downloading**. Only the missing tiles are fetched.

---

## 🧩 How map tiles work

Web maps are split into small square images called **tiles**, usually **256 × 256 px**.

```
Zoom 0  →        1 tile        (the whole world)
Zoom 1  →        4 tiles
Zoom 2  →       16 tiles
  ...
Zoom z  →   4^z tiles          (each level has 4× more tiles)
```

Each tile has an address of **zoom / x / y**. The app works out which tiles cover your coordinates at every zoom level between your minimum and maximum, then downloads them, typically saved as `zoom/x/y.png`.

⚠️ **Higher zoom = many more tiles.** One extra zoom level means about **4× more files**, so choose your maximum zoom carefully.

---

## 🛠️ Tech stack

| Part | Technology |
|---|---|
| Language | **C#** |
| UI | **WPF** (Windows Presentation Foundation) |
| Platform | **.NET**, Windows desktop |
| Networking | HTTP tile requests |

---

## ⚖️ Responsible use

Tile servers have **usage policies**. Many public servers, including OpenStreetMap's own tile servers, **don't allow bulk downloading**. Use a tile source that permits offline or bulk use, such as your own tile server or a provider plan that includes it, and follow its terms and attribution rules.

---

## 📬 Contact

<div align="center">

<a href="https://www.linkedin.com/in/ahmed-toba-7378b0206/"><img src="https://img.shields.io/badge/LinkedIn-Ahmed_Toba-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="mailto:ahmedtobashahban21@gmail.com"><img src="https://img.shields.io/badge/Email-Contact_me-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>

<br/><br/>

<sub>Built by <a href="https://github.com/ahmedtobashahban21">Ahmed Toba Shaban</a></sub>

</div>

<img width="100%" src="footer.png" alt="" />
