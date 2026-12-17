# ECE-102 — Interactive PCB Signal Transmission Laboratory

An interactive, browser-based educational simulator comparing **single-ended** and **differential** signaling on printed circuit boards (PCBs). Explore how trace geometry, dielectric materials, propagation delay, noise, and differential-pair length mismatch affect high-speed digital signals.

<img width="890" alt="image" src="https://github.com/user-attachments/assets/590ac747-f45e-4edd-9f8a-fc38769b1ceb" />


## Features

- Compact, oscilloscope-first dashboard designed to fit typical desktop and laptop screens.
- Three synchronized, continuously scrolling oscilloscope displays.
- Individual pop-up input generators for CH 1, V+, and V−: sine, triangle, square, or random digital; configurable frequency, amplitude, phase, and polarity.
- Live frequency/bit-rate, amplitude and phase sliders with synchronized numeric inputs in a non-modal generator panel.
- Linked differential input mode (default) or independent V+ and V− generators.
- Animated PCB top view showing analog and digital signals propagating from transmitter (TX) to receiver (RX).
- Interactive single-ended and differential microstrip cross-sections showing trace width, spacing, reference-plane distance, and conceptual electric fields.
- Live characteristic impedance, differential impedance, propagation velocity, delay, noise, and timing measurements.
- Fixed or automatic matched source and receiver terminations; signed reflection coefficients and even/odd mode delay difference.
- Lossless repeated voltage-wave reflections, animated backward waves and scope mismatch distortion.
- Approximate geometry-dependent coupled-line behavior, including crosstalk between independently driven traces.
- Six live noise types, repeatable seed, adjustable frequency and bandwidth, noise correlation, imbalance and optional geometry-dependent pickup.
- Live RMS noise, peak-to-peak noise, SNR, pair noise rejection and measured correlation.
- Single-ended and differential digital eye diagrams, selectable in place of the PCB animation.
- Differential-pair skew and adjustable edge rise time.
- Pause/resume, reset, quick noise toggle, and animation-speed controls.
- High-contrast dark interface with saturated blue and yellow traces for improved color accessibility.
- Responsive layout and collapsible **Equations, model & experiments** reference, including the supplied outer-layer and inner-layer impedance diagram. The image is embedded in the HTML so the application remains self-contained.
- Self-contained HTML, CSS, and JavaScript; no dependencies, server, installation, or internet connection required for simulation.
- **Version 7 · December 16, 2026**
- Link to conversation: https://chatgpt.com/s/t_6b2431d6a0108191897ae84ae17a588a

## Getting started

1. Download or clone this repository.
2. Open `index_v7.html` (or `index.html` if renamed for deployment) in a modern web browser.
3. Adjust the sliders and observe the cross-sections, measurements, and oscilloscope waveforms in real time.

```bash
git clone https://github.com/realityexpander/ECE-102-Interactive-PCB-Signal-Transmission-Laboratory.git
cd ECE-102-Interactive-PCB-Signal-Transmission-Laboratory
```

### GitHub Pages deployment

Rename or copy `index_v7.html` to `index.html` in the repository root. In GitHub, open **Settings → Pages**, select **Deploy from a branch**, and choose `main` and `/ (root)`.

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
| CH 1 — Single-ended | Received signal | — | Actual transmitter-end voltage |
| CH 2 + 3 — Differential pair | V+ | V− | — |
| MATH — Recovered signals | Single-ended signal − 0.5 V | V+ − V− | Ideal differential signal without mismatch, noise or skew |

All three scopes share the same timebase. New samples appear on the right and move left. The default input amplitudes give the same nominal 1 Vpp recovered swing with matched terminations; fixed mismatched terminations can change the actual swing. Generator amplitudes are nominal matched-load voltages; the equivalent open-circuit source swing is twice the setting. when you change generator amplitudes, the MATH display shows their actual values. The timebase adapts to the slowest generator and voltage axes expand when necessary.

## Input generators

Click **CH 1**, **V+**, or **V−** above the scopes to open its generator settings. Changes are applied live, even when paused. Drag a slider to adjust frequency/bit rate, amplitude or phase continuously; the adjacent numeric field stays synchronized and can also be used for precise entry. Frequency and phase use steps of 1 MHz (or Mb/s) and 1°, respectively; amplitude uses 0.05 Vpp steps. The non-modal panel opens over the left sidebar on desktop, leaving all three scopes visible and the animation running if not paused. On narrow screens it opens inline above the scopes. Use Done, the close button, or Escape while focused inside the panel to close it. V− controls (including sliders) are disabled in linked mode; unlink to edit independently.

| Setting | Range / choices | Default |
| --- | --- | --- |
| Waveform | Sine, Triangle, Square, Random Digital | Random Digital |
| Frequency | 50–2,000 MHz for periodic waves | 500 MHz when periodic |
| Bit rate | 50–2,000 Mb/s for Random Digital | 500 Mb/s |
| Amplitude | 0–5 Vpp | CH 1: 1 Vpp; V+ and V−: 0.5 Vpp each |
| Phase | −360° to +360° | 0° |
| Invert polarity | On / off | V− only in default linked mode |

All inputs are centered at 0.5 V. Source and load resistances are referenced to this DC bias in the AC model. Phase advances the waveform in time; for Random Digital, 360° is one bit interval. Random Digital uses a deterministic pseudorandom bit sequence shared by the inputs; it is not an independently randomized noise source. Inversion is a separate control, particularly useful for random bits.

**Pair linked** makes V− follow an exact inverted copy of V+. Click it to switch to independent mode; V− starts from the current linked settings and then can be edited independently. The MATH display always computes V+ − V−. Reset restores the original linked random digital configuration. Digital rise time applies to square and random digital only.

## Interactive controls

| Parameter | Range | Default | Purpose |
| --- | --- | --- | --- |
| Trace width W | 0.10–0.80 mm | 0.32 mm | Wider traces generally reduce characteristic impedance. |
| Plane distance H | 0.08–0.50 mm | 0.16 mm | Greater distance from the reference plane generally increases impedance. |
| Pair gap S | 0.08–1.20 mm | 0.35 mm | Edge-to-edge spacing controls differential coupling. |
| Dielectric constant εr | 2.0–8.0 | 4.2 | Affects impedance and propagation velocity. |
| Trace length | 10–500 mm | 150 mm | Determines one-way propagation delay. |
| Rise time | 50–1,500 ps | 200 ps | Controls transition duration, subject to model limits. |
| Noise scale | 0–500 mV | 0 mV | Sets nominal receiver noise amplitude (not a guaranteed peak or RMS). |
| Noise imbalance | 0–100% | 0% | Reduces noise pickup on V− relative to V+. |
| Extra V− length | 0–100 mm | 0 mm | Introduces differential-pair timing skew. |
| Animation speed | 0.2–4.0× | 1.0× | Changes visual playback speed, not physical signal velocity. |

## Source and receiver terminations (v6)

Click **Terminations** above the scopes to adjust the live sliders in a non-modal panel. **Fixed Ω** is the default. Click it to switch to **Auto matched**, which matches the source and receiver to each mode and disables the four fixed-resistance sliders. Switching back restores the fixed settings. Reset restores fixed mode.

| Setting | Range | Default |
| --- | --- | --- |
| Single-ended source | 10–200 Ω | 50 Ω |
| Single-ended receiver | 10–300 Ω | 50 Ω |
| Differential source (total) | 20–400 Ω | 100 Ω |
| Differential receiver (total) | 20–600 Ω | 100 Ω |

The fixed differential network is a **split termination**: two equal resistors to the 0.5 V bias reference, with the displayed total being their sum. For the even/common mode each leg sees half that total. Auto matched uses separate ideal even- and odd-mode matching networks, not a single physical resistor. The termination panel displays source and load reflection coefficients for all three modes, and the compact strip shows signed SE/differential load coefficients and even-minus-odd delay. White marks in the PCB animation travel backward and represent the magnitude and sign (above/below the trace) of the reflected voltage; colored sections represent forward voltage.

## Noise generator (v7)

Click **Noise generator** above the oscilloscopes. The non-modal settings panel leaves the desktop scopes visible and updates them while sliders are dragged. The existing **Add noise / Remove noise** button toggles noise without forgetting its settings; the first activation uses 250 mV if the scale is zero. The main-panel noise and imbalance sliders are synchronized with the generator.

| Setting | Range / options | Default |
| --- | --- | --- |
| Noise enabled | On / Off | Off |
| Noise type | Sine, White, Pink, Impulse, Switching, Mixed | Sine |
| Noise amplitude (nominal scale) | 0–500 mV | 0 mV; first enable 250 mV |
| Noise frequency | 10–2,000 MHz | 300 MHz |
| Noise bandwidth (approximate shaping) | 50–4,000 MHz | 1,000 MHz |
| Correlation setting | 0–100% | 100% |
| V− pickup imbalance | 0–100% | 0% |
| Geometry-dependent pickup | On / Off | Off |
| Source distance | 0.1–10 mm | 1 mm |
| Source lateral position | −5 to +5 mm | 0 mm |
| Seed | Integer 0–4,294,967,295; Randomize button | 12345 |

### Waveforms and bandwidth

| Type | Model |
| --- | --- |
| Sine | Periodic interference; frequency slider sets its frequency. |
| White | Seeded, uniformly distributed random lattice samples with smooth interpolation. Bandwidth sets the lattice rate; it is approximately low-pass shaped, not mathematically ideal white noise. |
| Pink | Seven equal-weight octaves of smoothed random noise, approximating a 1/f power spectrum over a limited range. |
| Impulse | Seeded intermittent pulses with decaying ringing. Frequency controls candidate-event rate; bandwidth controls rise, decay and ringing rates. |
| Switching | Alternating periodic pulse transients. Frequency sets repetition and bandwidth shapes pulse widths. |
| Mixed | Weighted combination of sine, white, impulse and switching components. |

Amplitude is a nominal voltage scale, not a calibrated equal-RMS setting across waveforms. Noise is generated from simulation time (ns), stream and seed; holding time and settings fixed reproduces the samples regardless of redraws. The seed primarily changes random components (a common sine does not need a seed). Noise frequency is independent of signal frequency. Bandwidth is a shaping parameter, not a receiver filter or exact cutoff.

### Spatial pickup and correlation

With geometry disabled, the single-ended and positive-leg noise use the same underlying disturbance. The negative leg mixes this disturbance with a second stream:

$$N_+=A g_+ n_0(t),\qquad N_-=A g_-\left[\rho n_0(t)+\sqrt{1-\rho^2}n_1(t)\right]$$

Here $A$ is the nominal noise scale, $g_+$ and $g_-$ are pickup gains, and $\rho$ is the mixing coefficient. For geometry off, $g_+=1$ and $g_-=1-k$ where $k$ is the V− imbalance fraction. Identical pickup ($\rho=1$, equal gains) cancels exactly in differential subtraction, including random noise. A correlation setting of zero means separate streams (quadrature tones in sine mode). Periodic or sparse waveforms and finite measurement windows can produce measured correlation different from the mixing setting.

With geometry enabled, the center-to-center spacing is $s_c=W+S$. The two trace centers have lateral positions $x_+=-s_c/2$ and $x_-=s_c/2$; the single-ended trace is at zero. For source lateral position $x_s$ and distance $d$:

$$g(x)=\frac{d}{\sqrt{d^2+(x-x_s)^2}},\qquad \rho=\rho_{setting}\exp\left[-\frac12(s_c/d)^2\right]$$

The negative leg gain also includes the imbalance factor. This is an illustrative normalized gain and spatial-correlation model, **not** a physical antenna or near-field calculation. Wider gaps usually lower modeled correlation, but can also lower absolute pickup; residual RMS need not increase monotonically with spacing. The source-distance slider changes the spatial similarity and relative pickup, not absolute radiated field strength.

### Live measurements

Measurements use 768–4,096 samples across the current oscilloscope time window. They are recomputed live, including while paused and changing parameters.

| Readout | Definition |
| --- | --- |
| RMS noise: SE / diff | Standard deviation of injected SE noise and of $N_+-N_-$. |
| Noise p-p | Maximum minus minimum observed noise over the sampled window. |
| SNR: SE / diff | $20\log_{10}(\sigma_{clean\ RX}/\sigma_{noise})$, using received AC signal without noise but with the same terminations, coupling and skew. |
| Pair noise rejection | $20\log_{10}(\sqrt{(\sigma_+^2+\sigma_-^2)/2}/\sigma_{diff})$. Positive means reduction; negative means subtraction increased noise. This is not receiver amplifier CMRR. |
| Pickup correlation | Sampled Pearson correlation between positive and negative leg noise. |

`∞` indicates nonzero reference with effectively zero measured noise; `—` indicates undefined/no reference. These metrics isolate injected noise rather than counting deterministic reflections or skew as noise. A finite sample window and capped sampling resolution affect the readings, especially for low-frequency or high-bandwidth signals.

### Digital eye diagrams

Click **Eye diagrams** in the bottom panel to replace the PCB animation with side-by-side SE and differential eyes. The three main scopes remain visible. **PCB view** switches back to the traveling waves. Each eye overlays 64 historical two-unit-interval segments at nominal receiver timing. Random Digital uses one bit per UI; Square uses half a cycle per UI. Choose either digital waveform; the differential eye additionally requires a linked pair. Sine and triangle inputs do not produce digital eyes. Each eye uses its own automatic voltage scale; the SE eye displays voltage relative to the 0.5 V bias.

A clean, open eye indicates greater timing and amplitude margin in this model. Noise thickens the traces; reflections and skew can reduce eye opening. This display has no clock recovery, mask test, BER estimate, threshold analysis, or channel compliance certification. Square wave eyes show only alternating transitions, whereas Random Digital gives more representative data patterns.

## Suggested experiments

### 1. Reference-plane distance and impedance

Increase **Plane distance H**, then decrease **Trace width W**. Observe the rise in single-ended characteristic impedance. The reference plane is part of the transmission-line structure.

### 2. Differential trace spacing

Decrease **Pair gap S** to strengthen coupling and lower differential impedance. Increase the gap to observe differential impedance approach twice the isolated trace impedance.

### 3. Common-mode noise cancellation

Reset and click **Add noise** to apply 250 mV nominal sine interference. Keep noise imbalance at 0%, correlation at 100%, geometry off and extra V− length at 0 mm. Both differential conductors contain noise, but subtracting the two signals cancels identical interference. Compare the blue and yellow MATH traces.

### 4. Imperfect noise rejection

With default sine noise at 250 mV, geometry off and correlation 100%, increase **Noise imbalance** to 20%. The model predicts 50 mV peak residual differential noise (about 35.4 mV RMS over full cycles). Increase the imbalance further and observe the loss of cancellation.

### 5. Propagation velocity vs. data rate

Increase the trace length to 500 mm. Change the dielectric constant and observe propagation velocity and delay. Then change CH 1 frequency or bit rate in its generator: the signal period or bit duration changes, but the physical propagation velocity does not.

### 6. Differential-pair length matching

Remove noise, increase V+ frequency or bit rate with the pair linked, and increase **Extra V− length**. Watch the differential transitions distort as the two signal components arrive at different times. This illustrates why electrical length matching matters in high-speed PCB routing.

### 7. Pair spacing and reflections

Keep the default 100 Ω pair source and receiver. Reduce the gap from 0.35 mm to 0.08 mm at the default geometry: differential impedance falls from about 94.0 Ω to 70.2 Ω, and the signed receiver reflection coefficient rises from about +3.1% to +17.5%. Compare the MATH waveform with its gray ideal reference. Toggle Auto matched to eliminate the mismatch.

### 8. Overshoot, undershoot and repeated echoes

Use V+ Square, 500 MHz, linked pair, rise time 50 ps, and trace length 300 mm. In Fixed Ω mode, vary pair receiver resistance and observe positive or negative reflections; vary source resistance to observe successive echoes. Choose a longer bit interval or square-wave period if transitions overlap. The precise waveform depends on both reflection coefficients and the round-trip delay.

### 9. Crosstalk on a quiet trace

Unlink the pair, set V− amplitude to 0 Vpp, set V+ to Square, and use a small gap. Observe the yellow V− receiver waveform even though its generator is quiet. Increase spacing to weaken coupling. Auto matching removes reflection-related contributions, but unequal modal velocities can still create crosstalk. This is an illustrative coupled-line demonstration, not a quantitative field-solver prediction.

## Mathematical model

The simulator uses approximate, quasi-static microstrip equations and ideal waveform generators and a deterministic pseudorandom digital sequence.

### Characteristic impedance

For an ideal lossless line, with distributed inductance L′ and capacitance C′ per unit length:

$$Z_0=\sqrt{\frac{L'}{C'}}$$

The application estimates the isolated microstrip impedance using trace width, plane distance, and effective dielectric constant.

### Outer-layer and inner-layer impedance reference (v4)

Open **Equations, model & experiments** at the bottom of the application to see the supplied course diagram, including the copper cross-section, upper and lower trace widths, copper thickness, dielectric, and reference plane. The original image is embedded directly in the HTML and works offline.

The diagram gives these approximate formulas:

**Outer layer (microstrip):**

$$Z\approx\frac{87}{\sqrt{\varepsilon_r+1.41}}\ln\left(\frac{5.98H}{0.8W+T}\right)$$

**Inner layer (symmetric stripline):**

$$Z\approx\frac{60}{\sqrt{\varepsilon_r}}\ln\left(\frac{1.9B}{0.8W+T}\right)$$

| Symbol | Meaning |
| --- | --- |
| εr | Relative dielectric permittivity (material constant) |
| W | Trace width |
| T (t in the cross-section) | Copper trace thickness |
| H (h in the cross-section) | Dielectric height between the surface trace and reference plane |
| B | Plane-to-plane spacing for the symmetric stripline expression |
| w1, w2 | Bottom and top widths of the trapezoidal copper cross-section |

Use consistent length units for all dimensions. The natural logarithm is denoted by ln.

**Reference only:** These formulas are included for comparison with the course material. The current simulator retains the original zero-thickness surface microstrip calculation; it does not implement a copper-thickness slider, trapezoidal trace model, or inner-layer impedance calculation. The equations above are approximations, not fabrication-ready field-solver results.

### Differential impedance

$$Z_{\mathrm{diff}}\approx 2Z_0\left(1-0.48e^{-0.96S/H}\right)$$

Here, S is the edge-to-edge gap between the differential traces and H is the distance to the reference plane.

### Coupled-line approximation and reflections (v6)

For k = 0.48 exp(−0.96 S/H), the modal impedances are approximated by Zodd = Zdiff/2 = Z₀(1−k) and Zeven = Z₀(1+k). The odd-mode value follows the differential impedance formula; the even-mode expression is an illustrative symmetric approximation.

For an illustrative modal speed difference, δ = 0.35k min(εeff−1, εr−εeff), εeven = εeff+δ and εodd = εeff−δ. Modal velocity is c/√εmode. This heuristic is not an independently validated material or geometry fit.

The AC input deviations around 0.5 V are decomposed as:

$$u_e=(u_++u_-)/2,\qquad u_o=(u_+-u_-)/2$$

Each mode propagates separately; received leg deviations are reconstructed by summing or subtracting the modal voltages. This produces crosstalk when their propagation or reflection responses differ. Extra V− length is approximated as an additional leg delay, rather than a separate asymmetric coupled-line solution.

For line impedance Z, source resistance Rs and receiver resistance RL:

$$\Gamma_S=\frac{R_S-Z}{R_S+Z},\qquad\Gamma_L=\frac{R_L-Z}{R_L+Z}$$

For nominal matched generator voltage u(t) and one-way delay d, the receiver AC voltage is:

$$v_{RX}(t)=(1+\Gamma_L)\frac{2Z}{R_S+Z}\sum_{n=0}^{\infty}(\Gamma_S\Gamma_L)^n u(t-(2n+1)d)$$

The implementation evaluates a bounded series (up to 64 terms, or until the next launch-weight magnitude is below 10⁻⁵), with forward and backward waves computed at positions along the line. Positive Γ reflects voltage with unchanged polarity; negative Γ inverts it. The source-end scope shows the incident plus returning voltage. These are lossless steady-history waveforms, not a startup transient simulation.

### Propagation velocity and delay

$$v_p\approx\frac{c}{\sqrt{\varepsilon_{\mathrm{eff}}}}$$

$$t_d=\frac{\ell}{v_p},\qquad \Delta t=\frac{\Delta\ell}{v_p}$$

- c: speed of light in vacuum
- εeff: estimated effective relative permittivity
- ℓ: trace length
- Δℓ: extra length of V−
- Δt: pair timing skew

The unit interval (UI) is one bit period. The delay readout expresses the one-way propagation delay in CH 1 bit intervals for Random Digital or cycles for periodic waveforms.

### Differential noise cancellation

With equal noise N on both conductors:

$$V_{\mathrm{diff}}=(V_++N)-(V_-+N)=V_+-V_-$$

With geometry off, identical noise streams and fractional noise imbalance k, the peak residual noise is:

$$N_{\mathrm{residual}}=kN_{\mathrm{peak}}$$

### Additional v7 experiments

1. Reset; open Noise generator; choose White and enable noise. At 100% correlation, 0% imbalance and geometry off, residual differential RMS should be zero even with substantial SE noise.
2. Lower correlation toward 0%. Watch residual differential noise, SNR and pair rejection. Randomize the seed while paused, then restore the original seed to reproduce its pattern.
3. Enable geometry pickup and compare narrow/wide spacing with a nearby centered source (for example, distance 0.5 mm). Observe both measured correlation and gains. Move the source toward one leg to create asymmetric pickup. Note that reduced correlation does not guarantee greater absolute noise if gains decrease too.
4. Select Random Digital and keep the pair linked; open Eye diagrams. Compare low-noise auto-matched operation with fixed mismatched terminations, reduced correlation, higher amplitude noise and added V− length. Compare each eye against its own voltage scale.

## Model limitations

This is an educational visualization, not a field solver, SPICE model, or production PCB impedance calculator.

- Assumes lossless, zero-thickness surface microstrip traces with uniform geometry. End reflections are modeled; internal impedance discontinuities, vias, copper/dielectric losses and frequency-dependent dispersion are not.
- Uses an approximate even/odd-mode coupled-line model, not extracted RLGC matrices. Modal speed and even impedance are illustrative; crosstalk magnitudes should not be used for design sign-off.
- Fixed differential source/load are split networks; auto matching is an ideal modal network. No driver saturation, receiver threshold/decision logic or nonlinear effects are modeled.
- Extra V− length is a post-propagation delay approximation. Receiver-injected noise is not propagated or reflected along the line.
- Electric field lines are illustrative, not numerically solved.
- Optional geometry-dependent noise pickup uses an illustrative gain/correlation model, not electromagnetic field extraction. Noise bandwidth is approximate; random processes are not calibrated spectral-density sources. Noise is added at RX. Extreme bandwidth settings can exceed display sampling or vertical range; high settings may reduce animation smoothness. Eye diagrams are illustrative, with no recovered clock or BER.
- Rise time represents the full transition duration and is capped at 95% of the digital transition interval (half a square-wave period or one bit period). The ideal voltage generators do not clip to supply rails. The model shares a single bit sequence among the digital generators.
- The animation is slowed down for visibility; displayed physical delays remain in nanoseconds or picoseconds.
- Adjusting controls recomputes the displayed waveform history rather than retaining earlier settings.
- Residual differential noise excludes additional distortion caused by timing skew.

Use a PCB manufacturer's stackup data and an appropriate electromagnetic field solver for fabrication-ready controlled-impedance designs.

## Project structure

```text
ECE-102-Interactive-PCB-Signal-Transmission-Laboratory/
├── index_v7.html   # Versioned, self-contained application
├── index.html      # Optional GitHub Pages entry point
└── README.md       # Project documentation (copy from README_v7.md)
```

## Version history

### v7 — December 16, 2026

- Added six selectable noise processes and live controls for amplitude, frequency, bandwidth, correlation, imbalance, source distance/position, optional geometry-based pickup and repeatable/randomizable seed.
- Added finite-window RMS, peak-to-peak, SNR, pair noise rejection and measured pickup correlation.
- Added switchable two-channel digital eye diagrams while preserving all three scrolling oscilloscopes and the PCB propagation view.
- Preserved v6 reflection/coupling model, waveform generators, live sliders, original embedded impedance reference diagram, copyright and source link.

### v6 — December 16, 2026

- Added fixed and automatic matching, live source/load resistance controls, signed reflection readouts and modal delay difference.
- Added repeated source/load reflections, forward/backward PCB animation, mismatch-dependent TX/RX and MATH waveforms.
- Added approximate even/odd-mode coupling, modal velocities and crosstalk; enhanced cross-section coupling visualization.
- Preserved all four waveforms, live generator sliders, original embedded reference image, copyright and compact dashboard.

### v5 — December 16, 2026

- Added live sliders for frequency/bit rate, amplitude and phase to all three input generators, with synchronized numeric entry.
- Changed generator settings from a blocking modal to a non-modal panel, keeping oscilloscope displays active and unobstructed on desktop.
- Preserved linked-pair behavior, original model, and the embedded v4 reference diagram.

### v4 — December 16, 2026

- Embedded the supplied outer-layer and inner-layer impedance reference diagram in the collapsible equations/model panel.
- Expanded the reference panel when open for easier reading, without changing the closed dashboard.
- Documented the reference equations and clarified that the live microstrip calculations and all v3 controls remain unchanged.

### v3 — December 16, 2026

- Added individual input generator pop-ups for all three channels.
- Added sine, triangle, square, and random digital waveforms with adjustable frequency / bit rate, Vpp, phase and inversion.
- Added linked or independent differential pair modes, automatic timebase and expanding voltage scales.
- Retained compact above-the-fold layout and all PCB geometry and noise controls.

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
