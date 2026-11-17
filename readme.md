# SPHY Model Graphical User Interface (SPHY GUI)

[![Latest Release](https://img.shields.io/github/v/release/JorisEekhout/sphy-gui?color=blue&label=latest%20release)](https://github.com/JorisEekhout/sphy-gui/releases/latest)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://gnu.org/licenses/gpl-3.0)

A standalone PyQt-based Graphical User Interface for configuring, running, and analyzing the **SPHY (Spatial Processes in HYdrology)** model.

---

## 🌍 Model Version & Scientific Scope

This GUI is built around a [extended version of the SPHY model](https://github.com/FutureWater/SPHY/tree/channel_module) developed and maintained by the **University of Murcia** and **CEBAS-CSIC**. 

Compared to the standard SPHY release, this version includes several advanced hydrological, geomorphological, and soil and water conservation capabilities:
* **Travel time routing**
* **Irrigation module**
* **Morphodynamics module**
* **Conservation module** (for evaluating Nature-based Solutions and land management practices)
* **Updated biophysical processes**, including recent improvements to the **dynamic vegetation**, **soil erosion**, and **sediment transport** modules

---

## 🚀 Downloads & Installation

Visit the [**Latest GitHub Release**](https://github.com/JorisEekhout/sphy-gui/releases/latest) to download the installer:

| Installer Package | Target Audience | File |
| :--- | :--- | :--- |
| **Full Installer** | First-time setup / standalone install | `SPHY_Setup_v1.x.exe` |
| **Update Patch** | Upgrading an existing SPHY installation | `SPHY_Update_v1.x.exe` |
| **Source Archive** | Standalone Python environment | `src_archive_v1.*.zip` |

### What the Installer Does
The full Windows installer (`SPHY_Setup_v1.*.exe`) sets up a completely self-contained modeling workspace without requiring a pre-existing Python installation:
1. Installs **Micromamba** and automatically builds a dedicated Python environment containing all required geospatial and scientific libraries.
2. Deploys both the **SPHY model source code** and the **SPHY GUI application** into your local installation directory.
3. Creates a Desktop shortcut for direct launch.

### Option A: Standard Windows Installation
1. Download the latest **`SPHY_Setup_v1.*.exe`**.
2. Run the installer and follow the setup wizard. We recommend to install the GUI at `C:\SPHY_Model`.
3. Launch the application from your Desktop shortcut.

### Option B: Upgrading Existing Installations
If you already have a previous SPHY GUI installation, download and run the latest **`SPHY_Update_v1.*.exe`** to update the model and GUI source code without rebuilding the Micromamba Python environment.

---

## 💻 Running from Source

If you prefer running the GUI directly within your own Python environment:

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/JorisEekhout/sphy-gui.git](https://github.com/JorisEekhout/sphy-gui.git)
   cd sphy-gui
   ```

2. **Set up dependencies:**
   Ensure you have Python 3.12+ installed along with PyQt5 and the required SPHY model dependencies (such as PCRaster and NumPy).

3. **Launch the interface:**
   ```bash
   python main.py
   ```

---

## 📄 Citation & License

This project is distributed under the GNU General Public License v3.0. See `LICENSE` for details.