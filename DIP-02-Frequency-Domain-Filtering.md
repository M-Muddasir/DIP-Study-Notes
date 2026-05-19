# DIP Chapter 4: Filtering in the Frequency Domain
## Complete Study Notes — Gonzalez & Woods

---

## 1. SAMPLING, ALIASING & THE NYQUIST THEOREM

### 1.1 Continuous vs. Discrete Signals
- Real-world images are **continuous** (analog)
- Digital processing requires **discrete** (sampled) images
- **Sampling**: converting continuous signal to discrete by measuring at regular intervals

### 1.2 The Nyquist-Shannon Sampling Theorem ⭐⭐
```
f_sampling ≥ 2 × f_max
```
- Must sample at **at least twice** the highest frequency present in the signal
- f_max = maximum frequency in the signal
- f_Nyquist = f_sampling / 2 = the highest frequency that can be represented

**In terms of wavelength**: sampling interval must be ≤ half the smallest period.

### 1.3 Aliasing ⭐⭐
**Definition**: When a signal is sampled below the Nyquist rate, high-frequency components appear as lower-frequency "alias" components in the sampled signal.

**What happens physically**:
- High frequencies "fold back" or "wrap around" to become apparent low frequencies
- The pattern looks like a completely different (lower-frequency) signal

**Examples in images**:
- **Moiré patterns**: brick walls, checkerboards photographed at wrong distance appear to have large-scale wavy patterns
- **Jagged diagonals** (staircase effect) in low-resolution rendering
- **Rotating spokes** in video that appear to rotate backwards
- A zebra stripe that looks like a single hair up close becomes a broad stripe at lower resolution

**Prevention**: **Anti-aliasing** — low-pass filter BEFORE subsampling
- Remove frequencies above f_Nyquist BEFORE reducing the sampling rate
- This is exactly what Gaussian pyramid does: Gaussian blur (LPF) → then subsample

### 1.4 Why Filter Size Doubles with Each ½ Resolution Reduction
When you halve the image resolution (subsample by 2):
- The new Nyquist frequency is HALF of the previous one
- All frequencies above the new Nyquist would alias
- The filter must be TWICE as wide (in pixels) to cut at the same absolute frequency
- (Because at half resolution, 1 pixel covers twice as much image area)

---

## 2. FOURIER TRANSFORM — FOUNDATIONS

### 2.1 Why Fourier Analysis?
- Any periodic function can be decomposed into sum of sines and cosines
- **Key insight**: images can be viewed as sums of frequency components
- Low frequencies = slow gradients, smooth regions
- High frequencies = sharp edges, fine detail, noise

### 2.2 Euler's Formula (CRITICAL)
```
e^(jθ) = cos(θ) + j·sin(θ)
e^(-jθ) = cos(θ) - j·sin(θ)
```
This is how sinusoids appear in DFT formulas.

Also useful:
```
cos(θ) = (e^(jθ) + e^(-jθ)) / 2
sin(θ) = (e^(jθ) - e^(-jθ)) / 2j
```

---

## 2A. FOUNDATIONAL MATHEMATICS (Book Ch.4 pp.203–222)

### 2A.1 Complex Numbers — Full Treatment ⭐⭐

A complex number has the form:
```
C = R + jI
```
where R = real part, I = imaginary part, j = √(-1)

**Complex conjugate**:
```
C* = R - jI
```

**Magnitude (modulus)**:
```
|C| = √(R² + I²)
```

**Polar form** (Euler's formula connection):
```
C = |C| e^(jθ)    where θ = arctan(I/R)
```
This is the same as: `C = |C|(cos θ + j sin θ)`

**Why this matters for DFT**: Every DFT output F(u) is complex. Its magnitude |F(u)| is the spectrum; its angle ∠F(u) is the phase. We write `F(u) = |F(u)| e^(jφ(u))`.

**Product of complex conjugates**:
```
C · C* = (R + jI)(R - jI) = R² + I²  = |C|²
```
This is how you compute power spectrum: `|F(u)|² = F(u) · F*(u)`

---

### 2A.2 Fourier Series ⭐⭐

Any periodic function f(t) with period T can be written as an infinite sum:
```
f(t) = Σ[n=-∞ to ∞] c_n · e^(j2πnt/T)
```
where the coefficients are:
```
c_n = (1/T) ∫[0 to T] f(t) · e^(-j2πnt/T) dt
```

**Key insight**: The DFT is the discrete version of these coefficients. Replace the integral with a sum, and the continuous variable n/T with the discrete frequency u/M, and you get the DFT formula.

**Basis functions** e^(j2πnt/T) are orthogonal — each captures exactly one frequency. Multiplying f(t) by e^(-j2πnt/T) and integrating "extracts" how much of frequency n is present.

---

### 2A.3 Impulse Function (Dirac Delta) ⭐⭐⭐

**Definition**:
```
δ(t) = ∞   at t = 0
δ(t) = 0   at t ≠ 0
∫[-∞ to ∞] δ(t) dt = 1   (unit area)
```

**Shifted impulse**: δ(t - t₀) fires at t = t₀.

**Sifting property** (EXAM CRITICAL):
```
∫[-∞ to ∞] f(t) · δ(t - t₀) dt = f(t₀)
```
The impulse "samples" f(t) at the point t₀. This is the mathematical basis of sampling.

**FT of an impulse**:
```
F{δ(t)} = ∫ δ(t) · e^(-j2πμt) dt = e^0 = 1
```
A single impulse has a flat (all-frequency) spectrum → it contains all frequencies equally.

**FT of impulse train** (comb function):
```
s_ΔT(t) = Σ[n=-∞ to ∞] δ(t - nΔT)

FT{s_ΔT(t)} = (1/ΔT) Σ[n=-∞ to ∞] δ(μ - n/ΔT)
```
An impulse train in time → impulse train in frequency (with spacing 1/ΔT).

---

### 2A.4 Continuous Fourier Transform ⭐⭐⭐

**Forward FT** (frequency analysis):
```
F(μ) = ∫[-∞ to ∞] f(t) · e^(-j2πμt) dt
```

**Inverse FT** (synthesis / reconstruction):
```
f(t) = ∫[-∞ to ∞] F(μ) · e^(j2πμt) dμ
```

**Notation**: μ is continuous frequency (Hz); t is continuous time or space.

**Example — Box function**:
```
f(t) = A   for |t| ≤ W/2
f(t) = 0   elsewhere

F(μ) = AW · sinc(μW)
```
where the **sinc function** is defined as:
```
sinc(m) = sin(πm) / (πm)
```
Note: sinc(0) = 1; sinc(n) = 0 for all nonzero integers n.

**Important FT pairs to know**:

| f(t) | F(μ) |
|------|------|
| δ(t) | 1 (flat) |
| 1 (constant) | δ(μ) |
| Box(t) of width W | W·sinc(μW) |
| Gaussian e^(-t²/2σ²) | σ√(2π) e^(-2π²σ²μ²) |
| Impulse train Σδ(t-nΔT) | (1/ΔT) Σδ(μ-n/ΔT) |

---

### 2A.5 Sampling Theory — Formal Derivation ⭐⭐⭐

**Step 1 — Sampling = multiplication by impulse train**:
```
f̃(t) = f(t) · s_ΔT(t) = Σ[n=-∞ to ∞] f(nΔT) · δ(t - nΔT)
```
The sampled signal f̃(t) is just a train of impulses, each scaled by the sample value f(nΔT).

**Step 2 — FT of sampled signal**:
By the convolution theorem (multiplication in time → convolution in frequency):
```
F̃(μ) = F(μ) ★ S(μ) = (1/ΔT) Σ[n=-∞ to ∞] F(μ - n/ΔT)
```
The spectrum of the sampled signal is an **infinite set of copies** of F(μ), spaced 1/ΔT apart.

**Step 3 — Recovery condition**:
If the copies do NOT overlap, we can recover F(μ) by using a rectangular (ideal LPF) window, then taking the inverse FT.

Copies don't overlap when:
```
1/ΔT > 2μ_max
```
Equivalently:
```
Sampling rate f_s = 1/ΔT > 2 × (highest frequency in f(t))
```
This is the **Nyquist-Shannon Sampling Theorem**.

**Step 4 — Band-limited functions**:
A function f(t) is **band-limited** if F(μ) = 0 for |μ| > μ_max. If f(t) is band-limited AND sampled above Nyquist, **perfect reconstruction is mathematically possible**.

---

### 2A.6 Aliasing — Formal Explanation ⭐⭐⭐

When ΔT is too large (undersampling, 1/ΔT < 2μ_max):
- The spectral copies F(μ - n/ΔT) overlap each other
- The overlapping tails of adjacent copies **add together** → the reconstructed spectrum is corrupted
- This corruption is **irreversible** — you cannot separate the aliased components after the fact
- High-frequency content appears as spurious low-frequency content

**In images**:
- Fine texture (high μ) → appears as a coarse pattern (low μ) = Moiré effect
- Sharp diagonal lines → jagged staircases
- Anti-aliasing fix: apply LPF to remove all μ > f_s/2 **before** sampling

---

### 2A.7 FFT Computational Advantage ⭐⭐

**Direct DFT** computation (naïve):
- For M-point DFT, each F(u) requires M complex multiplications → M output values × M = M² total
- Number of complex multiplications:
```
C_n(m) = m² / (4 log₂ m)    [Eq. 4-1 in Gonzalez]
```
Wait — the actual comparison:
- DFT: M² complex multiplications and M(M-1) additions
- FFT: (M/2) log₂M complex multiplications

**Speedup ratio**:
```
C_n(m) = m²             ← DFT operations
C_s(m) = (m/2) log₂m   ← FFT operations

Speedup = m² / [(m/2) log₂m] = 2m / log₂m
```

**Example**: M = 1024 = 2^10
- DFT: 1024² = 1,048,576 multiplications  
- FFT: (1024/2) × 10 = 5,120 multiplications
- **Speedup ≈ 205×**

For M = 4096: DFT needs 16,777,216 ops; FFT needs 24,576 ops → **682× faster**

**Why FFT works**: Exploits the periodicity and symmetry of the complex exponential W_M = e^(-j2π/M). The "twiddle factor" W_M^(ux) repeats, so computation can be reused via divide-and-conquer (butterfly operations). This requires M to be a power of 2.

**Practical implication**: Always zero-pad images to the next power of 2 before FFT to maximize speed.

---

### 2A.8 From Continuous FT → Discrete FT Pipeline

This is the conceptual chain that connects math to practice:

```
Continuous f(t)
      ↓ Fourier Series (periodic, continuous)
c_n = (1/T)∫f(t)e^(-j2πnt/T)dt
      ↓ Sample f(t) at intervals ΔT
Discrete samples f(x) = f(xΔT), x = 0,1,...,M-1
      ↓ Apply DFT (discrete approximation to Fourier Series)
F(u) = Σ f(x) e^(-j2πux/M),  u = 0,1,...,M-1
      ↓ IDFT to reconstruct
f(x) = (1/M) Σ F(u) e^(j2πux/M)
```

The DFT **assumes** f(x) is one period of a periodic signal. This is why:
- The spectrum F(u) is also periodic with period M
- F(u) for u > M/2 corresponds to negative frequencies (by periodicity)
- DC component is at F(0), not centered — centering requires the (-1)^(x+y) shift trick

---

## 3. 1D DISCRETE FOURIER TRANSFORM

### 3.1 DFT Formula ⭐⭐⭐ [Eq. 4-44]
```
F(u) = Σ[x=0 to M-1] f(x) · e^(-j2πux/M)
```
- u = frequency variable (u = 0, 1, 2, ..., M-1)
- x = spatial variable (x = 0, 1, 2, ..., M-1)
- M = number of samples
- Complex exponential `e^(-j2πux/M)` = cos(2πux/M) - j·sin(2πux/M)

### 3.2 IDFT Formula ⭐⭐⭐ [Eq. 4-45]
```
f(x) = (1/M) Σ[u=0 to M-1] F(u) · e^(j2πux/M)
```
Note: factor of 1/M is in the INVERSE, not the forward transform.

**Alternative convention**: Some books put 1/√M in both. Know which convention is used!

### 3.3 Manual DFT Computation ⭐⭐⭐
**Example from exam**: Compute DFT of `f = [2, 3, 2, 2, 6, 4]` (M=6)

The DFT formula: `F(u) = Σ[x=0 to 5] f(x) · e^(-j2πux/6)`

Using the table of complex exponentials provided:
- e^(j0) = 1
- e^(jπ/6) = 0.866 + 0.500i → e^(-jπ/6) = 0.866 - 0.500i
- e^(j2π/6) = 0.500 + 0.866i → e^(-j2π/6) = 0.500 - 0.866i
- e^(j3π/6) = j → e^(-j3π/6) = -j (but actually e^(jπ/2)=j)
- e^(j6π/6) = e^(jπ) = -1
- e^(j9π/6) = e^(j3π/2) = -j

**Computing F(0)**:
```
F(0) = f(0)·e^0 + f(1)·e^0 + f(2)·e^0 + f(3)·e^0 + f(4)·e^0 + f(5)·e^0
     = 2 + 3 + 2 + 2 + 6 + 4 = 19
```

**Computing F(1)** (u=1):
```
F(1) = Σ f(x) · e^(-j2πx/6)
x=0: 2 · e^0 = 2
x=1: 3 · e^(-jπ/3) = 3·(0.500 - 0.866i) = 1.5 - 2.598i
x=2: 2 · e^(-j2π/3) = 2·(-0.500 - 0.866i) = -1 - 1.732i
x=3: 2 · e^(-jπ) = 2·(-1) = -2
x=4: 6 · e^(-j4π/3) = 6·(-0.500 + 0.866i) = -3 + 5.196i
x=5: 4 · e^(-j5π/3) = 4·(0.500 + 0.866i) = 2 + 3.464i
Sum: (2+1.5-1-2-3+2) + (-2.598-1.732+0+5.196+3.464)i
   = -0.5 + 4.33i
```

**Computing F(2)** (u=2):
Using e^(-j4πx/6) = e^(-j2πx/3):
```
x=0: 2 · 1 = 2
x=1: 3 · e^(-j2π/3) = 3·(-0.5-0.866i) = -1.5 - 2.598i
x=2: 2 · e^(-j4π/3) = 2·(-0.5+0.866i) = -1 + 1.732i
x=3: 2 · e^(-j2π) = 2·1 = 2
x=4: 6 · e^(-j8π/3) = 6·(-0.5-0.866i) = -3 - 5.196i
x=5: 4 · e^(-j10π/3) = 4·(-0.5+0.866i) = -2 + 3.464i
Sum: (2-1.5-1+2-3-2) + (-2.598+1.732+0-5.196+3.464)i
   = -3.5 - 2.598i
```

**Result from Octave** (provided in exam): `F(w) = [6, -1-i, 0, -1+i]` for `[1,2,2,1]`

**Key shortcut F(0)**:
```
F(0) = sum of all f(x) values
```
Always true! F(0) is the sum (DC component).

### 3.4 IDFT Computation ⭐⭐⭐

**Given**: F(w) = [6, -1-i, 0, -1+i] for M=4, find f(x).

Formula: `f(x) = (1/4) Σ[u=0 to 3] F(u) · e^(j2πux/4)`

**f(0)**:
```
f(0) = (1/4)[F(0)·e^0 + F(1)·e^0 + F(2)·e^0 + F(3)·e^0]
     = (1/4)[6 + (-1-i) + 0 + (-1+i)]
     = (1/4)[6 - 1 - i + 0 - 1 + i]
     = (1/4)[4] = 1
```

**f(1)**:
```
f(1) = (1/4)[F(0)·e^0 + F(1)·e^(jπ/2) + F(2)·e^(jπ) + F(3)·e^(j3π/2)]
     = (1/4)[6·1 + (-1-i)·(j) + 0·(-1) + (-1+i)·(-j)]
Note: e^(jπ/2) = j, e^(jπ) = -1, e^(j3π/2) = -j
     = (1/4)[6 + (-1-i)(j) + 0 + (-1+i)(-j)]
     = (1/4)[6 + (-j - j²·1) + 0 + (j - j²)]
     = (1/4)[6 + (-j + 1) + (j + 1)]     [since j²=-1]
     = (1/4)[6 + 1 - j + 1 + j]
     = (1/4)[8] = 2
```

**f(2)** and **f(3)** similarly = 2 and 1. Verify: f = [1,2,2,1] ✓

**Exam question**: F(w) = [6, -1-i, 0, -1+i] is FFT of [1, 2, 2, 1].
To find f(4): but M=4, so f(4) ≡ f(0) (periodicity) = 1. Use IDFT formula directly.

### 3.5 Another IDFT Example
**Given** from exam: F = [16, 1-6.9282i, -5+3.4641i, 4, -5-3.4641i, 1+6.9282i] (M=6)

Find f(4):
```
f(4) = (1/6) Σ[u=0 to 5] F(u) · e^(j2π·4·u/6)
     = (1/6) Σ F(u) · e^(j8πu/6)
     = (1/6) Σ F(u) · e^(j4πu/3)
```

u=0: F(0)·e^0 = 16
u=1: F(1)·e^(j4π/3) = (1-6.9282i)·(-0.5-0.866i)
   = (1)(-0.5) + (1)(-0.866i) + (-6.9282i)(-0.5) + (-6.9282i)(-0.866i)
   = -0.5 - 0.866i + 3.4641i - 6i²·0.866... wait, let me compute properly:
   = (1-6.9282i)(-0.5-0.866i)
   = -0.5 - 0.866i + 3.4641i + 6.9282×0.866·i²
   = -0.5 - 0.866i + 3.4641i - 6
   = -6.5 + 2.598i

u=2: F(2)·e^(j8π/3) = (-5+3.4641i)·(-0.5+0.866i)
   = (-5)(-0.5) + (-5)(0.866i) + (3.4641i)(-0.5) + (3.4641i)(0.866i)
   = 2.5 - 4.33i - 1.732i + 3.4641×0.866·i²
   = 2.5 - 4.33i - 1.732i - 3
   = -0.5 - 6.062i

u=3: F(3)·e^(j4π) = 4·1 = 4

u=4: F(4)·e^(j16π/3) = (-5-3.4641i)·e^(j4π/3)  [since 16π/3 mod 2π = 16π/3 - 4π = 4π/3]
   = (-5-3.4641i)(-0.5-0.866i)
   = 2.5 + 4.33i + 1.732i + 3.4641×0.866·i²
   = 2.5 + 6.062i - 3
   = -0.5 + 6.062i

u=5: F(5)·e^(j20π/3) = (1+6.9282i)·e^(j2π/3) [since 20π/3 mod 2π = 20π/3 - 6π = 2π/3]
   = (1+6.9282i)(−0.5+0.866i)
   = -0.5 + 0.866i - 3.4641i + 6.9282×0.866·i²
   = -0.5 + 0.866i - 3.4641i - 6
   = -6.5 - 2.598i

Sum: 16 + (-6.5+2.598i) + (-0.5-6.062i) + 4 + (-0.5+6.062i) + (-6.5-2.598i)
Real: 16 - 6.5 - 0.5 + 4 - 0.5 - 6.5 = 6
Imag: 2.598 - 6.062 + 0 + 6.062 - 2.598 = 0

f(4) = 6/6 = **1**

---

## 4. 2D DISCRETE FOURIER TRANSFORM ⭐⭐⭐

### 4.1 2D DFT Formula [Eq. 4-67]
```
F(u,v) = Σ[x=0 to M-1] Σ[y=0 to N-1] f(x,y) · e^(-j2π(ux/M + vy/N))
```
- u = 0, 1, ..., M-1 (frequency in x-direction)
- v = 0, 1, ..., N-1 (frequency in y-direction)
- Result: M×N complex numbers

### 4.2 2D IDFT Formula [Eq. 4-68]
```
f(x,y) = (1/MN) Σ[u=0 to M-1] Σ[v=0 to N-1] F(u,v) · e^(j2π(ux/M + vy/N))
```

### 4.3 Relationship Between 1D and 2D DFT
The 2D DFT is separable:
```
F(u,v) = Σ_x [Σ_y f(x,y) e^(-j2πvy/N)] e^(-j2πux/M)
```
- First apply 1D DFT to each ROW
- Then apply 1D DFT to each COLUMN of the result
- Order doesn't matter (can also do columns first, then rows)

---

## 5. DFT PROPERTIES ⭐⭐⭐

### 5.1 Fourier Spectrum, Phase, and Power

**Fourier Spectrum (Magnitude)**:
```
|F(u,v)| = √[R(u,v)² + I(u,v)²]
```
where R = real part, I = imaginary part of F(u,v)

**Phase Angle**:
```
φ(u,v) = arctan[I(u,v) / R(u,v)]
```

**Power Spectrum**:
```
P(u,v) = |F(u,v)|² = R(u,v)² + I(u,v)²
```

**Total power** = Σ P(u,v) = Σ f(x,y)² (Parseval's theorem)

**Which is more important — magnitude or phase?**
- **Phase** encodes structural information (positions, edges, shapes)
- Magnitude encodes "how much" of each frequency
- Experiments show: phase is more perceptually important
- Swapping phases between two images → result looks like the image whose phase was used

### 5.2 DC Component ⭐⭐
```
F(0,0) = Σ Σ f(x,y) = MN × f̄
```
- F(0,0) = sum of all pixel values = MN × average intensity
- Represents the average "brightness" of the image
- Always the largest component in typical images
- The "bright dot" at center of FFT spectrum

**Example**: 8-bit image of size 100×100, all pixels = 50
→ F(0,0) = 100×100×50 = 500,000

### 5.3 Periodicity
```
F(u,v) = F(u+M, v+N) = F(u, v+N) = F(u+M, v)    [Eq. 4-83]
```
- DFT output is periodic with period M in u and N in v
- Consequence: values at u=M are same as u=0 (they "wrap around")
- This causes wraparound error in convolution (solved by zero padding)

### 5.4 Conjugate Symmetry (for Real-Valued Images) ⭐
```
F*(u,v) = F(-u,-v)    [Eq. 4-85]
```
This means:
```
|F(u,v)| = |F(-u,-v)|
φ(u,v) = -φ(-u,-v)
```
**Consequence**: the magnitude spectrum is symmetric about the origin.
- Only need to compute/store HALF of the spectrum (other half is mirror)
- Explains why FFT spectrum appears symmetric when you look at it

### 5.5 Translation Property
```
f(x-x₀, y-y₀) ↔ F(u,v) · e^(-j2π(ux₀/M + vy₀/N))
```
- Shifting the image in spatial domain = multiplying by a phase factor in frequency domain
- **The magnitude |F(u,v)| is unchanged!** (phase changes, magnitude does not)
- Translation in space doesn't affect the spectrum magnitude

Conversely:
```
f(x,y) · e^(j2π(u₀x/M + v₀y/N)) ↔ F(u-u₀, v-v₀)
```
- Multiplying image by exponential in spatial = shifting spectrum in frequency

### 5.6 Rotation Property
```
f(r, θ + θ₀) ↔ F(ρ, φ + θ₀)
```
(using polar coordinates r,θ in spatial; ρ,φ in frequency)
- Rotating image by θ₀ rotates its DFT by same angle θ₀
- Rotating spectrum rotates image

**Consequence**: vertical stripes in image → horizontal line in spectrum (perpendicular to stripes)

### 5.7 Centering the DFT ⭐⭐⭐

**The problem**: Standard DFT output places DC (F(0,0)) at the CORNER (0,0) of the spectrum, not the center. This makes it hard to apply radially symmetric filters.

**Solution**: Multiply image by (-1)^(x+y) BEFORE taking DFT:
```
f(x,y) · (-1)^(x+y) ↔ F(u - M/2, v - N/2)    [Eq. 4-76]
```
This shifts the DC component from corner to center of the spectrum.

**Why (-1)^(x+y) works**:
- `(-1)^(x+y) = e^(jπ(x+y)) = e^(j2π(M/2·x/M + N/2·y/N))`
- This is exactly the shift `(u₀,v₀) = (M/2, N/2)` needed to move DC to center

**In NumPy**: `np.fft.fftshift()` does this automatically after computing FFT.
- `np.fft.fftshift(np.fft.fft2(image))` → centered spectrum

**Reversing**: `np.fft.ifftshift()` un-shifts before IFFT.

---

## 6. CONVOLUTION THEOREM ⭐⭐⭐

### 6.1 The Fundamental Result [Eq. 4-95, 4-96]
```
Spatial Convolution ↔ Frequency Multiplication:
f(x,y) ★ h(x,y)  ⟺  F(u,v) · H(u,v)

Spatial Multiplication ↔ Frequency Convolution:
f(x,y) · h(x,y)  ⟺  F(u,v) ★ H(u,v)
```
(★ denotes convolution)

**This is THE most important theorem in frequency domain filtering!**

**In words**: 
- Convolving two signals in space is the same as MULTIPLYING their Fourier transforms
- This means complex spatial filtering (large kernel convolution) = simple pointwise multiplication in frequency domain

### 6.2 Why This Is Important
- Large spatial filter (e.g., 50×50 kernel on 512×512 image) requires 50×50 = 2500 multiplications per pixel → O(N²K²) total
- Frequency domain: FFT is O(N²logN), then pointwise multiply O(N²), then IFFT O(N²logN) → much faster for large kernels
- Also: some filters are more naturally expressed in frequency domain (motion blur, atmospheric blur)

---

## 7. ZERO PADDING ⭐⭐

### 7.1 Why Zero Padding?

**Circular (wraparound) convolution problem**: 
DFT assumes the signal is periodic. When you multiply F(u,v)·H(u,v) and take IDFT, you get CIRCULAR convolution, not LINEAR convolution. For finite signals, circular convolution wraps the result around, contaminating the edges.

**Solution**: Zero pad both signals to sufficient size before DFT.

### 7.2 Required Padding [Eq. 4-103]
For image f of size M×N and filter h of size A×B:
```
Padded size P×Q where:
P ≥ M + A - 1    (commonly use P = 2M)
Q ≥ N + B - 1    (commonly use Q = 2N)
```

For the common case where filter is at most M×N size:
```
P ≥ 2M - 1  →  use P = 2M
Q ≥ 2N - 1  →  use Q = 2N
```

**Why 2M works**: If image is M×M and filter is M×M, the linear convolution result has size (2M-1)×(2M-1). Padding to 2M×2M is sufficient.

### 7.3 Zero Padding Procedure
1. Pad image `f(x,y)` from M×N to P×Q with zeros (add zeros at bottom and right)
2. Pad filter `h(x,y)` from its size to P×Q with zeros
3. Compute DFTs: F_p(u,v) and H_p(u,v)
4. Multiply: G_p(u,v) = F_p(u,v) · H_p(u,v)
5. IDFT: g_p(x,y) = IDFT{G_p(u,v)}
6. **Extract** the top-left M×N portion of g_p — this is the valid result
   (The remainder contains wrapped-around residual and should be discarded)

---

## 8. FREQUENCY DOMAIN FILTERING ⭐⭐⭐

### 8.1 Complete Filtering Procedure [Eq. 4-104]

```
g(x,y) = Real{ IFFT{ H(u,v) · F(u,v) } }
```

**Full step-by-step**:
1. Input image `f(x,y)` of size M×N
2. Choose P = 2M, Q = 2N (for zero padding)
3. Zero-pad f to P×Q: `f_p(x,y)`
4. Multiply by `(-1)^(x+y)` to center the DFT
5. Compute `F(u,v) = DFT{f_p(x,y) · (-1)^(x+y)}`
6. Design filter `H(u,v)` of size P×Q centered at (P/2, Q/2)
7. Multiply: `G(u,v) = H(u,v) · F(u,v)`
8. Inverse DFT: `g_p(x,y) = IDFT{G(u,v)}`
9. Multiply result by `(-1)^(x+y)` again (to un-center)
10. Extract top-left M×N portion
11. Take real part: `g(x,y) = Real{g_p(x,y)}`
    (Small imaginary residuals are due to rounding errors)

### 8.2 Filter Design: H(u,v)
The filter H(u,v) is defined at frequencies (u,v), centered at (0,0) or (M/2, N/2).

**Distance from center**:
```
D(u,v) = √(u² + v²)    (if centered at origin)
D(u,v) = √((u - M/2)² + (v - N/2)²)    (if centered at center)
```

---

## 9. FREQUENCY DOMAIN FILTERS ⭐⭐⭐

### 9.1 Ideal Filters (ILPF, IHPF)

**Ideal Low-Pass Filter (ILPF)**:
```
H(u,v) = 1  if D(u,v) ≤ D₀   (pass low frequencies)
H(u,v) = 0  if D(u,v) > D₀   (block high frequencies)
```

**Ideal High-Pass Filter (IHPF)**:
```
H(u,v) = 0  if D(u,v) ≤ D₀
H(u,v) = 1  if D(u,v) > D₀
```

**Problem with ideal filters**: The sharp circular boundary in frequency domain corresponds to a `sinc` function in spatial domain. The sinc function has infinite extent with oscillating tails → **Gibbs phenomenon (ringing artifact)** in the filtered image.

### 9.2 Butterworth Low-Pass Filter ⭐⭐⭐

```
H(u,v) = 1 / (1 + (D(u,v)/D₀)^(2n))    [Butterworth LPF]
```
- `D₀` = cutoff frequency (where H = 0.5, i.e., -3dB point)
- `n` = order of filter (higher = sharper transition)
- No discontinuity → much less ringing than ideal filter

**Key values**:
- D = 0: H = 1/(1+0) = 1 (fully passes DC)
- D = D₀: H = 1/(1+1) = **0.5** (definition of cutoff)
- D → ∞: H → 0 (fully blocks high frequencies)

**Effect of order n**:
| n | Characteristic |
|---|---------------|
| 1 | Very smooth (no ringing), gentle rolloff |
| 2 | Slightly sharper, minimal ringing |
| 4 | Sharper, very slight ringing |
| High | Approaches ideal (significant ringing) |

**Butterworth High-Pass Filter**:
```
H_HP(u,v) = 1 / (1 + (D₀/D(u,v))^(2n))
```
Or: H_HP(u,v) = 1 - H_LP(u,v)

### 9.3 Constructing a Butterworth Filter Matrix ⭐⭐⭐
**Exam question**: Create 9×9 Butterworth LPF, n=4, D₀=3.

The 9×9 grid has coordinates (u,v) ranging from -4 to +4.

**Step 1**: For each (u,v), compute D(u,v) = √(u² + v²)
**Step 2**: Compute H(u,v) = 1/(1 + (D/3)^8) since 2n=2×4=8

**Sample values**:
| Position | D | D/D₀ | (D/D₀)^8 | H |
|----------|---|------|-----------|---|
| (0,0) | 0 | 0 | 0 | **1.000** |
| (1,0) | 1 | 1/3 | (1/3)^8 ≈ 0.000152 | **0.9998** |
| (0,1) | 1 | 1/3 | 0.000152 | **0.9998** |
| (2,0) | 2 | 2/3 | (2/3)^8 ≈ 0.039 | **0.963** |
| (3,0) | 3 | 1 | 1 | **0.500** (cutoff) |
| (1,1) | √2≈1.414 | 0.471 | (0.471)^8≈0.00184 | **0.998** |
| (2,1) | √5≈2.236 | 0.745 | (0.745)^8≈0.0564 | **0.947** |
| (2,2) | √8≈2.828 | 0.943 | (0.943)^8≈0.636 | **0.611** |
| (3,1) | √10≈3.162 | 1.054 | (1.054)^8≈1.52 | **0.397** |
| (3,2) | √13≈3.606 | 1.202 | (1.202)^8≈4.30 | **0.189** |
| (3,3) | √18≈4.243 | 1.414 | (1.414)^8≈16.0 | **0.059** |
| (4,0) | 4 | 4/3 | (4/3)^8≈9.99 | **0.091** |
| (4,4) | √32≈5.657 | 1.886 | (1.886)^8≈200 | **0.005** |

**The 9×9 grid** (by symmetry, same value for same D):
```
(u\v) -4    -3    -2    -1     0    -1    -2    -3    -4
  -4  .005  .024  .091  .187  .091  .187  .091  .024  .005
  -3  .024  .059  .189  .397  .500  .397  .189  .059  .024
  -2  .091  .189  .611  .963  .999  .963  .611  .189  .091
  -1  .187  .397  .963  .998  .999  .998  .963  .397  .187
   0  .091  .500  .999  .999  1.00  .999  .999  .500  .091
   1  .187  .397  .963  .998  .999  .998  .963  .397  .187
   2  .091  .189  .611  .963  .999  .963  .611  .189  .091
   3  .024  .059  .189  .397  .500  .397  .189  .059  .024
   4  .005  .024  .091  .187  .091  .187  .091  .024  .005
```

**7×7 version** (n=2, D₀=3): same approach but 2n=4:
```
H(u,v) = 1 / (1 + (D(u,v)/3)^4)
```
Grid ranges from -3 to +3.
| (0,0): D=0, H=1 | (1,0): D=1, H=1/(1+1/81)≈0.988 | (3,0): D=3, H=0.5 | (3,3): D=4.24, H=1/(1+(1.414)^4)≈0.2 |

### 9.4 Gaussian Low-Pass Filter (GLPF)
```
H(u,v) = e^(-D²(u,v) / 2D₀²)
```
- No ringing at all (Gaussian of Gaussian is Gaussian)
- D₀ = standard deviation in frequency domain
- Smooth transition, maximum smoothness

**Gaussian HPF**:
```
H_HP(u,v) = 1 - e^(-D²(u,v) / 2D₀²)
```

### 9.5 Summary: LPF vs. HPF Effects
| Filter | Keeps | Blocks | Visual Effect |
|--------|-------|--------|---------------|
| LPF (low-pass) | Low frequencies | High frequencies | Blurs image, removes noise |
| HPF (high-pass) | High frequencies | Low frequencies | Sharpens, enhances edges |

**Connection to spatial filtering**:
- Gaussian LPF in freq ↔ Gaussian blur in space
- Ideal HPF ↔ Laplacian-like in space (approximately)

---

## 10. WORKED EXAMPLES

### 10.1 1D Convolution ⭐⭐
**Exam**: Convolve [2,3,5,6,7,8,9] with [9,0,4]

**Method**: Flip second sequence, slide, multiply-and-sum.

Flip [9,0,4] → [4,0,9]

With zero padding, result has length 7+3-1=9:
```
Position 0: [4,0,9] × [2,0,0,0,0,0,0] = 4×2 = 8
Position 1: [4,0,9] × [3,2,0,0,0,0,0] = 4×3+0×2 = 12... wait
```

Actually using standard convolution notation `(f★g)[n] = Σ f[k]·g[n-k]`:

```
Result[0] = f[0]·h[0] = 2×9 = 18
Result[1] = f[0]·h[1] + f[1]·h[0] = 2×0 + 3×9 = 27
Result[2] = f[0]·h[2] + f[1]·h[1] + f[2]·h[0] = 2×4 + 3×0 + 5×9 = 8+0+45 = 53
Result[3] = f[1]·h[2] + f[2]·h[1] + f[3]·h[0] = 3×4+5×0+6×9 = 12+0+54 = 66
Result[4] = f[2]·h[2] + f[3]·h[1] + f[4]·h[0] = 5×4+6×0+7×9 = 20+0+63 = 83
Result[5] = f[3]·h[2] + f[4]·h[1] + f[5]·h[0] = 6×4+7×0+8×9 = 24+0+72 = 96
Result[6] = f[4]·h[2] + f[5]·h[1] + f[6]·h[0] = 7×4+8×0+9×9 = 28+0+81 = 109
Result[7] = f[5]·h[2] + f[6]·h[1] = 8×4+9×0 = 32
Result[8] = f[6]·h[2] = 9×4 = 36
```
**Result**: [18, 27, 53, 66, 83, 96, 109, 32, 36]

### 10.2 Log Transform of Fourier Spectrum
The Fourier spectrum values can range 0 to 10⁶.
Apply: `D(u,v) = c × log(1 + |F(u,v)|)`

Without log:
- Max value (10⁶) dominates display as pure white
- Values <1000 appear as black (indistinguishable)
- Only DC component visible as bright dot

With log (c=1):
- log(1 + 10⁶) ≈ 6.0 → max display value
- log(1 + 100) ≈ 2.0 → still clearly visible
- Much better dynamic range display

---

## 11. COMPLETE FORMULA SUMMARY — CHAPTER 4

```
Nyquist theorem:    f_s ≥ 2 × f_max

Euler's formula:    e^(jθ) = cos(θ) + j·sin(θ)

1D DFT:     F(u) = Σ[x=0 to M-1] f(x) · e^(-j2πux/M)
1D IDFT:    f(x) = (1/M) Σ[u=0 to M-1] F(u) · e^(j2πux/M)

2D DFT:     F(u,v) = ΣΣ f(x,y) · e^(-j2π(ux/M + vy/N))
2D IDFT:    f(x,y) = (1/MN) ΣΣ F(u,v) · e^(j2π(ux/M + vy/N))

F(0,0) = MN × f̄    (DC component = MN × mean intensity)
F(0) = Σ f(x)       (1D: DC = sum of all values)

Spectrum:    |F(u,v)| = √(R² + I²)
Phase:       φ(u,v) = arctan(I/R)
Power:       P(u,v) = |F(u,v)|²

Symmetry:    F*(u,v) = F(-u,-v)  [real images]
             |F(u,v)| = |F(-u,-v)|

Centering:   f(x,y)·(-1)^(x+y) ↔ F(u-M/2, v-N/2)
Periodicity: F(u,v) = F(u+M, v+N)
Translation: f(x-x₀,y-y₀) ↔ F(u,v)·e^(-j2π(ux₀/M+vy₀/N))
Rotation:    f(r,θ+θ₀) ↔ F(ρ,φ+θ₀)

Convolution theorem:  f★h ↔ F·H
Multiplication theorem: f·h ↔ F★H

Zero padding:  P ≥ 2M, Q ≥ 2N
Filtering:     g = Real{IFFT{H·F}}

Distance:       D(u,v) = √(u²+v²)    [centered at origin]
Butterworth LPF: H = 1/(1+(D/D₀)^(2n))
Gaussian LPF:    H = e^(-D²/2D₀²)
HPF:             H_HP = 1 - H_LP
```

---

## 12. CONCEPTUAL EXAM Q&A

**Q: Write 2D DFT and IDFT formulas**
> F(u,v) = ΣΣ f(x,y)·e^(-j2π(ux/M+vy/N)), f(x,y) = (1/MN)ΣΣ F(u,v)·e^(j2π(ux/M+vy/N))

**Q: What does F(0,0) represent?**
> F(0,0) is the DC component, equal to MN times the average intensity of the image. It represents the overall brightness/mean gray level. In the shifted spectrum, it appears as the brightest point at the center.

**Q: Why multiply by (-1)^(x+y) before FFT?**
> To shift the DC component from the corner (0,0) to the center (M/2, N/2) of the spectrum. This makes it easier to design and apply symmetric filters centered at the origin, and makes the spectrum easier to visualize.

**Q: What is aliasing? Give an example.**
> Aliasing occurs when an image is sampled below the Nyquist rate, causing high-frequency components to masquerade as low-frequency components. Example: a brick wall photographed at a distance creates false moiré patterns; a spinning wheel appears to rotate backwards in video.

**Q: Why does the Butterworth filter have less ringing than the ideal filter?**
> The ideal filter has a sharp cutoff in frequency domain, which corresponds to a sinc function (with infinite oscillating tails) in spatial domain → ringing. Butterworth has a smooth, gradual rolloff → its spatial equivalent decays much faster → minimal ringing.

**Q: Why use frequency domain filtering instead of spatial?**
> (1) Computationally faster for large filters: O(N²logN) vs O(N²K²). (2) Some degradations (motion blur, atmospheric turbulence) are naturally described in frequency domain. (3) Easier to design certain types of filters (e.g., notch filters for periodic noise removal).

**Q: What is the convolution theorem?**
> Convolution in the spatial domain is equivalent to multiplication in the frequency domain. f★h = IFFT{F·H}. This means to filter an image, we can: compute FFT, multiply by filter's frequency response, then IFFT — much faster than direct convolution for large filters.
