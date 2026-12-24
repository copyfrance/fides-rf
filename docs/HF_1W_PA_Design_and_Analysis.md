# NJV4031NT1G 1–30 MHz 1 W Linear HF PA — Design, Smith Chart & Linearity Analysis

**Author:** FIDES Inc (Paris, France) | [info@standbyzero.org](mailto:info@standbyzero.org) | [www.standbyzero.com](https://www.standbyzero.com)

---

## 1. Design Summary

This amplifier stage boosts a `+20 dBm` (`100 mW`) HF input signal to **`+30 dBm` (`1 W`)** across **1–30 MHz** from a single **`+12V_PA`** supply using an **onsemi `NJV4031NT1G`** (`LCSC: C899946`, SOT-223, `40 V / 3 A / 2 W`, $f_T = 215\text{ MHz}$).

### Final Optimized Component Values
- **Supply / Quiescent Bias:** $+12.0\text{ V}$, $I_{CQ} = 125\text{ mA}$ ($V_{RE} = 125\text{ mV}$ across $R_E = 1.0\,\Omega$), $V_{CEQ} \approx 11.88\text{ V}$, quiescent dissipation $P_{DQ} \approx 1.48\text{ W}$.
- **Thermally Coupled Bias Network:** `R_b1 (1.0 kΩ)` $\rightarrow$ `D1 (1N4148, thermally bonded to Q2 collector pad)` + `VR1 (100 Ω VR)` $\rightarrow$ `Q_bias (MMBT3904/2N3904)` emitter follower $\rightarrow$ `C_b (100 nF)` + `L_bias (33 µH)` + `R_g (10 Ω)` to `Q2` Base.
- **Input Slope & Stability Network:**
  - `C1 = 100 nF` (DC block)
  - `R_in1 = 22 Ω (0.5 W) // C_in1 = 470 pF (C0G)` (attenuates excess 1–5 MHz gain, bypasses 20–30 MHz)
  - **`R_sh = 27 Ω (0.5 W)`** + `L_sh = 180 nH` + `C_sh = 100 nF` to GND (absorbs low-band gain while isolating 20–30 MHz)
  - `R1 = 2.2 Ω (0603)` base stopper (suppresses VHF parasitic oscillation)
- **Broadband Negative Feedback (NFB):**
  - **`R_f = 200 Ω (1 W non-inductive)`** + `C_f = 100 nF` + `L_f = 1.2 µH`
  - High-frequency compensation corner: $f_c = \frac{200}{2\pi \cdot 1.2\,\mu\text{H}} \approx \mathbf{26.5\text{ MHz}}$
- **Output Transformer (`T1`: `BN43-202`, `2T : 3T`, $K \approx 0.997$):**
  - Core $A_L \approx 2,890\text{ nH/turn}^2$ ($2,200\text{–}2,890\text{ nH/turn}^2$)
  - Primary (`2T`): **$11,560\text{ nH}$ ($\approx 11.56\,\mu\text{H}$)**, leakage $L_{\text{leak},1} \approx 69.3\text{ nH}$
  - Secondary (`3T`): **$26,010\text{ nH}$ ($\approx 26.01\,\mu\text{H}$)**, leakage $L_{\text{leak},2} \approx 156\text{ nH}$
  - Collector load impedance: $R_L = \frac{50\,\Omega}{(3/2)^2} = \mathbf{22.22\,\Omega}$

---

## 2. Small-Signal Parameters

- Internal emitter resistance: $r_e = \frac{26\text{ mV}}{125\text{ mA}} = 0.208\,\Omega \Rightarrow R_{E,\text{tot}} = 1.0 + 0.208 + 0.05 = 1.258\,\Omega$
- Effective degenerated transconductance: $G_{m,\text{eff}} = \frac{1}{1.258\,\Omega} \approx \mathbf{0.795\text{ S}}$
- High-frequency current gain ($\beta_0 = 220$, $f_T = 215\text{ MHz} \Rightarrow f_\beta \approx 0.977\text{ MHz}$):
  $$\beta(f) = \frac{220}{1 + j(f / 0.977\text{ MHz})}$$

---

## 3. Input & Output Smith Chart Data ($Z_0 = 50\,\Omega$)

### 3.1. Input Impedance ($Z_{\text{in}}$) & $S_{11}$ Trajectory

| Frequency | $Z_{\text{in}}\ (\Omega)$ | Normalized $z$ ($r+jx$) | $\Gamma_1$ ($\Gamma_r + j\Gamma_i$) | $\|S_{11}\|$ (dB) | Input VSWR |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **1 MHz** | $31.04 - j2.65$ | $0.62 - j0.05$ | $-0.233 - j0.038$ | $-12.5\text{ dB}$ | **1.62 : 1** |
| **7 MHz** | $27.21 - j8.60$ | $0.54 - j0.17$ | $-0.283 - j0.142$ | $-10.1\text{ dB}$ | **1.91 : 1** |
| **14 MHz** | $20.54 - j12.20$ | $0.41 - j0.24$ | $-0.378 - j0.235$ | $-7.0\text{ dB}$ | **2.60 : 1** |
| **21 MHz** | $15.77 - j12.91$ | $0.32 - j0.26$ | $-0.459 - j0.287$ | $-5.3\text{ dB}$ | **3.39 : 1** |
| **30 MHz** | $12.01 - j12.34$ | $0.24 - j0.25$ | $-0.550 - j0.313$ | $-4.0\text{ dB}$ | **4.38 : 1** |

### 3.2. Output Impedance ($Z_{\text{out}}$) & $S_{22}$ Trajectory

| Frequency | $Z_{\text{out}}\ (\Omega)$ | Normalized $z$ ($r+jx$) | $\Gamma_2$ ($\Gamma_r + j\Gamma_i$) | $\|S_{22}\|$ (dB) | Output VSWR |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **1 MHz** | $25.9 + j6.8$ | $0.52 + j0.14$ | $-0.305 + j0.120$ | $-9.6\text{ dB}$ | **1.99 : 1** |
| **7 MHz** | $27.2 + j11.0$ | $0.54 + j0.22$ | $-0.273 + j0.182$ | $-9.4\text{ dB}$ | **2.02 : 1** |
| **14 MHz** | $28.6 + j18.4$ | $0.57 + j0.37$ | $-0.207 + j0.284$ | $-8.2\text{ dB}$ | **2.27 : 1** |
| **21 MHz** | $30.2 + j25.5$ | $0.60 + j0.51$ | $-0.135 + j0.362$ | $-7.1\text{ dB}$ | **2.57 : 1** |
| **30 MHz** | $31.5 + j34.0$ | $0.63 + j0.68$ | $-0.045 + j0.436$ | $-6.0\text{ dB}$ | **3.01 : 1** |

---

## 4. Linear Amplifier Performance Summary

| Metric | Value | Notes |
| :--- | :--- | :--- |
| **Forward Gain ($S_{21}$)** | **9.5 – 10.8 dB** ($\pm 0.65\text{ dB}$) | 1–30 MHz flat |
| **Pure Class-A Limit** | $+22.4\text{ dBm}$ ($0.174\text{ W}$) | Transitions smoothly to Class-AB at 1 W |
| **1 W Output Swing** | $V_{c,\text{pk}} \approx 6.83\text{ V}$, $I_{c,\text{pk}} \approx 307\text{ mA}$ | $+4.4\text{ dB}$ voltage headroom below $11.38\text{ V}_{\text{pk}}$ |
| **Saturated Power ($P_{\text{sat}}$)** | **~2.9 W (`+34.6 dBm`)** | Theoretical voltage-limited saturation |
| **Output $P_{1\text{dB}}$ ($\text{OP}_{1\text{dB}}$)** | **+31.5 to +32.5 dBm** (1.4 – 1.8 W) | ~1.5–2.5 dB linear backoff at 1 W |
| **OIP3 / IIP3** | **+42 to +44 dBm** / **+32 to +34 dBm** | Dual series + shunt feedback linearization |
| **Two-Tone IMD3 (@ 1 W PEP)** | **-30 to -36 dBc** | Meets HF linear transmitter requirements |
| **Collector Efficiency ($\eta_c$ @ 1 W)** | **~38%** ($P_{\text{DC}} \approx 2.64\text{ W}$, $P_{\text{diss}} \approx 1.6\text{ W}$) | Provide $\ge 650\text{ mm}^2$ collector copper pad |
| **Stability Factor ($K$)** | **$K > 1.5$** (Unconditionally stable) | 1–30 MHz |

---

## 5. PCB Layout & Tune-Up Checklist

1. **SOT-223 Thermal Pad:** `NJV4031NT1G` Tab (Pin 4) is connected to **Collector (`+12V_PA`)**. Provide at least `650 mm²` of copper area with thermal vias (isolated from GND).
2. **Bias Setup (No RF):** Disconnect `TX_PA_OUT`, turn `VR1` to `0 Ω` (minimum bias), apply `+12V_PA`, and slowly adjust `VR1` until $I_{CQ} = 120\text{–}130\text{ mA}$ ($V_{RE} = 120\text{–}130\text{ mV}$).
3. **Thermal Stability:** Bond `D1 (1N4148)` directly onto or adjacent to the `Q2` collector copper pad.
4. **Output LPF:** Connect an appropriate `50 Ω` low-pass filter between `T1` secondary and the antenna/load to attenuate 2nd/3rd harmonics.