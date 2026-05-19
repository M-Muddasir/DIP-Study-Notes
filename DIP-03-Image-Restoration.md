# DIP Chapter 5: Image Restoration and Reconstruction
## Complete Study Notes — Gonzalez & Woods

---

## 1. DEGRADATION / RESTORATION MODEL ⭐⭐⭐

### 1.1 The Model [Eq. 5-1, 5-2]

**Spatial domain**:
```
g(x,y) = (h ★ f)(x,y) + η(x,y)
```

**Frequency domain**:
```
G(u,v) = H(u,v) · F(u,v) + N(u,v)
```

Where:
- `f(x,y)` = original (unknown) undegraded image — what we want to recover
- `h(x,y)` = degradation function (PSF — Point Spread Function) — the blur
- `η(x,y)` = additive noise — random contamination
- `g(x,y)` = observed/degraded image — what we actually have
- `H(u,v)` = OTF (Optical Transfer Function) — frequency domain version of PSF
- Goal: estimate `f̂(x,y)` from `g(x,y)`

### 1.2 The Two Challenges
1. **Noise**: random variation added to every pixel (sensor noise, transmission errors)
2. **Blur (degradation)**: each output pixel is a weighted sum of neighbors (convolution with PSF)

Both are present simultaneously in most real images.

### 1.3 Restoration Strategy
- If only NOISE: use spatial filtering (mean/median/adaptive filters) — Chapter 5.3
- If only BLUR: use inverse or Wiener filtering — Chapter 5.7
- If BOTH: more complex (Wiener filtering handles both)

---

## 2. NOISE PROBABILITY DENSITY FUNCTIONS ⭐⭐⭐

### 2.1 Overview — Why PDFs?
- Noise is random — described statistically by its probability density function (PDF)
- Different noise sources have different PDFs
- Knowing the noise type guides filter selection

### 2.2 Gaussian Noise ⭐⭐⭐ (Most Important)
**Formula** [Eq. 5-3]:
```
p(z) = (1 / √(2π)σ) × e^(-(z-μ)²/2σ²)
```
- μ = mean (average noise value)
- σ = standard deviation
- σ² = variance

**Characteristics**:
- Bell-shaped, symmetric about mean
- Fully characterized by just μ and σ
- 68% of values within 1σ, 95% within 2σ, 99.7% within 3σ
- Most common noise model in practice

**Sources**: electronic sensor noise, amplifier noise, quantization noise, thermal noise

**Visual appearance**: uniform grain/texture throughout image — no isolated black/white dots

**Effect on histogram**: input histogram convolved with Gaussian → shifted, broader histogram

**Best removed by**: Mean filter (arithmetic mean), Gaussian filter

### 2.3 Rayleigh Noise [Eq. 5-4]
```
p(z) = (2(z-a)/b) × e^(-(z-a)²/b)    for z ≥ a
p(z) = 0                               for z < a
```
- Mean: μ = a + √(πb/4)
- Variance: σ² = b(4-π)/4
- **Skewed to the right** (asymmetric)

**Source**: Range (depth) imaging systems, ultrasound

### 2.4 Erlang (Gamma) Noise [Eq. 5-7]
```
p(z) = (a^b · z^(b-1) · e^(-az)) / (b-1)!    for z ≥ 0
p(z) = 0                                       for z < 0
```
- a > 0, b must be positive integer
- Mean: b/a
- Variance: b/a²
- **Skewed right**, more general than exponential

**Source**: Laser imaging

### 2.5 Exponential Noise [Eq. 5-10]
```
p(z) = a·e^(-az)    for z ≥ 0
p(z) = 0            for z < 0
```
- Special case of Erlang with b=1
- Mean: 1/a
- Variance: 1/a²
- **Monotonically decreasing** from maximum at z=0

**Source**: Laser speckle

### 2.6 Uniform Noise [Eq. 5-13]
```
p(z) = 1/(b-a)    for a ≤ z ≤ b
p(z) = 0          otherwise
```
- Mean: (a+b)/2
- Variance: (b-a)²/12
- Flat histogram within range [a,b]

**Source**: Quantization error (round-off in A/D conversion)

### 2.7 Salt-and-Pepper (Impulse) Noise ⭐⭐⭐ [Eq. 5-16]
```
p(z) = Pa    if z = a   (pepper: z=0 or dark value → dark spots)
p(z) = Pb    if z = b   (salt: z=L-1 or bright value → white spots)
p(z) = 0     otherwise
```
- Pa = probability of pepper noise (dark impulses)
- Pb = probability of salt noise (white impulses)
- If Pa=0: only salt (white dots)
- If Pb=0: only pepper (dark dots)

**Visual appearance**: random black and white dots scattered throughout image — like grains of salt and pepper thrown on the image

**Sources**: 
- Faulty camera sensors (stuck/dead pixels)
- Transmission bit errors
- Sharp transients in signal

**Noise density**: P = Ps + Pp (total fraction of corrupted pixels)

**Mean** [Eq. 5-17]:
```
z̄ = (0)·Pp + K·(1 - Ps - Pp) + (2^k - 1)·Ps
```
where K = mean of uncorrupted pixels, 2^k - 1 = max intensity (255 for 8-bit)

**Variance** [Eq. 5-18]:
```
σ² = (0-z̄)²·Pp + (K-z̄)²·(1-Ps-Pp) + (2^k-1-z̄)²·Ps
```

**Best removed by**: Median filter (excellent), Min filter (for pepper only), Max filter (for salt only)

**Why NOT mean filter**: the 255 (salt) or 0 (pepper) values greatly distort the average

### 2.8 Periodic Noise
- Not random but spatially periodic
- Appears as a regular pattern of sinusoidal variation
- **Visual**: ripples or regular banding in the image
- **Frequency domain**: appears as bright spots at specific frequencies (conjugate symmetric pairs)
- **Best removed by**: Notch reject filter in frequency domain

---

## 3. SPATIAL FILTERS FOR NOISE REMOVAL ⭐⭐⭐

### 3.1 Mean Filters

All operate on an m×n rectangular window S_xy centered at (x,y).
Sort notation: Let values in window be z₁, z₂, ..., z_(mn)

#### Arithmetic Mean Filter [Eq. 5-23]
```
f̂(x,y) = (1/mn) Σ_(s,t)∈S_xy g(s,t)
```
- Simple average of all values in window
- Blurs image
- Reduces random (Gaussian) noise
- Effect: smooths out local variation

#### Geometric Mean Filter [Eq. 5-24]
```
f̂(x,y) = [Π_(s,t)∈S_xy g(s,t)]^(1/mn)
```
- Product of all values, raised to power (1/mn) = mn-th root
- Achieves similar smoothing as arithmetic mean
- **Less blurring** than arithmetic mean
- Cannot handle zero values (product becomes 0)
- Better for Gaussian noise (comparable to arithmetic mean but preserves more detail)

#### Harmonic Mean Filter [Eq. 5-25]
```
f̂(x,y) = mn / Σ_(s,t)∈S_xy [1/g(s,t)]
```
- mn divided by sum of reciprocals
- Works well for **Gaussian noise**
- Works well for **SALT noise** (bright impulses)
- **FAILS for PEPPER noise** (1/0 is undefined → zero values blow up denominator)

#### Contraharmonic Mean Filter ⭐⭐ [Eq. 5-26]
```
f̂(x,y) = Σ g(s,t)^(Q+1) / Σ g(s,t)^Q
```
- Q = order of the filter (can be positive or negative)

**Behavior based on Q**:
| Q value | Effect |
|---------|--------|
| Q > 0 (e.g., +1.5) | Removes PEPPER (dark) noise — emphasizes larger values |
| Q < 0 (e.g., -1.5) | Removes SALT (white) noise — emphasizes smaller values |
| Q = 0 | Reduces to ARITHMETIC mean |
| Q = -1 | Reduces to HARMONIC mean |

**Memory trick**: 
- Pepper = dark → Q positive (lifts dark values)
- Salt = bright → Q negative (suppresses bright values)
- "P" for Pepper = "P"ositive Q

### 3.2 Order-Statistic Filters ⭐⭐⭐

Sort all values in m×n window: `z_(1) ≤ z_(2) ≤ ... ≤ z_(mn)`
(z_(1) = minimum, z_(mn) = maximum)

#### Median Filter ⭐⭐⭐ [Eq. 5-27]
```
f̂(x,y) = median{g(s,t)}    (s,t) ∈ S_xy
```
For odd mn: median = z_((mn+1)/2)
For 3×3 (mn=9): median = z_(5) — the 5th value when sorted

**Why median is best for salt-and-pepper**:
- Salt (255) and pepper (0) are outliers — they end up at positions z_(1) or z_(mn) after sorting
- They are IGNORED by the median (they don't affect the middle value)
- Adjacent valid pixels are not distorted

**Property**: Preserves edges much better than mean filters

**Example** (from exam, 3×3 neighborhood):
```
Values: 2,4,4,3,44,8,5,6,7  
Sorted: 2,3,4,4,5,6,7,8,44
Median = 5 (5th value)
→ The outlier "44" is eliminated!
```

#### Max Filter [Eq. 5-28]
```
f̂(x,y) = max{g(s,t)} = z_(mn)    (100th percentile)
```
- Returns the MAXIMUM value in the window
- **Removes pepper (dark) noise** — dark spots are replaced by the max (brighter) neighbor
- **Brightens image** (morphological dilation effect)
- Also useful for finding brightest points

#### Min Filter [Eq. 5-29]
```
f̂(x,y) = min{g(s,t)} = z_(1)    (0th percentile)
```
- Returns the MINIMUM value in the window
- **Removes salt (white) noise** — bright spots replaced by min (darker) neighbor
- **Darkens image** (morphological erosion effect)

#### Midpoint Filter [Eq. 5-30]
```
f̂(x,y) = (1/2)[max{g(s,t)} + min{g(s,t)}]
         = (1/2)[z_(mn) + z_(1)]
```
- Average of maximum and minimum
- Best for **Gaussian and uniform noise** (where extremes bracket the mean)
- Not suitable for salt-and-pepper (extremes ARE the noise)

#### Alpha-Trimmed Mean Filter ⭐⭐ [Eq. 5-31]
```
f̂(x,y) = (1/(mn-d)) Σ_(r) g_r(s,t)
```
- Delete d/2 lowest AND d/2 highest values
- Average the remaining (mn-d) values
- `g_r(s,t)` = remaining values after trimming

**Effect based on d**:
| d value | Result |
|---------|--------|
| d = 0 | Arithmetic mean (no trimming) |
| d = mn-1 | Median filter (only middle value remains) |
| 0 < d < mn-1 | Between mean and median |

**Best for**: **Mixed noise** — combination of Gaussian AND impulse noise
- Trimming removes outliers (impulse noise)
- Averaging remaining values reduces Gaussian noise

---

## 4. ADAPTIVE FILTERS ⭐⭐⭐

### 4.1 Adaptive Local Noise Reduction Filter [Eq. 5-32]

**Goal**: Automatically adjust filtering strength based on LOCAL image statistics.

```
f̂(x,y) = g(x,y) - (σ²_η / σ²_L) × [g(x,y) - m_L]
```

Where (all computed in window S_xy around (x,y)):
- `σ²_η` = noise variance (GLOBAL — assumed known or estimated from flat region)
- `σ²_L` = local variance in window around (x,y)
- `m_L` = local mean in window around (x,y)
- `g(x,y)` = observed noisy pixel value

**Behavior analysis**:

| Condition | Meaning | Action |
|-----------|---------|--------|
| σ²_η = 0 | No noise exists | f̂ = g(x,y) — return original pixel unchanged |
| σ²_L ≫ σ²_η | High local variance = edge or detail area | f̂ ≈ g(x,y) — preserve edge, don't smooth |
| σ²_L = σ²_η | Local variation = noise level | f̂ = m_L — return local mean (maximum smoothing) |
| σ²_L < σ²_η | Impossible? Clamp ratio to 1 in practice | Return m_L |

**Key insight**: the filter is strong in smooth areas (flat = low local variance) and weak at edges (high local variance = likely real structure).

**Step-by-step**:
1. Estimate global noise variance σ²_η (from a uniform/flat region of image)
2. For each pixel (x,y):
   a. Extract window of pixels around (x,y)
   b. Compute local mean m_L = average of window
   c. Compute local variance σ²_L = average of (pixel - m_L)²
   d. Compute ratio r = σ²_η / σ²_L (if r > 1, set r = 1)
   e. Output: f̂(x,y) = g(x,y) - r × [g(x,y) - m_L]

**Worked example** (from previous study guide):
- g(x,y) = 130, m_L = 100, σ²_L = 400, σ²_η = 200
- f̂ = 130 - (200/400)(130-100) = 130 - 0.5×30 = 130 - 15 = **115**

### 4.2 Adaptive Median Filter ⭐⭐⭐

**Why adaptive?**
- Fixed median filter with window size k works well for impulse density ≤ certain threshold
- For HIGH impulse density: larger window needed to find uncorrupted median
- For LOW impulse density (fine detail): small window preserves detail better
- **Solution**: dynamically adjust window size

**Key variables**:
- `z_min` = minimum value in current window
- `z_max` = maximum value in current window  
- `z_med` = median value in current window
- `z_xy` = intensity of center pixel
- `S_max` = maximum allowed window size (e.g., 7×7)

**Algorithm**:
```
STAGE A:
    A1 = z_med - z_min
    A2 = z_med - z_max
    
    IF A1 > 0  AND  A2 < 0:
        → z_med is NOT an impulse noise value
        → go to STAGE B
    ELSE:
        → z_med might be corrupted
        → increase window size
        IF window_size ≤ S_max:
            → repeat Stage A with larger window
        ELSE:
            → output z_med (can't do better)

STAGE B:
    B1 = z_xy - z_min
    B2 = z_xy - z_max
    
    IF B1 > 0  AND  B2 < 0:
        → center pixel z_xy is NOT an impulse
        → output z_xy  (preserve original center pixel!)
    ELSE:
        → center pixel IS an impulse
        → output z_med  (replace with median)
```

**Logic explained**:
- Stage A checks: is the median itself a valid (non-noise) value?
  - If z_med is between z_min and z_max (strictly), it's likely valid → proceed to B
  - If z_med equals z_min or z_max → likely the window is full of impulses → expand
- Stage B checks: is the center pixel corrupted?
  - If center pixel z_xy is between z_min and z_max → it's valid, keep it
  - Otherwise → replace with median

**Advantages over fixed median**:
1. Can handle higher impulse density
2. Preserves fine detail (doesn't replace valid pixels)
3. Adapts window size only where needed

---

## 5. PERIODIC NOISE REMOVAL ⭐⭐

### 5.1 Detection in Frequency Domain
Periodic noise creates PAIRS of bright spots in the DFT spectrum (conjugate symmetric).
- Vertical stripes in image → horizontal bright spots in spectrum (perpendicular)
- If noise frequency is (u₀, v₀), spots appear at ±(u₀, v₀)

### 5.2 Notch Reject Filter [Eq. 5-33 to 5-40]
```
H_NR(u,v) = Π H_k(u,v) · H_{-k}(u,v)
```
- Product of notch filters, one pair per noise frequency
- Each notch filters out a specific frequency and its conjugate

**Individual notch** (Butterworth, order n, centered at (u_k, v_k)):
```
H_k(u,v) = 1 / (1 + (D₀_k / D_k(u,v))^(2n))
```

**Distance to notch center** (with respect to center of frequency rectangle) [Eq. 5-34, 5-35]:
```
D_k(u,v)  = [(u - M/2 - u_k)² + (v - N/2 - v_k)²]^(1/2)
D_{-k}(u,v) = [(u - M/2 + u_k)² + (v - N/2 + v_k)²]^(1/2)
```
- Notches are always **symmetric pairs**: if notch is at (u_k, v_k), its conjugate is at (-u_k, -v_k)
- D₀_k = radius of the k-th notch (can differ for each pair)

### 5.3 Notch Pass Filter
```
H_NP(u,v) = 1 - H_NR(u,v)
```
- Passes only the noise frequencies (everything else blocked)
- Used to extract/isolate the noise pattern for analysis

### 5.4 Optimum Notch Filter
More sophisticated: estimate noise η̂(x,y) from notch-passed image, then subtract:
```
f̂(x,y) = g(x,y) - w(x,y) · η̂(x,y)
```
where w(x,y) is a weighting function that minimizes local variance of f̂.

**Result**: image on right in exam showing vertical striping = **periodic noise** → remove with **notch reject filter** in frequency domain.

---

## 6. LINEAR POSITION-INVARIANT DEGRADATION ⭐⭐

### 6.1 Linear Systems
A system H is LINEAR if:
```
H[a·f₁(x,y) + b·f₂(x,y)] = a·H[f₁(x,y)] + b·H[f₂(x,y)]
```
- Superposition holds: response to sum = sum of responses
- Scaling: response to scaled input = scaled response

### 6.2 Position (Shift) Invariant
H is position-invariant (shift-invariant) if:
```
If H[f(x,y)] = g(x,y), then H[f(x-α, y-β)] = g(x-α, y-β)
```
- The response to a shifted input is just the shifted version of the response
- The system behaves the same regardless of WHERE in the image it's applied

### 6.3 Impulse Response / PSF
For a LINEAR POSITION-INVARIANT (LPI) system, the entire system is characterized by its **impulse response** h(x,y):
```
g(x,y) = h(x,y) ★ f(x,y)    (convolution)
```
- h(x,y) = output when input is a single point (impulse) δ(x,y)
- Also called: PSF (Point Spread Function) — how a point of light is "spread" by the lens

**In frequency domain** (using convolution theorem):
```
G(u,v) = H(u,v) · F(u,v)
```
- H(u,v) = DFT{h(x,y)} = OTF (Optical Transfer Function)

### 6.4 Why This Matters
- If a blur/degradation is LPI, we can model it as convolution with PSF
- We can then try to "undo" the blur using deconvolution
- Most common image degradations (defocus, motion blur, atmospheric turbulence) ARE LPI

---

## 7. SPECIFIC DEGRADATION MODELS ⭐⭐⭐

### 7.1 Atmospheric Turbulence [Eq. 5-68]
Models the blurring effect of atmospheric turbulence (haze, heat shimmer):
```
H(u,v) = e^(-k(u² + v²)^(5/6))
```
- k = turbulence constant (depends on severity: k=0.00025 mild, k=0.001 severe)
- Isotropic (same in all directions)
- Low-pass (blurs high frequencies more than low)
- The exponent 5/6 comes from fluid dynamics (Kolmogorov theory)

### 7.2 Defocus (Lens Blur)
Circular uniform blur (uniform circle of radius R):
```
h(x,y) = { 1/(πR²)  if x²+y² ≤ R²
           { 0        otherwise
```
```
H(u,v) = J₁(πRD) / (πRD)    [J₁ = Bessel function of first kind]
```
where D = distance from frequency origin

### 7.3 Motion Blur ⭐⭐⭐ [Eq. 5-77]
**Uniform linear motion** of T seconds, distance a in x-direction:
```
H(u,v) = (T/πua) · sin(πua) · e^(-jπua)
```

**General case** — motion by (a,b) over time T:
```
H(u,v) = T · sinc(ua + vb) · e^(-jπ(ua+vb))
```
where `sinc(x) = sin(πx)/(πx)`

**Properties**:
- H(u,v) = 0 at certain frequencies (zeros of sinc)
- Makes inverse filtering very difficult (division by zero)
- Non-isotropic (depends on direction of motion)

**Example**: Camera shake during exposure → motion blur
- The blurred image = original convolved with h(x,y)
- h(x,y) is a line of pixels in the direction of motion

---

## 8. INVERSE FILTERING ⭐⭐

### 8.1 Basic Inverse Filter [Eq. 5-78]
Given: G(u,v) = H(u,v)·F(u,v) + N(u,v)

Solve for F̂(u,v):
```
F̂(u,v) = G(u,v)/H(u,v) = F(u,v) + N(u,v)/H(u,v)
```

### 8.2 The Problem — Noise Amplification
When H(u,v) is small (near zero):
```
N(u,v)/H(u,v) → ∞
```
Even tiny noise gets amplified enormously. This destroys the restored image.

**When H = 0**: zeros of H correspond to "missing" frequency information — impossible to recover.

### 8.3 Truncated Inverse Filter (Practical Solution)
```
F̂(u,v) = { G(u,v)/H(u,v)    if |H(u,v)| > threshold
           { 0                 otherwise
```
or
```
F̂(u,v) = { G(u,v)/H(u,v)    if D(u,v) ≤ D₀
           { G(u,v)            otherwise
```
(Don't apply inverse filter for frequencies where H is near zero)

**Limitation**: Still amplifies noise in regions where H is small but nonzero.

### 8.4 Better Solutions
**Wiener Filter** (optimal in MMSE sense):
```
F̂(u,v) = [H*(u,v) / (|H(u,v)|² + S_η(u,v)/S_f(u,v))] · G(u,v)
```
- S_η = power spectrum of noise
- S_f = power spectrum of original image
- When S_η/S_f → 0 (no noise): approaches inverse filter
- When S_η/S_f is large: becomes heavily regularized

---

## 9. NOISE ESTIMATION ⭐⭐

### 9.1 Estimating Noise Parameters from Image Strips [Eq. 5-19, 5-20]
Take a small patch S from a flat (constant) region of the image. Let p_S(z_i) = normalized histogram of the patch (probability estimate at intensity z_i).

**Mean** [Eq. 5-19]:
```
z̄ = Σ[i=0 to L-1] z_i · p_S(z_i)
```

**Variance** [Eq. 5-20]:
```
σ² = Σ[i=0 to L-1] (z_i - z̄)² · p_S(z_i)
```

**Why a flat region?**
- In a perfectly flat region, ALL pixel variation = noise (no signal variation)
- So z̄ estimates the noise mean, σ² estimates noise variance
- Compare histogram shape to known PDF shapes to identify noise type

### 9.2 Estimating Noise Type from Histogram
- Bell-shaped histogram in flat region → **Gaussian** noise
- Right-skewed bell → **Rayleigh** noise
- Steeply decreasing curve → **Exponential** noise
- Flat/rectangular histogram → **Uniform** noise
- Spikes at 0 and/or 255 only → **Salt-and-pepper** noise
- For S&P: histogram peak heights at 0 and 255 estimate Pp and Ps directly

---

## 10. FILTER SELECTION GUIDE ⭐⭐⭐

### By Noise Type
| Noise Type | Best Filter | Why |
|------------|-------------|-----|
| Gaussian | Arithmetic mean or Gaussian spatial | Averages out symmetric noise |
| Salt-and-pepper | Median | Outliers sorted to extremes, ignored |
| Salt only (bright) | Min filter | Replaces bright outlier with local min |
| Pepper only (dark) | Max filter | Replaces dark outlier with local max |
| Uniform | Midpoint filter | (max+min)/2 = center of uniform distribution |
| Mixed (Gaussian + impulse) | Alpha-trimmed mean | Trims outliers, averages rest |
| Periodic | Notch reject (frequency domain) | Targets specific frequency components |
| General (unknown density) | Adaptive median | Adjusts window to local conditions |
| Variable noise | Adaptive local noise reduction | Strong in flat, weak at edges |

### By Context
| Situation | Choose |
|-----------|--------|
| Want to preserve edges | Median (best), or adaptive filters |
| Maximum noise reduction (don't care about edges) | Arithmetic mean or Gaussian |
| Very high impulse density | Adaptive median (expands window) |
| Fine detail + some impulse | Adaptive median |
| Mixed noise types | Alpha-trimmed mean |

---

## 11. COMPLETE FORMULA SUMMARY — CHAPTER 5

```
Degradation model (spatial):   g(x,y) = (h★f)(x,y) + η(x,y)
Degradation model (freq):      G(u,v) = H(u,v)·F(u,v) + N(u,v)

NOISE PDFs:
Gaussian:      p(z) = (1/√(2π)σ) e^(-(z-μ)²/2σ²)
Rayleigh:      p(z) = (2(z-a)/b) e^(-(z-a)²/b)     z≥a
Erlang:        p(z) = (a^b z^(b-1) e^(-az))/(b-1)!  z≥0
Exponential:   p(z) = a·e^(-az)                      z≥0
Uniform:       p(z) = 1/(b-a)                        a≤z≤b
S&P:           p(z) = Pa if z=a (pepper); Pb if z=b (salt)

MEAN FILTERS:
Arithmetic:    f̂ = (1/mn) Σ g
Geometric:     f̂ = [Π g]^(1/mn)
Harmonic:      f̂ = mn / Σ(1/g)
Contraharmonic: f̂ = Σg^(Q+1) / Σg^Q
               [Q>0: removes pepper; Q<0: removes salt]

ORDER-STATISTIC:
Median:        f̂ = z_(median position)
Max:           f̂ = z_(mn)     [removes pepper]
Min:           f̂ = z_(1)      [removes salt]
Midpoint:      f̂ = (z_(1) + z_(mn))/2
Alpha-trimmed: f̂ = (1/(mn-d)) Σ_remaining g_r

ADAPTIVE LOCAL:
f̂ = g(x,y) - (σ²_η/σ²_L)(g(x,y) - m_L)
  where σ²_η = noise variance, σ²_L = local variance, m_L = local mean

DEGRADATION MODELS:
Atmospheric:   H(u,v) = e^(-k(u²+v²)^(5/6))
Motion blur:   H(u,v) = (T/πua)·sin(πua)·e^(-jπua)

INVERSE FILTER:
F̂(u,v) = G(u,v)/H(u,v) = F(u,v) + N(u,v)/H(u,v)

NOTCH REJECT:  H_NR = Π H_k · H_{-k}
NOTCH PASS:    H_NP = 1 - H_NR
```

---

## 12. CONCEPTUAL Q&A

**Q: What type of filter is applied on noisy Lena (granular noise → clean)?**
> The image shows granular/speckle noise (Gaussian noise). The filtered image is smooth. A **median filter** or **Gaussian smoothing filter** (arithmetic mean) was applied. Looking at the result — if edges are preserved well → median. If slightly blurred → Gaussian/mean filter.

**Q: Image on right shows vertical stripes — what noise and how to remove?**
> The regular vertical banding indicates **periodic noise**. In the frequency domain, periodic noise appears as bright spots (conjugate symmetric pairs) away from the DC component. Remove using a **notch reject filter** in the frequency domain — design a filter that blocks those specific frequency components.

**Q: What is the difference between image degradation and noise?**
> **Degradation** (blur): the image is convolved with a PSF h(x,y) — nearby pixels get mixed together (blur, motion, defocus). **Noise** η(x,y): random additive contamination at each pixel independently. Both are present in the model g = h★f + η.

**Q: Why can't we just invert the blur perfectly?**
> Because of noise. The inverse filter gives F̂ = G/H = F + N/H. When H is small or zero, the noise term N/H becomes infinitely large. Even tiny noise is amplified enough to destroy the reconstruction. This is why truncated or Wiener filtering is used instead.

**Q: When does the adaptive local filter perform maximum smoothing vs. no smoothing?**
> Maximum smoothing: when σ²_L = σ²_η (local variation equals noise level → everything you see is noise). No smoothing: when σ²_η = 0 (no noise) OR σ²_L >> σ²_η (at edges, local variance is much larger than noise variance → preserve the edge).

**Q: Why is adaptive median filter better than fixed median for high impulse density?**
> Fixed median with 3×3 window: if more than half the pixels in the window are corrupted, the median itself is a corrupted value. Adaptive median expands the window size until a reliable (uncorrupted) median is found, then checks whether the center pixel itself is corrupted before deciding whether to replace it.

**Q: Distinguish between the three types of contraharmonic filter behavior**
> Q=0: arithmetic mean (baseline); Q>0: emphasizes larger pixel values, filtering out small (pepper/dark) impulses; Q<0: emphasizes smaller pixel values, filtering out large (salt/bright) impulses. Can't use both signs simultaneously — must know noise type first.
