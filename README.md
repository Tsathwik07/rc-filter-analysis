# RC Filter Analysis & Band-Pass Design

## Given Low-Pass RC Filter

### Circuit Values
- R = 500Ω
- C = 50μF
- Source: SINE(0 5 50), AC 5 0

### Cutoff Frequency
$$f_c = \frac{1}{2\pi RC} = \frac{1}{2\pi \times 500 \times 50\times10^{-6}} \approx 6.37 \text{ Hz}$$

### Transfer Function
$$H(s) = \frac{1}{1 + sRC} = \frac{1}{1 + 0.025s}$$

### Magnitude and Phase
$$|H(j\omega)| = \frac{1}{\sqrt{1+(\omega RC)^2}}$$

$$\angle H(j\omega) = -\arctan(\omega RC)$$

At $f = f_c$: gain drops to $\frac{1}{\sqrt{2}}$ = **−3dB**

---

## Designed Band-Pass Filter (1 kHz – 10 kHz)

### Component Values
| Component | Value | Purpose |
|-----------|-------|---------|
| R2 | 10kΩ | High-pass resistor |
| C2 | 16nF | High-pass capacitor |
| R3 | 10kΩ | Low-pass resistor |
| C3 | 1.6nF | Low-pass capacitor |

### Cutoff Frequencies
$$f_L = \frac{1}{2\pi R_2 C_2} = \frac{1}{2\pi \times 10k \times 16n} \approx 1 \text{ kHz}$$

$$f_H = \frac{1}{2\pi R_3 C_3} = \frac{1}{2\pi \times 10k \times 1.6n} \approx 10 \text{ kHz}$$

### Transfer Function
$$H(s) = \frac{sR_2C_2}{(1+sR_2C_2)(1+sR_3C_3)}$$

$$H(s) = \frac{s/\omega_1}{(1+s/\omega_1)(1+s/\omega_2)}$$

where $\omega_1 = 2\pi \times 1000$ and $\omega_2 = 2\pi \times 10000$

### Key Parameters
- **Bandwidth** = 10 kHz − 1 kHz = **9 kHz**  
- **Centre frequency** = $\sqrt{f_L \times f_H}$ = **3.162 kHz**
- **Passband gain** ≈ **0 dB** (at centre frequency)

---

## LTSpice Simulation Files
- `lowpass.asc` — Given low-pass filter (R=500Ω, C=50μF)
- `bandpass.asc` — Designed band-pass filter (1kHz–10kHz)

## How to Run
1. Open LTSpice → File → Open → select `.asc` file
2. Run → AC Analysis
3. Probe output node to view Bode plot