# DIP MASTER REFERENCE — All Formulas + Fully Solved Exam Examples
## The Complete One-Stop Exam Preparation Sheet

---

# PART 1: MASTER FORMULA SHEET

## CHAPTER 3 — INTENSITY TRANSFORMATIONS & SPATIAL FILTERING

```
╔══════════════════════════════════════════════════════════════╗
║  FUNDAMENTAL:      g(x,y) = T[f(x,y)]                      ║
║  POINT PROCESS:    s = T(r)                                  ║
╚══════════════════════════════════════════════════════════════╝

INTENSITY TRANSFORMS:
  Image Negative:   s = (L-1) - r
  Log Transform:    s = c·log(1 + r)        [1 prevents log(0)]
  Power-Law:        s = c·r^γ               [γ<1 brightens, γ>1 darkens]
  Gamma Correction: pre-process with γ = 1/γ_display

HISTOGRAM:
  Unnormalized:     h(r_k) = n_k
  Normalized:       p(r_k) = n_k / MN
  Equalization:     s_k = (L-1) × Σ[j=0→k] p(r_j) = (L-1) × CDF(r_k)

SPATIAL FILTERING:
  Convolution:      g(x,y) = Σ_s Σ_t w(s,t) · f(x-s, y-t)
  Correlation:      g(x,y) = Σ_s Σ_t w(s,t) · f(x+s, y+t)

FILTERS:
  Box 3×3:       [1 1 1; 1 1 1; 1 1 1] / 9
  Gaussian:      h(x,y) = (1/2πσ²) e^(-(x²+y²)/2σ²)
  Int. Gaussian (σ=1): [1 2 1; 2 4 2; 1 2 1] / 16

DERIVATIVES:
  1st (x):       f(x+1,y) - f(x,y)
  2nd (Laplacian): f(x+1,y)+f(x-1,y)+f(x,y+1)+f(x,y-1) - 4f(x,y)
  Gradient mag:  M ≈ |Gx| + |Gy|

SOBEL:
  Gx = [-1 0 1; -2 0 2; -1 0 1]
  Gy = [-1 -2 -1; 0 0 0; 1 2 1]

LAPLACIAN KERNELS:
  4-neighbor: [0 1 0; 1 -4 1; 0 1 0]
  8-neighbor: [1 1 1; 1 -8 1; 1 1 1]

LoG: -(1/πσ⁴)[1-(x²+y²)/2σ²] e^(-(x²+y²)/2σ²)
DoG: G(x,y,σ₁) - G(x,y,σ₂)     [σ₂/σ₁ ≈ 1.6]

Unsharp Mask: g = f + k(f - f_blur)    [k=1: unsharp; k>1: highboost]
Sharpening:   g = f - ∇²f   (neg. center Laplacian)
```

---

## CHAPTER 4 — FREQUENCY DOMAIN FILTERING

```
╔══════════════════════════════════════════════════════════════╗
║  Euler:    e^(jθ) = cos(θ) + j·sin(θ)                      ║
║  Complex:  C = R+jI,  C* = R-jI,  |C| = √(R²+I²)          ║
║  Polar:    C = |C|e^(jθ),  θ = arctan(I/R)                 ║
║  Nyquist:  f_s = 1/ΔT ≥ 2 × f_max                          ║
╚══════════════════════════════════════════════════════════════╝

FOURIER SERIES (periodic continuous f(t), period T):
  f(t)  = Σ[n=-∞→∞] c_n · e^(j2πnt/T)
  c_n   = (1/T) ∫[0→T] f(t) · e^(-j2πnt/T) dt

IMPULSE & SIFTING:
  ∫ f(t)·δ(t-t₀) dt = f(t₀)
  FT{δ(t)} = 1  (flat spectrum — contains ALL frequencies)

CONTINUOUS FT:
  F(μ) = ∫[-∞→∞] f(t) · e^(-j2πμt) dt
  f(t) = ∫[-∞→∞] F(μ) · e^(j2πμt) dμ
  sinc(m) = sin(πm)/(πm)      [Box width W → AW·sinc(μW)]

SAMPLING:
  f̃(t) = f(t)·Σδ(t-nΔT)  →  F̃(μ) = (1/ΔT)Σ F(μ-n/ΔT)
  Spectrum = infinite copies of F(μ) spaced 1/ΔT apart

FFT SPEEDUP:
  DFT ops:  M²
  FFT ops:  (M/2)·log₂M
  Speedup = 2M/log₂M    [e.g. M=1024: 205×  faster]

1D DFT:   F(u) = Σ[x=0→M-1] f(x) · e^(-j2πux/M)
1D IDFT:  f(x) = (1/M) Σ[u=0→M-1] F(u) · e^(j2πux/M)

2D DFT:   F(u,v) = Σ_x Σ_y f(x,y) · e^(-j2π(ux/M + vy/N))
2D IDFT:  f(x,y) = (1/MN) Σ_u Σ_v F(u,v) · e^(j2π(ux/M + vy/N))

SPECTRUM:
  DC component:   F(0,0) = MN × f̄   (= sum of all pixel values)
  Magnitude:      |F(u,v)| = √(R² + I²)
  Phase:          φ(u,v) = arctan(I/R)
  Power:          P(u,v) = |F(u,v)|² = R² + I²

PROPERTIES:
  Conjugate sym:  F*(u,v) = F(-u,-v)  → |F(u,v)| = |F(-u,-v)|
  Periodicity:    F(u,v) = F(u+M, v+N)
  Centering:      f(x,y)·(-1)^(x+y) ↔ F(u-M/2, v-N/2)
  Translation:    f(x-x₀,y-y₀) ↔ F(u,v)·e^(-j2π(ux₀/M+vy₀/N))
  Rotation:       f(r,θ+θ₀) ↔ F(ρ,φ+θ₀)

CONVOLUTION THEOREM:
  f★h ↔ F·H    (spatial convolution = freq multiplication)
  f·h ↔ F★H    (spatial multiplication = freq convolution)

FILTERING:
  g(x,y) = Real{ IFFT{ H(u,v) · F(u,v) } }
  Zero padding: P ≥ 2M, Q ≥ 2N
  Distance: D(u,v) = √(u² + v²)

FILTERS:
  Butterworth LPF: H = 1 / (1 + (D/D₀)^(2n))
  Butterworth HPF: H = 1 / (1 + (D₀/D)^(2n))  or 1-H_LP
  Gaussian LPF:    H = e^(-D²/2D₀²)
  Gaussian HPF:    H = 1 - e^(-D²/2D₀²)
  Ideal LPF:       H = 1 if D≤D₀, else 0
  General HPF:     H_HP = 1 - H_LP
```

---

## CHAPTER 5 — IMAGE RESTORATION

```
╔══════════════════════════════════════════════════════════════╗
║  DEGRADATION:  G(u,v) = H(u,v)·F(u,v) + N(u,v)            ║
╚══════════════════════════════════════════════════════════════╝

NOISE PDFs:
  Gaussian:    p(z) = (1/√(2π)σ) e^(-(z-μ)²/2σ²)
  Rayleigh:    p(z) = (2(z-a)/b) e^(-(z-a)²/b)    z≥a
  Erlang:      p(z) = (a^b z^(b-1) e^(-az))/(b-1)! z≥0
  Exponential: p(z) = a·e^(-az)                     z≥0
  Uniform:     p(z) = 1/(b-a)                       a≤z≤b
  S&P:         p(Pa) at z=0 (pepper), p(Pb) at z=255 (salt)

MEAN FILTERS (window S_xy):
  Arithmetic:     f̂ = (1/mn) Σ g
  Geometric:      f̂ = (Π g)^(1/mn)
  Harmonic:       f̂ = mn / Σ(1/g)         [salt✓, pepper✗]
  Contraharmonic: f̂ = Σg^(Q+1) / Σg^Q    [Q>0→pepper; Q<0→salt]

ORDER-STATISTIC (sorted: z_(1)≤...≤z_(mn)):
  Median:     f̂ = z_(middle)               [S&P ★★★]
  Max:        f̂ = z_(mn)                   [pepper→use max]
  Min:        f̂ = z_(1)                    [salt→use min]
  Midpoint:   f̂ = (z_(1) + z_(mn))/2       [uniform/Gaussian]
  α-trimmed:  f̂ = (1/(mn-d)) Σ_trimmed    [mixed noise]

ADAPTIVE:
  Local:      f̂ = g - (σ²_η/σ²_L)(g - m_L)
  Median:     Stage A checks if median is valid; Stage B checks center pixel

DEGRADATION MODELS:
  Atmospheric: H = e^(-k(u²+v²)^(5/6))
  Motion blur: H = (T/πua)·sin(πua)·e^(-jπua)

INVERSE FILTER:
  F̂(u,v) = G(u,v)/H(u,v) = F(u,v) + N(u,v)/H(u,v)
  Problem: amplifies noise when H(u,v)≈0

NOTCH FILTERS:
  Notch reject: H_NR = Π H_k·H_{-k}
  Notch pass:   H_NP = 1 - H_NR
```

---

## PYRAMIDS & OPTICAL FLOW

```
GAUSSIAN PYRAMID:
  g_l(i) = Σ ŵ(m)·g_{l-1}(2i+m)        [REDUCE]
  Kernel: [0.05, 0.25, 0.40, 0.25, 0.05]  (standard)
  Constraints: a+2b+2c=1,  a+2c=2b

EXPAND (UPSAMPLE):
  EXPAND(g_l)(i) = 4 Σ ŵ(m)·g_l((i-m)/2)  [even (i-m) only]

LAPLACIAN PYRAMID:
  L_l = g_l - EXPAND(g_{l+1})
  Reconstruct: g_l = L_l + EXPAND(g_{l+1})

BLENDING:
  LS_l = GM_l·LA_l + (1-GM_l)·LB_l
  Then reconstruct from LS

OPTICAL FLOW (Lucas-Kanade):
  Brightness constancy: I_x·u + I_y·v + I_t = 0
  Normal equations: (A^T A)v = -A^T b
  Scale between levels: (u_{l-1}, v_{l-1}) = 2×(u_l, v_l)
```

---

# PART 2: FULLY SOLVED EXAM EXAMPLES

---

## SOLVED EXAMPLE 1: HISTOGRAM EQUALIZATION ⭐⭐⭐

**Question**: Apply histogram equalization on the following 4-bit image.

**Given data** (from exam):
- Image size: 9×10 = 90 pixels (reading from the 9×10 grid)
- 4-bit image: L = 16, gray levels 0–15

**Histogram table** (given in exam):
```
Level | Count | Level | CDF% 
  0   |   0   |   8   |  26  77%
  1   |   0   |   9   |  18  95%
  2   |   0   |  10   |   0  95%
  3   |   5   |  11   |   0  95%
  4   |  36   |  12   |   5 100%
  5   |   0   |  13   |   0 100%
  6   |   0   |  14   |   0 100%
  7   |  10   |  15   |   0 100%
```

**Step 1: Count all pixels**
MN = 5+36+10+26+18+5 = 100 pixels (total)

**Step 2: Build complete table**

| r_k | n_k | p(r_k)=n_k/100 | CDF = Σp | s_k = 15×CDF (round) |
|-----|-----|----------------|----------|----------------------|
| 0 | 0 | 0.00 | 0.00 | 0 |
| 1 | 0 | 0.00 | 0.00 | 0 |
| 2 | 0 | 0.00 | 0.00 | 0 |
| 3 | 5 | 0.05 | 0.05 | **1** (15×0.05=0.75→1) |
| 4 | 36 | 0.36 | 0.41 | **6** (15×0.41=6.15→6) |
| 5 | 0 | 0.00 | 0.41 | 6 |
| 6 | 0 | 0.00 | 0.41 | 6 |
| 7 | 10 | 0.10 | 0.51 | **8** (15×0.51=7.65→8) |
| 8 | 26 | 0.26 | 0.77 | **12** (15×0.77=11.55→12) |
| 9 | 18 | 0.18 | 0.95 | **14** (15×0.95=14.25→14) |
| 10 | 0 | 0.00 | 0.95 | 14 |
| 11 | 0 | 0.00 | 0.95 | 14 |
| 12 | 5 | 0.05 | 1.00 | **15** (15×1.0=15) |
| 13 | 0 | 0.00 | 1.00 | 15 |
| 14 | 0 | 0.00 | 1.00 | 15 |
| 15 | 0 | 0.00 | 1.00 | 15 |

**Step 3: Mapping**
```
3  → 1
4  → 6
7  → 8
8  → 12
9  → 14
12 → 15
```

**Step 4: Apply to input image**
Every pixel with value 3 → becomes 1, value 4 → becomes 6, etc.

Input image:
```
7 8 8 8 9 4 4 4 9 3       → output:
7 8 8 8 9 4 4 4 9 3       8 12 12 12 14  6  6  6 14 1
7 8 8 8 9 4 4 4 9 3       8 12 12 12 14  6  6  6 14 1
7 8 8 8 9 4 4 4 9 3       8 12 12 12 14  6  6  6 14 1
7 8 4 4 4 4 4 4 9 3       8 12 12 12 14  6  6  6 14 1
7 8 4 4 4 4 4 4 9 12      8 12  6  6  6  6  6  6 14 1
7 8 8 8 9 4 4 4 9 12      8 12  6  6  6  6  6  6 14 15
7 8 8 8 9 4 4 4 9 12      8 12 12 12 14  6  6  6 14 15
7 8 8 8 9 4 4 4 9 12      8 12 12 12 14  6  6  6 14 15
7 8 8 8 9 4 4 4 9 12      8 12 12 12 14  6  6  6 14 15
                           8 12 12 12 14  6  6  6 14 15
```

Wait — let me recorrect. Looking at the input image from the exam:
Row 1: 7 8 8 8 9 4 4 4 9 3 → 8 12 12 12 14 6 6 6 14 1

---

## SOLVED EXAMPLE 2: DFT COMPUTATION ⭐⭐⭐

**Question**: Compute DFT of f = [2, 3, 2, 2, 6, 4] (M=6)

**Formula**: F(u) = Σ[x=0→5] f(x) · e^(-j2πux/6)

**F(0)** — always the sum:
```
F(0) = 2+3+2+2+6+4 = 19
```

**F(1)**:
e^(-j2πx/6) for x=0,1,2,3,4,5:
- x=0: e^0 = 1
- x=1: e^(-jπ/3) = cos(60°)-j·sin(60°) = 0.5 - 0.866j
- x=2: e^(-j2π/3) = cos(120°)-j·sin(120°) = -0.5 - 0.866j
- x=3: e^(-jπ) = -1
- x=4: e^(-j4π/3) = cos(240°)-j·sin(240°) = -0.5 + 0.866j
- x=5: e^(-j5π/3) = cos(300°)-j·sin(300°) = 0.5 + 0.866j

```
F(1) = 2(1) + 3(0.5-0.866j) + 2(-0.5-0.866j) + 2(-1) + 6(-0.5+0.866j) + 4(0.5+0.866j)
     Real: 2 + 1.5 - 1 - 2 - 3 + 2 = -0.5
     Imag: 0 - 2.598 - 1.732 + 0 + 5.196 + 3.464 = 4.33
     F(1) = -0.5 + 4.33j
```

**F(2)**:
e^(-j4πx/6) = e^(-j2πx/3):
- x=0: 1
- x=1: e^(-j2π/3) = -0.5-0.866j
- x=2: e^(-j4π/3) = -0.5+0.866j
- x=3: e^(-j2π) = 1
- x=4: e^(-j8π/3) = e^(-j2π/3) = -0.5-0.866j  [8π/3 mod 2π = 2π/3, but e^(-j2π/3)]
- x=5: e^(-j10π/3) = e^(-j4π/3) = -0.5+0.866j

```
F(2) = 2(1) + 3(-0.5-0.866j) + 2(-0.5+0.866j) + 2(1) + 6(-0.5-0.866j) + 4(-0.5+0.866j)
     Real: 2 - 1.5 - 1 + 2 - 3 - 2 = -3.5
     Imag: 0 - 2.598 + 1.732 + 0 - 5.196 + 3.464 = -2.598
     F(2) = -3.5 - 2.598j
```

**F(3)** — alternating signs:
e^(-j6πx/6) = e^(-jπx) = (-1)^x:
```
F(3) = 2(1) + 3(-1) + 2(1) + 2(-1) + 6(1) + 4(-1)
     = 2 - 3 + 2 - 2 + 6 - 4 = 1
     F(3) = 1 (real, no imaginary)
```

**F(4) and F(5)**: conjugates of F(2) and F(1) (conjugate symmetry for real f):
```
F(4) = F*(2) = -3.5 + 2.598j
F(5) = F*(1) = -0.5 - 4.33j
```

**Result**: F = [19, -0.5+4.33j, -3.5-2.598j, 1, -3.5+2.598j, -0.5-4.33j]

**Verification**: F(0)=19=sum of f ✓; F(3) and F(M-k)=F*(k) ✓

---

## SOLVED EXAMPLE 3: IDFT COMPUTATION ⭐⭐⭐

**Question**: F(w) = [6, -1-i, 0, -1+i] is FFT of [1,2,2,1]. Compute IDFT.

**Formula**: f(x) = (1/4) Σ[u=0→3] F(u) · e^(j2πux/4)

At u=0: e^0=1; u=1: e^(jπx/2); u=2: e^(jπx); u=3: e^(j3πx/2)

**f(0)**:
```
f(0) = (1/4)[6·1 + (-1-i)·1 + 0·1 + (-1+i)·1]
     = (1/4)[6 - 1 - i + 0 - 1 + i]
     = (1/4)[4] = 1 ✓
```

**f(1)**:
Phases: e^(jπ/2)=j, e^(jπ)=-1, e^(j3π/2)=-j
```
f(1) = (1/4)[6·1 + (-1-i)·j + 0·(-1) + (-1+i)·(-j)]
     = (1/4)[6 + (-j-i²) + 0 + (j-i²·(-1))]     [i²=-1]
     Wait, carefully: (-1-i)(j) = -j - i·j = -j - i²·1... 
```

Let me use θ notation properly. With j = √(-1):
```
(-1-j)(j) = -j - j² = -j + 1 = 1 - j
(-1+j)(-j) = j - j² = j + 1 = 1 + j

f(1) = (1/4)[6 + (1-j) + 0 + (1+j)]
     = (1/4)[6 + 1 - j + 1 + j]
     = (1/4)[8] = 2 ✓
```

**f(2)**:
Phases: e^(jπ)=-1, e^(j2π)=1, e^(j3π)=-1
```
f(2) = (1/4)[6·1 + (-1-j)·(-1) + 0·1 + (-1+j)·(-1)]
     = (1/4)[6 + 1+j + 0 + 1-j]
     = (1/4)[8] = 2 ✓
```

**f(3)**:
Phases: e^(j3π/2)=-j, e^(j3π)=-1, e^(j9π/2)=j (since 9π/2 mod 2π = π/2, e^(jπ/2)=j)
```
f(3) = (1/4)[6·1 + (-1-j)·(-j) + 0·(-1) + (-1+j)·(j)]
     (-1-j)(-j) = j + j² = j - 1 = -1 + j
     (-1+j)(j)  = -j + j² = -j - 1 = -1 - j

f(3) = (1/4)[6 + (-1+j) + 0 + (-1-j)]
     = (1/4)[6 - 1 + j - 1 - j]
     = (1/4)[4] = 1 ✓
```

**Result**: f = [1, 2, 2, 1] ✓ (matches given)

---

## SOLVED EXAMPLE 4: 1D CONVOLUTION ⭐⭐⭐

**Question**: Convolve [2,3,5,6,7,8,9] with [9,0,4]

**Method**: Standard convolution. Result length = 7+3-1 = 9.

Let f = [2,3,5,6,7,8,9] (length 7) and h = [9,0,4] (length 3)
Result: c[n] = Σ_k f[k]·h[n-k]

```
c[0] = f[0]·h[0] = 2×9 = 18
c[1] = f[0]·h[1] + f[1]·h[0] = 2×0 + 3×9 = 0+27 = 27
c[2] = f[0]·h[2] + f[1]·h[1] + f[2]·h[0] = 2×4+3×0+5×9 = 8+0+45 = 53
c[3] = f[1]·h[2] + f[2]·h[1] + f[3]·h[0] = 3×4+5×0+6×9 = 12+0+54 = 66
c[4] = f[2]·h[2] + f[3]·h[1] + f[4]·h[0] = 5×4+6×0+7×9 = 20+0+63 = 83
c[5] = f[3]·h[2] + f[4]·h[1] + f[5]·h[0] = 6×4+7×0+8×9 = 24+0+72 = 96
c[6] = f[4]·h[2] + f[5]·h[1] + f[6]·h[0] = 7×4+8×0+9×9 = 28+0+81 = 109
c[7] = f[5]·h[2] + f[6]·h[1] = 8×4+9×0 = 32
c[8] = f[6]·h[2] = 9×4 = 36
```

**Result**: [18, 27, 53, 66, 83, 96, 109, 32, 36]

---

## SOLVED EXAMPLE 5: BUTTERWORTH FILTER CONSTRUCTION ⭐⭐⭐

**Question**: Create 9×9 Butterworth LPF, order n=4, cutoff D₀=3.

**Formula**: H(u,v) = 1 / (1 + (D(u,v)/D₀)^(2n)) = 1/(1 + (D/3)^8)

Grid coordinates: u,v ∈ {-4,-3,-2,-1,0,1,2,3,4}

**Key distances and H values**:

| (u,v) | D = √(u²+v²) | (D/3)^8 | H(u,v) |
|--------|--------------|---------|---------|
| (0,0) | 0 | 0 | **1.000** |
| (±1,0),(0,±1) | 1.000 | (1/3)^8 = 1/6561 ≈ 0.000152 | **0.9998** |
| (±1,±1) | √2=1.414 | (0.471)^8 ≈ 0.00184 | **0.998** |
| (±2,0),(0,±2) | 2.000 | (2/3)^8 = 256/6561 ≈ 0.039 | **0.963** |
| (±2,±1),(±1,±2) | √5=2.236 | (0.745)^8 ≈ 0.0564 | **0.947** |
| (±2,±2) | √8=2.828 | (0.943)^8 ≈ 0.636 | **0.611** |
| (±3,0),(0,±3) | 3.000 | 1^8 = 1 | **0.500** ← cutoff |
| (±3,±1),(±1,±3) | √10=3.162 | (1.054)^8 ≈ 1.52 | **0.397** |
| (±3,±2),(±2,±3) | √13=3.606 | (1.202)^8 ≈ 4.30 | **0.189** |
| (±3,±3) | √18=4.243 | (1.414)^8 = (√2)^8 = 16 | **0.059** |
| (±4,0),(0,±4) | 4.000 | (4/3)^8 ≈ 9.99 | **0.091** |
| (±4,±1),(±1,±4) | √17=4.123 | (1.374)^8 ≈ 12.6 | **0.073** |
| (±4,±2),(±2,±4) | √20=4.472 | (1.491)^8 ≈ 24.7 | **0.039** |
| (±4,±3),(±3,±4) | √25=5.000 | (5/3)^8 ≈ 62.3 | **0.016** |
| (±4,±4) | √32=5.657 | (1.886)^8 ≈ 200 | **0.005** |

**Complete 9×9 grid** (symmetric, only need to compute 1/8 of it):
```
     -4     -3     -2     -1      0     +1     +2     +3     +4
-4 [0.005  0.016  0.039  0.073  0.091  0.073  0.039  0.016  0.005]
-3 [0.016  0.059  0.189  0.397  0.500  0.397  0.189  0.059  0.016]
-2 [0.039  0.189  0.611  0.947  0.963  0.947  0.611  0.189  0.039]
-1 [0.073  0.397  0.947  0.998  0.9998 0.998  0.947  0.397  0.073]
 0 [0.091  0.500  0.963  0.9998 1.000  0.9998 0.963  0.500  0.091]
+1 [0.073  0.397  0.947  0.998  0.9998 0.998  0.947  0.397  0.073]
+2 [0.039  0.189  0.611  0.947  0.963  0.947  0.611  0.189  0.039]
+3 [0.016  0.059  0.189  0.397  0.500  0.397  0.189  0.059  0.016]
+4 [0.005  0.016  0.039  0.073  0.091  0.073  0.039  0.016  0.005]
```

**7×7 version** (n=2, D₀=3): H = 1/(1+(D/3)^4)
Use same distances but exponent 4 instead of 8:
- (0,0): D=0 → H=1
- (3,0): D=3 → (3/3)^4=1 → H=0.5
- (3,3): D=4.243 → (4.243/3)^4=(1.414)^4=4 → H=1/5=0.2
- (1,0): D=1 → (1/3)^4=0.012 → H=0.988

---

## SOLVED EXAMPLE 6: MEDIAN FILTER 3×3 ⭐⭐⭐

**Question**: Apply 3×3 median filter to interior of:
```
 3  4  4  3  5
 2  4  4  3  5
 2  5  9  0  5
 3 44  8  3  4
 5  6  7  9  3
```

**Interior positions** (skip boundary row/column):

**Position (2,2)** — currently 4:
Window (3×3 centered):
```
 3  4  4
 4  4  3    → sort: [0,3,3,4,4,4,4,5,9]
 5  9  0         → median = 4 (position 5) ✓... wait
```
Actually neighborhood of (row=2,col=2) in 1-indexed:
```
(1,1)(1,2)(1,3) = 4, 4, 3
(2,1)(2,2)(2,3) = 4, 4, 3  → [3,3,4,4,4,4,5,9,0]
(3,1)(3,2)(3,3) = 5, 9, 0
```
Sorted: [0,3,3,4,4,4,4,5,9] → 5th value = **4**

**Position (2,3)** — currently 4:
Neighbors: rows 1-3, cols 2-4:
```
4,4,3
4,4,3  → [0,3,3,4,4,4,4,5,9]
9,0,5
```
Sorted: [0,3,3,4,4,4,4,5,9] → 5th = **4**

**Position (2,4)** — currently 3:
Neighbors: rows 1-3, cols 3-5:
```
4,3,5
4,3,5  → [0,3,3,4,4,5,5,5,9]
0,5,5    (actually: 4,3,5 / 4,3,5 / 0,5,5)
```
Wait: row=2,col=4 neighborhood:
```
(1,3)(1,4)(1,5) = 4,3,5
(2,3)(2,4)(2,5) = 4,3,5
(3,3)(3,4)(3,5) = 9,0,5
```
Sorted: [0,3,3,4,4,5,5,5,9] → 5th = **4**

**Position (3,2)** — currently 5:
```
(2,1)(2,2)(2,3) = 4,4,3
(3,1)(3,2)(3,3) = 5,9,0
(4,1)(4,2)(4,3) = 44,8,3
```
Wait: 2,4,4,3, — let me use 0-indexed: row 2 (0-indexed), col 1:
Row1: 2,5,9 → wait, the image in 0-indexed:
```
Row0: 3  4  4  3  5
Row1: 2  4  4  3  5
Row2: 2  5  9  0  5
Row3: 3 44  8  3  4
Row4: 5  6  7  9  3
```
Interior = rows 1-3, cols 1-3.

**Position (row=1,col=1)** — value 4:
3×3 neighborhood:
```
Row0,Cols0-2: 3, 4, 4
Row1,Cols0-2: 2, 4, 4
Row2,Cols0-2: 2, 5, 9
```
Values: [3,4,4,2,4,4,2,5,9] → sorted: [2,2,3,4,4,4,4,5,9] → median(5th) = **4**

**Position (row=1,col=2)** — value 4:
```
Row0,Cols1-3: 4, 4, 3
Row1,Cols1-3: 4, 4, 3
Row2,Cols1-3: 5, 9, 0
```
Values: [4,4,3,4,4,3,5,9,0] → sorted: [0,3,3,4,4,4,4,5,9] → median = **4**

**Position (row=1,col=3)** — value 3:
```
Row0,Cols2-4: 4, 3, 5
Row1,Cols2-4: 4, 3, 5
Row2,Cols2-4: 9, 0, 5
```
Values: [4,3,5,4,3,5,9,0,5] → sorted: [0,3,3,4,4,5,5,5,9] → median = **4**

**Position (row=2,col=1)** — value 5:
```
Row1,Cols0-2: 2, 4, 4
Row2,Cols0-2: 2, 5, 9
Row3,Cols0-2: 3,44, 8
```
Values: [2,4,4,2,5,9,3,44,8] → sorted: [2,2,3,4,4,5,8,9,44] → median = **4**

**Position (row=2,col=2)** — value 9:
```
Row1,Cols1-3: 4, 4, 3
Row2,Cols1-3: 5, 9, 0
Row3,Cols1-3: 44, 8, 3
```
Values: [4,4,3,5,9,0,44,8,3] → sorted: [0,3,3,4,4,5,8,9,44] → median = **4**

**Position (row=2,col=3)** — value 0:
```
Row1,Cols2-4: 4, 3, 5
Row2,Cols2-4: 9, 0, 5
Row3,Cols2-4: 8, 3, 4
```
Values: [4,3,5,9,0,5,8,3,4] → sorted: [0,3,3,4,4,5,5,8,9] → median = **4**

**Position (row=3,col=1)** — value 44:
```
Row2,Cols0-2: 2, 5, 9
Row3,Cols0-2: 3,44, 8
Row4,Cols0-2: 5, 6, 7
```
Values: [2,5,9,3,44,8,5,6,7] → sorted: [2,3,5,5,6,7,8,9,44] → median = **6**

**Position (row=3,col=2)** — value 8:
```
Row2,Cols1-3: 5, 9, 0
Row3,Cols1-3: 44, 8, 3
Row4,Cols1-3: 6, 7, 9
```
Values: [5,9,0,44,8,3,6,7,9] → sorted: [0,3,5,6,7,8,9,9,44] → median = **7**

**Position (row=3,col=3)** — value 3:
```
Row2,Cols2-4: 9, 0, 5
Row3,Cols2-4: 8, 3, 4
Row4,Cols2-4: 7, 9, 3
```
Values: [9,0,5,8,3,4,7,9,3] → sorted: [0,3,3,4,5,7,8,9,9] → median = **5**

**Final output image** (boundary unchanged):
```
 3  4  4  3  5
 2  4  4  4  5
 2  4  4  4  5
 3  6  7  5  4
 5  6  7  9  3
```

The value 44 → replaced by 6, value 9 → replaced by 4. Noise removed! ✓

---

## SOLVED EXAMPLE 7: 5×5 GAUSSIAN FILTER (σ=0.40) ⭐⭐⭐

**Formula**: h(x,y) = (1/2πσ²) × e^(-(x²+y²)/2σ²) with σ=0.40, σ²=0.16

For each (x,y) with x,y ∈ {-2,-1,0,1,2}, compute e^(-(x²+y²)/0.32):

**Distances**:
| x²+y² | Positions | e^(-(x²+y²)/0.32) |
|--------|-----------|-------------------|
| 0 | (0,0) | e^0 = 1.0000 |
| 1 | (±1,0),(0,±1) | e^(-3.125) = 0.0439 |
| 2 | (±1,±1) | e^(-6.25) = 0.00193 |
| 4 | (±2,0),(0,±2) | e^(-12.5) = 3.73×10⁻⁶ |
| 5 | (±2,±1),(±1,±2) | e^(-15.625) ≈ 0 |
| 8 | (±2,±2) | e^(-25) ≈ 0 |

**Unnormalized kernel**:
```
[  0      0      3.73e-6  0      0    ]
[  0      0.00193  0.0439  0.00193  0  ]
[3.73e-6  0.0439  1.0000  0.0439  3.73e-6]
[  0      0.00193  0.0439  0.00193  0  ]
[  0      0      3.73e-6  0      0    ]
```

**Sum** ≈ 1 + 4×0.0439 + 4×0.00193 + 4×3.73e-6 + ...
= 1 + 0.1756 + 0.00772 + ~0 ≈ 1.183

**Normalized** (divide by 1.183):
- Center: 1/1.183 ≈ 0.845
- (±1,0) etc: 0.0439/1.183 ≈ 0.037
- (±1,±1): 0.00193/1.183 ≈ 0.0016
- Corners: ≈ 0

**Integer equivalent** (multiply by ~255 and round):
```
[0  0  0  0  0]
[0  0  9  0  0]       (≈ 0.037×255 ≈ 9)
[0  9 215  9  0]       (center ≈ 0.845×255 ≈ 215)
[0  0  9  0  0]
[0  0  0  0  0]
```
Sum ≈ 215 + 4×9 = 251 (divide output by 251)

More precisely — the Gaussian with σ=0.4 is EXTREMELY narrow. Almost all weight at center.

**Practical integer approximation** accepted in exams:
```
[0  0   0   0  0]
[0  0   9   0  0]
[0  9  215  9  0]
[0  0   9   0  0]
[0  0   0   0  0]    ÷ 242
```

---

## SOLVED EXAMPLE 8: DERIVATIVES (1st and 2nd) ⭐⭐⭐

**Question**: Take derivative and double derivative of:
`[45, 47, 47, 48, 97, 48, 48, 48, 198, 27]`

**1st derivative** (forward difference: f(x+1) - f(x)):
```
47-45  47-47  48-47  97-48  48-97  48-48  48-48  198-48  27-198
  2      0      1     49    -49      0      0      150    -171
```
→ 1st deriv = [2, 0, 1, 49, -49, 0, 0, 150, -171]

**2nd derivative** (Laplacian 1D: f(x+1)-2f(x)+f(x-1)):
Apply to original (drop boundary — need left AND right neighbor):
```
f(1): 47-2(47)+45 = 47-94+45 = -2
f(2): 48-2(47)+47 = 48-94+47 = 1
f(3): 97-2(48)+47 = 97-96+47 = 48
f(4): 48-2(97)+48 = 48-194+48 = -98
f(5): 48-2(48)+97 = 48-96+97 = 49
f(6): 48-2(48)+48 = 0
f(7): 198-2(48)+48 = 198-96+48 = 150
f(8): 27-2(198)+48 = 27-396+48 = -321
```
→ 2nd deriv = [-2, 1, 48, -98, 49, 0, 150, -321]

**Observations**:
- At edge position 4 (value 97): 1st deriv has large spike (+49), 2nd deriv has zero crossing (-98 → +49)
- At edge position 9 (value 198): 1st deriv +150, 2nd deriv has large spike (-321)
- 1st derivative: **large at edge, zero in flat regions**
- 2nd derivative: **zero crossing AT edge, large positive and negative around it**

---

## SOLVED EXAMPLE 9: OPTICAL FLOW SCALING ⭐⭐⭐

**Question**: At 1/2-scale image, optical flow vectors are:
```
(-1,2)  (0,1)  (2,1)
(2,0)   (1,2)  (-1,1)
(2,0)   (1,1)  (1,0)
```
How to use as initial guess for FULL SCALE level?

**Step 1: Multiply all vectors by 2** (scale by image scale factor):
```
(-2,4)  (0,2)  (4,2)
(4,0)   (2,4)  (-2,2)
(4,0)   (2,2)  (2,0)
```

**Step 2: Expand the flow field** from 3×3 to 6×6 (or appropriate full-scale size)
Use bilinear interpolation to estimate flow at pixels not covered.

**Why multiply by 2?**
At half-scale, each pixel covers 2×2 area at full scale. Motion of 1 pixel at half-scale = 2 pixels at full scale. Therefore (u,v) at level l → (2u, 2v) at level l-1.

**Step 3: Use as initial warp**
Warp second frame I₂ by the estimated flow.
Then compute residual flow between I₁ and warped I₂.
The residual should be small (< 1-2 pixels) → apply Lucas-Kanade again.
Final flow = initial + residual.

---

## SOLVED EXAMPLE 10: GAUSSIAN VARIANCE ESTIMATION ⭐⭐

**Question**: 3×3 smoothing mask generated by 2D Gaussian scaled to max=255:
```
[198  225  198]
[225  255  225]
[198  225  198]
```
What is σ²?

**Method**: Use h(x,y) = A·e^(-(x²+y²)/2σ²)

From center (x=0,y=0): h(0,0) = A = 255 (maximum)
From (x=1,y=0) or (x=0,y=1): h(1,0) = 225

**Set up equation**:
```
225 = 255 × e^(-1/2σ²)
225/255 = e^(-1/2σ²)
0.8824 = e^(-1/2σ²)
ln(0.8824) = -1/2σ²
-0.1252 = -1/2σ²
2σ² = 1/0.1252 = 7.987
σ² = 3.994 ≈ 4.0
σ = 2.0
```

**Verify with corner** (x=1,y=1): h(1,1) = 255×e^(-2/2×4) = 255×e^(-0.25) = 255×0.779 = 198.6 ≈ **198** ✓

**Answer**: σ² ≈ 4 (σ = 2)

---

## PART 3: QUICK-FIRE ANSWER BANK

| Question | Answer |
|----------|--------|
| g(x,y) = T[f(x,y)] meaning? | f=input, g=output, T=operator on neighborhood |
| Why +1 in s=c·log(1+r)? | Prevents log(0)=-∞; maps r=0 to s=0 |
| γ<1 does what? | Brightens (expands dark, compresses bright) |
| γ>1 does what? | Darkens (expands bright, compresses dark) |
| Gamma correction formula? | s = r^(1/γ_display) |
| Histogram equalization formula? | s_k = (L-1) × CDF(r_k) |
| F(0,0) = ? | MN × average intensity |
| Conjugate symmetry means? | F*(u,v)=F(-u,-v), so magnitude is symmetric |
| How to center DFT? | Multiply f(x,y) by (-1)^(x+y) before FFT |
| Convolution theorem? | f★h ↔ F·H (space conv = freq multiply) |
| Why zero pad? | Prevent circular/wraparound convolution |
| Zero pad rule? | P≥2M, Q≥2N |
| Butterworth at D=D₀? | H=0.5 always (regardless of n) |
| Higher order n → ? | Sharper cutoff, more ringing |
| Degradation model? | G(u,v) = H(u,v)F(u,v) + N(u,v) |
| Best filter for S&P? | Median |
| Best filter for Gaussian noise? | Arithmetic mean or Gaussian |
| Q>0 in contraharmonic? | Removes pepper (dark) noise |
| Q<0 in contraharmonic? | Removes salt (white) noise |
| Adaptive filter at edge? | σ²_L >> σ²_η → no smoothing, preserve edge |
| Pyramid total storage? | 4/3 × original image size |
| Pyramid reduce formula? | g_l(i) = Σ ŵ(m)·g_{l-1}(2i+m) |
| Pyramid expand: multiply by? | 4 (to compensate for inserted zeros) |
| Laplacian pyramid stores? | L_l = g_l - EXPAND(g_{l+1}) (detail/difference) |
| Optical flow scale between levels? | Multiply by 2 per level |
| Canny steps? | Smooth→Gradient→NMS→Double threshold→Hysteresis |
| 3 properties of ideal edge detector? | Good detection, localization, single response |
| Periodic noise removal? | Notch reject filter in frequency domain |
| Inverse filter problem? | Noise amplification when H(u,v)≈0 |
| Atmospheric turbulence model? | H = e^(-k(u²+v²)^(5/6)) |
| Motion blur model? | H = (T/πua)·sin(πua)·e^(-jπua) |
| LoG vs DoG? | LoG = exact second Gaussian derivative; DoG≈LoG, σ₂/σ₁≈1.6 |
| Hybrid images concept? | HPF(A) + LPF(B); see A up close, see B from distance |
| Nyquist theorem? | f_s ≥ 2 × f_max |
| What causes aliasing? | Sampling below Nyquist rate |
| Anti-aliasing for pyramids? | Gaussian pre-filter BEFORE subsampling |
| Gaussian kernel constraint 1? | a + 2b + 2c = 1 (sum to 1) |
| Gaussian kernel constraint 2? | a + 2c = 2b (equal contribution) |
| Standard Gaussian kernel (a=0.4)? | [0.05, 0.25, 0.40, 0.25, 0.05] |
