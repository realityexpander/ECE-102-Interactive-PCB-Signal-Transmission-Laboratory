# ECE-102 — Interactive PCB Signal Transmission Laboratory

An interactive, browser-based educational simulator comparing **single-ended** and **differential** signaling on printed circuit boards (PCBs). Explore how trace geometry, dielectric materials, propagation delay, noise, and differential-pair length mismatch affect high-speed digital signals.

<img width="1495" height="1242" alt="image" src="https://github.com/user-attachments/assets/cd2d8118-ce49-4615-9d9b-7c9a56bcf6ec" />

Link to live app: https://realityexpander.github.io/ECE-102-Interactive-PCB-Signal-Transmission-Laboratory/

## Features

- Compact, oscilloscope-first dashboard designed to fit typical desktop and laptop screens.
- Three synchronized, continuously scrolling oscilloscope displays.
- Animated PCB top view showing digital signals propagating from transmitter (TX) to receiver (RX).
- Interactive single-ended and differential microstrip cross-sections showing trace width, spacing, reference-plane distance, and conceptual electric fields.
- Live characteristic impedance, differential impedance, propagation velocity, delay, noise, and timing measurements.
- Adjustable common-mode noise, unequal noise pickup, differential-pair skew, and edge rise time.
- Pause/resume, reset, quick noise toggle, and animation-speed controls.
- High-contrast dark interface with saturated blue and yellow traces for improved color accessibility.
- Responsive layout and collapsible model explanation and experiments.
- Self-contained HTML, CSS, and JavaScript; no dependencies, server, installation, or internet connection required for simulation.
- **Version 2 · December 16, 2026**
- Link to chat: https://chatgpt.com/share/6b23286e-da50-83e9-8723-4cc37b7f2dbf


## Getting started

1. Download or clone this repository.
2. Open `index_v2.html` (or `index.html` if renamed for deployment) in a modern web browser.
3. Adjust the sliders and observe the cross-sections, measurements, and oscilloscope waveforms in real time.

```bash
git clone https://github.com/realityexpander/ECE-102-Interactive-PCB-Signal-Transmission-Laboratory.git
cd ECE-102-Interactive-PCB-Signal-Transmission-Laboratory
```

### GitHub Pages deployment

Rename or copy `index_v2.html` to `index.html` in the repository root. In GitHub, open **Settings → Pages**, select **Deploy from a branch**, and choose `main` and `/ (root)`.

The expected project URL after GitHub Pages is enabled is:

https://realityexpander.github.io/ECE-102-Interactive-PCB-Signal-Transmission-Laboratory/

## Single-ended vs. differential signaling

| Property | Single-ended | Differential |
| --- | --- | --- |
| Active signal traces | One | Two (V+ and V−) |
| Receiver measurement | Signal relative to reference | V+ minus V− |
| Typical impedance target | 50 Ω | 90–120 Ω, depending on interface |
| Common-mode noise rejection | Limited | High when pickup is balanced |
| Routing considerations | Trace geometry and return path | Trace geometry, return path, coupling, and length matching |
| Examples | SPI, conventional UART, RF | USB, LVDS, Ethernet, CAN |

Characteristic impedance describes the voltage-to-current ratio of a traveling wave. It is not the DC resistance of the copper trace.

## Oscilloscope displays

| Display | Blue trace | Yellow trace | Gray reference |
| --- | --- | --- | --- |
| CH 1 — Single-ended | Received signal | — | Transmitted signal |
| CH 2 + 3 — Differential pair | V+ | V− | — |
| MATH — Recovered signals | Single-ended signal − 0.5 V | V+ − V− | Ideal delayed signal |

All three scopes share the same timebase. New samples appear on the right and move left. The MATH display normalizes both recovered signals to the same nominal amplitude to make noise and timing effects easier to compare.

## Interactive controls

| Parameter | Range | Default | Purpose |
| --- | --- | --- | --- |
| Trace width W | 0.10–0.80 mm | 0.32 mm | Wider traces generally reduce characteristic impedance. |
| Plane distance H | 0.08–0.50 mm | 0.16 mm | Greater distance from the reference plane generally increases impedance. |
| Pair gap S | 0.08–1.20 mm | 0.35 mm | Edge-to-edge spacing controls differential coupling. |
| Dielectric constant εr | 2.0–8.0 | 4.2 | Affects impedance and propagation velocity. |
| Trace length | 10–500 mm | 150 mm | Determines one-way propagation delay. |
| Data rate | 50–2,000 Mb/s | 500 Mb/s | Determines bit duration, not propagation velocity. |
| Rise time | 50–1,500 ps | 200 ps | Controls transition duration, subject to model limits. |
| Common noise | 0–500 mV | 0 mV | Adds sinusoidal noise to the received signals. |
| Noise imbalance | 0–100% | 0% | Reduces noise pickup on V− relative to V+. |
| Extra V− length | 0–100 mm | 0 mm | Introduces differential-pair timing skew. |
| Animation speed | 0.2–4.0× | 1.0× | Changes visual playback speed, not physical signal velocity. |

## Suggested experiments

### 1. Reference-plane distance and impedance

Increase **Plane distance H**, then decrease **Trace width W**. Observe the rise in single-ended characteristic impedance. The reference plane is part of the transmission-line structure.

### 2. Differential trace spacing

Decrease **Pair gap S** to strengthen coupling and lower differential impedance. Increase the gap to observe differential impedance approach twice the isolated trace impedance.

### 3. Common-mode noise cancellation

Click **Add noise** to apply 250 mV of interference. Keep noise imbalance at 0% and extra V− length at 0 mm. Both differential conductors contain noise, but subtracting the two signals cancels identical interference. Compare the blue and yellow MATH traces.

### 4. Imperfect noise rejection

With 250 mV of noise applied, increase **Noise imbalance** to 20%. The model predicts 50 mV peak residual differential noise. Increase the imbalance further and observe the loss of cancellation.

### 5. Propagation velocity vs. data rate

Increase the trace length to 500 mm. Change the dielectric constant and observe propagation velocity and delay. Then change the data rate: the bit duration changes, but the physical propagation velocity does not.

### 6. Differential-pair length matching

Remove noise, increase the data rate, and increase **Extra V− length**. Watch the differential transitions distort as the two signal components arrive at different times. This illustrates why electrical length matching matters in high-speed PCB routing.

## Mathematical model

The simulator uses approximate, quasi-static microstrip equations and a repeating digital bit sequence.

### Characteristic impedance

For an ideal lossless line, with distributed inductance L′ and capacitance C′ per unit length:

$$Z_0=\sqrt{\frac{L'}{C'}}$$

The application estimates the isolated microstrip impedance using trace width, plane distance, and effective dielectric constant.

### Differential impedance

$$Z_{\mathrm{diff}}\approx 2Z_0\left(1-0.48e^{-0.96S/H}\right)$$

Here, S is the edge-to-edge gap between the differential traces and H is the distance to the reference plane.

### Propagation velocity and delay

$$v_p\approx\frac{c}{\sqrt{\varepsilon_{\mathrm{eff}}}}$$

$$t_d=\frac{\ell}{v_p},\qquad \Delta t=\frac{\Delta\ell}{v_p}$$

- c: speed of light in vacuum
- εeff: estimated effective relative permittivity
- ℓ: trace length
- Δℓ: extra length of V−
- Δt: pair timing skew

The unit interval (UI) is one bit period. The delay/UI readout expresses how many bit periods fit into the one-way propagation delay.

### Differential noise cancellation

With equal noise N on both conductors:

$$V_{\mathrm{diff}}=(V_++N)-(V_-+N)=V_+-V_-$$

With fractional noise imbalance k, the peak residual noise in this model is:

$$N_{\mathrm{residual}}=kN_{\mathrm{peak}}$$

## Model limitations

This is an educational visualization, not a field solver, SPICE model, or production PCB impedance calculator.

- Assumes lossless, zero-thickness surface microstrip traces and ideal matched terminations.
- Does not simulate reflections, copper or dielectric losses, dispersion, vias, or impedance discontinuities.
- Uses the same approximate propagation velocity for single-ended and differential signals.
- Electric field lines are illustrative, not numerically solved.
- Noise is injected at the receiver; geometry does not automatically determine noise pickup. Noise imbalance is controlled independently.
- Rise time represents the full transition duration and is capped at 95% of one bit period.
- The animation is slowed down for visibility; displayed physical delays remain in nanoseconds or picoseconds.
- Adjusting controls recomputes the displayed waveform history rather than retaining earlier settings.
- Residual differential noise excludes additional distortion caused by timing skew.

Use a PCB manufacturer's stackup data and an appropriate electromagnetic field solver for fabrication-ready controlled-impedance designs.

## Project structure

```text
ECE-102-Interactive-PCB-Signal-Transmission-Laboratory/
├── index_v2.html   # Versioned, self-contained application
├── index.html      # Optional GitHub Pages entry point
└── README.md       # Project documentation
```

## Version history

### v2 — December 16, 2026

- Redesigned the interface to maximize above-the-fold content.
- Prioritized all three oscilloscope displays in a single dashboard.
- Consolidated geometry and signal controls into a compact sidebar.
- Added a versioned standalone HTML file, copyright notice, and GitHub source link.

### v1

- Initial interactive comparison of single-ended and differential signaling, with impedance calculations, cross-sections, signal propagation, and oscilloscope visualization.

## Author

©2026 Chris Athanas

[Link to Source](https://github.com/realityexpander/ECE-102-Interactive-PCB-Signal-Transmission-Laboratory)
