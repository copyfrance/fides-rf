# FIDES RF Tools — LTspice Smith Chart Viewer & 1–30 MHz 1 W Linear HF PA

[![Live Tool](https://img.shields.io/badge/GitHub%20Pages-Live%20Viewer-059669?style=flat-square)](https://copyfrance.github.io/fides-rf/)
[![Languages](https://img.shields.io/badge/UI%20Languages-EN%20%7C%20FR%20%7C%20KO%20%7C%20JA-1d4ed8?style=flat-square)](https://copyfrance.github.io/fides-rf/)
[![Company](https://img.shields.io/badge/FIDES%20Inc-Paris%2C%20France-1b365d?style=flat-square)](https://www.standbyzero.com)

An offline-capable, zero-dependency **LTspice Smith Chart Viewer** web tool paired with a **1–30 MHz, 1 W (+30 dBm) Linear HF Power Amplifier (`NJV4031NT1G`)** design, LTspice simulation file, and RF analysis documentation developed by **FIDES Inc (Paris, France)**.

---

## Live Web Tool (GitHub Pages)

- **Open Interactive Smith Chart Viewer:** `https://copyfrance.github.io/fides-rf/`

---

## Smith Chart Viewer Features (`index.html`)

- **Multilingual UI:** Instant 4-language switching (**English**, **Français**, **한국어**, **日本語**) with automatic preference persistence.
- **Native LTspice Export Parsing:** Paste text or drag-and-drop `.txt` files exported from LTspice (`File -> Export data as text`).
  - Automatically detects **Cartesian (`re, im`)** and **Polar (`dB, deg`)** formats.
  - Automatically converts **Impedance traces (`Zin`, `Zout`)** into reflection coefficients ($\Gamma$) for any custom reference impedance $Z_0$ (default `50 Ω`).
- **RF Overlays:** Toggleable **VSWR 2.0:1** and **VSWR 1.5:1** circles, plus **Admittance (Y-grid)** circles.
- **Real-Time Hover Readout:** Displays exact **Frequency**, **$Z = R \pm jX\ (\Omega)$**, **equivalent series $L$ or $C$**, **$\Gamma\angle^\circ$ (dB)**, and **VSWR**.
- **Vector SVG Export:** One-click **`Save SVG`** exports a clean vector Smith Chart with the **FIDES Inc** title block for Word, PowerPoint, or engineering reports.

---

## Hardware Design: 1–30 MHz 1 W HF Linear PA (`27cb/`)

- **Active Device:** `onsemi NJV4031NT1G` (`LCSC: C899946`, SOT-223, `40 V / 3 A / 2 W`, $f_T = 215\text{ MHz}$)
- **Operating Conditions:** `+12V_PA` single supply, Class-AB (`I_CQ ≈ 125 mA`), `+20 dBm` input $\rightarrow$ **`+30 dBm` (1 W)** output
- **Optimized Gain Flattening:** `R_sh = 27 Ω` (+ `180 nH`), `R_f = 200 Ω` (+ `1.2 µH`), `R_in1 = 22 Ω // 470 pF`
- **Thermally Coupled Bias:** `1N4148` diode thermally bonded to the `Q2` collector copper pad + `2N3904` emitter follower
- **Output Transformer (`T1`):** `BN43-202` (`2T : 3T`, `11.56 µH : 26.01 µH`)
- Full RF calculations, Smith Chart tables, and linear PA specs are in [`docs/HF_1W_PA_Design_and_Analysis.md`](docs/HF_1W_PA_Design_and_Analysis.md).

---

## Quick Start: Exporting S-Parameters from `27cb/njv4031nt1g_1w_pa.asc`

`27cb/njv4031nt1g_1w_pa.asc` is pre-configured with **`V_RF` (`Rser = 50 Ω`)** and **`.net I(R_load) V_RF`** for direct `50 Ω` S-parameter simulation:

1. Open `27cb/njv4031nt1g_1w_pa.asc` in LTspice and click **Run**.
2. In the plot window, add traces **`S11(v_rf)`** and **`S22(v_rf)`** (`Ctrl+A`).
3. Go to **File -> Export data as text**, select both traces (`Ctrl+Click`), choose **`Cartesian: (re, im)`**, and save as `.txt`.
4. Drag and drop the `.txt` file onto the Smith Chart Viewer (`index.html`).

---

## Repository Structure

```text
.
├── index.html                           # Multilingual LTspice Smith Chart Viewer
├── README.md                            # Project overview & quick start
├── docs/
│   └── HF_1W_PA_Design_and_Analysis.md  # NJV4031NT1G 1W PA design & RF analysis
└── 27cb/
    ├── njv4031nt1g_1w_pa.asc            # Pre-configured LTspice file (R_sh=27Ω, R_f=200Ω)
    ├── njv4031nt1g_1w_pa_final.svg      # Final circuit schematic
    └── njv4031n_smith_chart.svg         # Analytical S11/S22 Smith Chart plot
```

---

## License & Contact

Released under the **MIT License**.

**FIDES Inc** — Paris, France  
- Email: [info@standbyzero.org](mailto:info@standbyzero.org)  
- Website: [https://www.standbyzero.com](https://www.standbyzero.com)
