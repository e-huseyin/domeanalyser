# RTI Dome Analyser

![RTI Dome Analyser interface](interface.png)

A standalone, browser-based tool for analysing RTI dome light-position data and normal maps. No installation, no server, no dependencies — open `analyser.html` directly in any modern browser.

---

## Features

| Feature | Description |
|---------|-------------|
| **3D dome visualiser** | Interactive hemisphere showing LED positions from `.lp`, `.dome`, `.obj`, or `info.json` files |
| **Multi-file comparison** | Load multiple datasets simultaneously and overlay them on the same hemisphere |
| **PTM quality metrics** | Reads `info.json` scale/bias coefficients and flags out-of-range values |
| **Normal map analysis** | Drop a normal map image to display hemisphere distribution, inclination histogram, and azimuth rose |
| **Heatmap modes** | INC · FLAT · CURL · HEIGHT — see below |
| **3D plane viewer** | Renders the normal map as a lit 3D surface (Three.js, loaded on demand) |
| **Sphere Scale tool** | Derive image width in mm by measuring a calibration sphere in a photograph |

---

## Usage

Open `analyser.html` in a browser and drag files onto the window:

| File type | Description |
|-----------|-------------|
| `.lp` | RTI light position file |
| `.dome` | RelightLab dome calibration file |
| `.obj` | 3D vertex file (light positions as vertices) |
| `info.json` | RelightLab output metadata |
| `.jpg` / `.png` | Normal map image (RGB-encoded) or calibration sphere photograph |

Multiple files can be loaded simultaneously. Use the file chips at the top to toggle or remove individual datasets.

---

## Heatmap Modes

Available when a normal map image is loaded.

| Mode | What it shows |
|------|---------------|
| **INC** | Inclination angle of each surface normal from vertical — blue = flat, red = steep |
| **FLAT** | Raw nz component as greyscale — white = flat (nz ≈ 1), black = vertical |
| **CURL** | Local curvature — angular difference between neighbouring normals — blue = smooth, red = sharp edge |
| **HEIGHT** | High-pass filter on nz — blue = local depression / incision, red = local relief |

---

## Supported Input Formats

The tool auto-detects the file type from the extension and content:

- **`.lp`** — standard RTI light position format (one direction per line, with or without filenames)
- **`.dome`** — RelightLab JSON calibration file (`directions` array)
- **`.obj`** — Wavefront OBJ, vertices interpreted as light positions
- **`info.json`** — RelightLab output; reads `lights`, `materials`, `nplanes`, `pixelSizeInMM`, `colorprofile`
- **Normal map image** — any RGB image where R=Nx, G=Ny, B=Nz (auto-detected by blue channel dominance)

---

## Requirements

No build step or package manager required. The only external resource loaded on demand is [Three.js](https://threejs.org) (via CDN), used only when the 3D plane viewer is activated.

---

**Author:** Hüseyin Erdoğan · [ORCID 0000-0002-2965-0918](https://orcid.org/0000-0002-2965-0918)  
**Licence:** MIT — see [LICENSE](LICENSE)
