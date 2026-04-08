# Photoelectric Effect — Virtual Experiment

An interactive browser simulation of the photoelectric effect, covering the quantum nature of light, the work function, stopping voltage, and the I–V characteristic of a photoelectric cell. Built for high-school and introductory university physics.

## How to Open

Open `index.html` in any modern browser. No installation or server required.

---

## Physics Covered

| Formula | What It Shows |
|---|---|
| E = hf | Photon energy is proportional to frequency, not intensity |
| KE_max = hf − φ | Maximum kinetic energy of emitted electrons |
| V_s = KE_max / e | Stopping voltage required to halt the fastest electrons |
| f₀ = φ / h | Threshold frequency below which no emission occurs |
| I ∝ intensity | Photocurrent is proportional to light intensity (not frequency) |

---

## Experiment Setup

The simulation renders a vacuum photoelectric tube with the following components:

- **Light source** — adjustable wavelength (150–700 nm) and intensity; colour matches the selected wavelength including UV (shown as violet/purple)
- **Cathode** — a metal plate from which electrons are ejected; tinted the characteristic colour of the selected metal
- **Anode (collector)** — a metal plate that collects emitted electrons; voltage relative to cathode is adjustable
- **Light beam** — a coloured trapezoid from lamp to cathode showing photon flux
- **Photon particles** — small glowing circles that travel from the lamp to the cathode surface and trigger electron emission
- **Electron particles** — cyan circles labelled e⁻ that travel from cathode to anode; decelerate and stop if the retarding voltage exceeds the stopping voltage
- **Circuit** — cathode and anode connected via an ammeter (A) and battery; animated dashed green lines indicate current flow
- **Energy level diagram** — drawn to the right of the tube showing the metal's bound-electron level, the vacuum level, and three arrows representing φ (work function), hf (photon energy), and KE_max (kinetic energy surplus)

---

## Panel Controls

### Light Source
- **Wavelength slider** (150–700 nm) — changes photon energy, beam colour, and particle colour; a colour preview bar updates in real time
- **Intensity slider** (5–100%) — changes how many photons are emitted per second and sets the saturation current I_sat; does not affect KE_max or the stopping voltage

### Cathode Metal
- **Metal dropdown** — selects the cathode material; changes the work function φ, the threshold wavelength λ₀, and the plate colour

### Collector Voltage
- **V_collector slider** (−5 to +5 V, step 0.1 V) — applies a potential difference between anode and cathode
  - Positive (accelerating): electrons are pulled toward the anode; current reaches I_sat
  - Negative (retarding): electrons must have enough kinetic energy to reach the anode; at −V_s no current flows

---

## Display Modes

### Energy Level Diagram
Drawn to the right of the tube for every frame:
- A filled block represents the bound-electron level inside the metal
- A dashed horizontal line marks the vacuum level
- **Orange arrow** (φ) — work function, the minimum energy needed to escape the metal
- **Coloured arrow** (hf) — photon energy, height proportional to photon energy relative to φ
- **Green arrow** (KE_max) — appears only when hf > φ; represents the surplus kinetic energy of emitted electrons

### I–V Characteristic Curve
A live-updating graph in the panel showing:
- Flat zero for V < −V_s (electrons stopped by retarding field)
- Linear ramp from −V_s to 0 V (partial collection)
- Saturation plateau for V ≥ 0 (all emitted electrons collected)
- **Dashed orange line** at −V_s labelled "-Vs"
- **Yellow dot** at the current operating point (V_collector, I)
- "No emission" state shown as a flat dashed line when hf < φ

### Particle Animation
- **Photons** spawn at the lamp at a rate proportional to intensity and travel toward the cathode
- **Electrons** spawn on photon impact only when emitting; they travel toward the anode with slight vertical scatter
- When the retarding voltage exceeds the stopping voltage, electrons slow and fade before reaching the anode
- Animated dashed green circuit lines appear whenever current is flowing

---

## Metals Reference

| Metal | Symbol | Work Function φ (eV) |
|---|---|---|
| Cesium | Cs | 2.10 |
| Potassium | K | 2.30 |
| Sodium | Na | 2.36 |
| Lithium | Li | 2.90 |
| Aluminum | Al | 4.08 |
| Zinc | Zn | 4.31 |
| Copper | Cu | 4.65 |
| Silver | Ag | 4.74 |
| Gold | Au | 5.10 |
| Platinum | Pt | 5.65 |

---

## Key Observations

### Threshold Effect
- Emission occurs only when the photon energy exceeds the work function (hf > φ), regardless of intensity
- A warning message appears on the canvas when the selected wavelength is above the threshold wavelength λ₀
- Increasing intensity with light below threshold produces no electrons; decreasing wavelength (increasing frequency) until hf > φ instantly triggers emission

### Intensity vs. Frequency
- **Intensity** controls the number of electrons emitted per second (the photocurrent I) — it does not change KE_max or V_s
- **Frequency** (wavelength) controls the kinetic energy of emitted electrons — KE_max = hf − φ — and hence V_s
- This was the key experimental result that contradicted classical wave theory: the wave model predicted intensity should drive emission, but it does not

### Stopping Voltage
- Increase the retarding voltage until current drops to zero — that voltage equals V_s = KE_max / e
- V_s depends only on frequency (wavelength), not on intensity
- Observe that changing metal shifts V_s (because φ changes) while keeping the same wavelength

---

## Physics Notes

### Quantum Explanation
In classical wave theory, the energy delivered to the metal surface depends on wave amplitude (intensity). Sufficient intensity at any frequency should eventually eject electrons. Experimentally, this is wrong: no emission occurs below a threshold frequency no matter how intense the light, and emission is instantaneous even at very low intensities. Einstein (1905) explained this by proposing that light consists of discrete packets — photons — each carrying energy E = hf. A single photon either has enough energy to eject an electron (hf > φ) or it does not. Intensity counts the number of photons, not the energy per photon.

### Historical Context
- **1887** — Heinrich Hertz discovers the photoelectric effect while studying electromagnetic waves
- **1902** — Philipp Lenard measures the stopping voltage and shows it is independent of intensity
- **1905** — Albert Einstein publishes his quantum explanation (E = hf), for which he received the Nobel Prize in Physics in 1921
- **1916** — Robert Millikan performs precision measurements confirming Einstein's equation and providing an accurate value of Planck's constant h, despite initially expecting to disprove the quantum hypothesis

### Planck's Constant from the Experiment
By measuring V_s at two or more frequencies, h can be extracted directly:
> h = e · ΔV_s / Δf

This is how Millikan determined h to high accuracy using a photoelectric apparatus very similar to the one simulated here.

---

## Keyboard Shortcuts

| Key | Action |
|---|---|
| `Space` | Toggle intensity between 20% and 80% |
| `R` | Reset — clear all particles and set voltage to 0 V |
| `ArrowLeft` | Decrease wavelength by 10 nm |
| `ArrowRight` | Increase wavelength by 10 nm |
| `1` – `9` | Select metal by index (1 = Cesium … 9 = Gold) |

---

## File Structure

```
photoelectric/
├── index.html    ← complete self-contained simulation
└── README.md
```
