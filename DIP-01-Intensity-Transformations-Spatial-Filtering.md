# DIP Chapter 3: Intensity Transformations & Spatial Filtering
## Complete Study Notes — Gonzalez & Woods

---

## 1. THE FUNDAMENTAL FRAMEWORK

### The Core Equation
```
g(x, y) = T[f(x, y)]
```
- `f(x, y)` = input image
- `g(x, y)` = output (processed) image
- `T` = operator defined over a neighborhood of point (x, y)
- x, y = spatial coordinates (pixel location)

### Two Principal Categories of Spatial Processing
1. **Intensity Transformations** — operate on individual pixels (neighborhood of size 1×1)
   - Also called: gray-level transformations, point processing, mapping functions
   - Form: `s = T(r)` where r = input intensity, s = output intensity
2. **Spatial Filtering** — operate on neighborhoods (e.g., 3×3, 5×5 windows)

### Why Spatial Domain vs. Frequency Domain?
- **Spatial domain**: Direct pixel manipulation — simpler for many operations
- **Frequency domain** (Ch. 4): Transform image first, process, then transform back
- Some tasks are easier in one domain than the other

### Point Processing vs. Neighborhood Processing
- **Point processing**: output depends only on that pixel's value → intensity transformations
- **Neighborhood processing**: output depends on pixel AND its neighbors → spatial filtering
- The neighborhood is typically rectangular, centered on (x₀, y₀), much smaller than the image

---

## 2. INTENSITY TRANSFORMATION FUNCTIONS

### 2.1 Three Basic Types (Figure 3.3)
1. **Linear**: negative and identity transformations
2. **Logarithmic**: log and inverse-log (exponential)
3. **Power-law**: nth power and nth root

### 2.2 Image Negative
```
s = (L - 1) - r          [Eq. 3-3]
```
- L = number of intensity levels (256 for 8-bit images)
- For 8-bit: `s = 255 - r`
- Reverses black↔white: dark areas become light, light become dark
- **Use case**: enhancing white/gray detail embedded in dark regions (e.g., mammograms)
- Equivalent of photographic negative

**Example**: pixel value 50 → 255 - 50 = 205 (dark becomes light)

### 2.3 Log Transformation
```
s = c · log(1 + r)          [Eq. 3-4]
```
- c = constant (scales output range)
- r ≥ 0 always (since log(0) is undefined — the +1 handles r=0)
- **The "1" significance**: ensures log(0+1) = 0, so zero input gives zero output (prevents -∞)

**Effect**:
- Maps narrow range of LOW input values → WIDE range of output values
- Maps wide range of HIGH input values → narrow range of output values
- **Expands dark pixels, compresses bright pixels**
- Opposite: inverse log (exponential) expands bright, compresses dark

**Critical use**: displaying Fourier spectrum (values can range from 0 to 10⁶ — log brings it to displayable range)
- Without log: only the DC term (white dot) is visible
- With log: full spectrum detail becomes visible

**Example**: if r ranges 0 to 1.5×10⁶, applying log(1+r) reduces range to 0–6.2

### 2.4 Power-Law (Gamma) Transformation ⭐
```
s = c · r^γ          [Eq. 3-5]
```
- c and γ are positive constants
- When c = γ = 1: identity transformation (no change)

**Effect based on γ**:
| γ value | Effect | Use |
|---------|--------|-----|
| γ < 1 (e.g., 0.4) | Maps dark → wider range (brightens) | Dark image enhancement |
| γ = 1 | Identity (no change) | — |
| γ > 1 (e.g., 3.0) | Maps bright → wider range (darkens) | Washed-out image enhancement |

**Remember**:
- γ < 1: curve bows UPWARD → brightening
- γ > 1: curve bows DOWNWARD → darkening

### 2.5 Gamma Correction ⭐⭐
**The problem**: CRT monitors (and many displays) have power-law response with γ ≈ 2.5
- If you send linear pixel values to a γ=2.5 display → output appears DARKER than intended

**Gamma correction solution**:
- Pre-process image with γ = 1/2.5 = 0.4 BEFORE sending to display
- Display then applies its γ=2.5, result: 0.4 × 2.5 = 1.0 (linear)
- Formula: `s = r^(1/γ_display)` = `r^(1/2.5)` = `r^0.4`

**Exam answer for gamma correction**:
> Gamma correction is the process of applying a power-law transformation with γ = 1/γ_device to an image before it is displayed on a device with power-law response γ_device. This compensates for the non-linear response of display devices (monitors, printers, cameras) to produce a faithful/accurate display of the original image.

**Examples**:
- Camera sensors: capture with γ ≈ 1/2.2 (pre-correction)
- sRGB standard: uses γ ≈ 2.2
- MRI images: predominantly dark → use γ = 0.4 or 0.3 to enhance detail

### 2.6 Piecewise Linear Transformation Functions
User-defined segments — arbitrary complexity possible.

#### Contrast Stretching
- Expands the range of intensity levels in an image
- Low contrast → poor illumination, limited sensor dynamic range
- Set: (r₁, s₁) = (r_min, 0) and (r₂, s₂) = (r_max, L-1)
- Stretches intensities linearly to full range [0, L-1]
- If r₁=s₁ and r₂=s₂: no change (linear/identity)
- If r₁=r₂, s₁=0, s₂=L-1: thresholding function → binary image

#### Intensity-Level Slicing (Highlighting a Range)
Two approaches:
1. **Binary approach**: Set range [A,B] to white (L-1), all else to black (0) → binary image
2. **Preserve approach**: Brighten/darken range [A,B], leave others unchanged

**Uses**: enhancing blood vessels in angiograms, satellite imagery features

#### Bit-Plane Slicing
- 8-bit pixel = 8 binary planes (bit 8 = most significant, bit 1 = least significant)
- Higher-order planes (7, 8) contain visually significant data
- Lower-order planes contain subtle detail

**Reconstruction**: multiply bit plane n by 2^(n-1), sum all planes
- Using only planes 8 and 7: pixel = 128×p₈ + 64×p₇
- This requires 50% less storage than storing all 8 planes

**Use**: image compression — can often discard lower 4 planes with acceptable quality

---

## 3. HISTOGRAM PROCESSING

### 3.1 Histogram Definitions

**Unnormalized histogram** [Eq. 3-6]:
```
h(r_k) = n_k    for k = 0, 1, 2, ..., L-1
```
- n_k = number of pixels with intensity r_k

**Normalized histogram (≈ PDF)** [Eq. 3-7]:
```
p(r_k) = h(r_k) / MN = n_k / MN
```
- M, N = image dimensions (M rows, N columns)
- MN = total pixel count
- Sum of all p(r_k) = 1

### 3.2 Histogram Shape vs. Image Appearance (Figure 3.16)
| Image type | Histogram characteristic |
|-----------|--------------------------|
| Dark image | Concentrated at low end (left) |
| Light image | Concentrated at high end (right) |
| Low contrast | Narrow, bunched together (middle) |
| High contrast | Spread across full range |

### 3.3 Histogram Equalization ⭐⭐⭐ (MOST IMPORTANT)

**Goal**: Transform image so output histogram is approximately uniform → maximum contrast

**Continuous formulation** [Eq. 3-11]:
```
s = T(r) = (L-1) ∫₀ʳ p_r(w) dw = (L-1) × CDF(r)
```
This always yields a uniform output PDF — regardless of input PDF shape.

**Discrete formulation** [Eq. 3-15]:
```
s_k = T(r_k) = (L-1) × Σ[j=0 to k] p_r(r_j)    k = 0, 1, 2, ..., L-1
```
Or equivalently:
```
s_k = (L-1) × Σ[j=0 to k] (n_j / MN)
```
= (L-1) × CDF(r_k)

**Step-by-step procedure**:
1. Count n_k for each gray level k
2. Compute normalized histogram: p(r_k) = n_k / MN
3. Compute CDF: CDF(r_k) = Σ[j=0 to k] p(r_j)   ← running sum
4. Multiply: s_k = round[(L-1) × CDF(r_k)]
5. Replace each pixel with its new mapped value

**Properties of histogram equalization**:
- T(r) is monotonically increasing (preserves order of intensities)
- Output intensity always in [0, L-1]
- Produces approximately uniform histogram (exactly uniform for continuous, approximately for discrete due to rounding)
- Fully automatic — no parameters needed

### 3.4 Worked Histogram Equalization Example ⭐⭐⭐

**Given**: 4-bit image (L=16) from practice exam with histogram data:

From the exam histogram table:
| Level (r_k) | Count (n_k) | Cumulative count | CDF | s_k = 15 × CDF (rounded) |
|-------------|-------------|-----------------|-----|--------------------------|
| 3 | 5 | 5 | 5/100 = 0.05 | 1 |
| 4 | 36 | 41 | 41/100 = 0.41 | 6 |
| 7 | 10 | 51 | 51/100 = 0.51 | 8 |
| 8 | 26 | 77 | 77/100 = 0.77 | 12 |
| 9 | 18 | 95 | 95/100 = 0.95 | 14 |
| 12 | 5 | 100 | 100/100 = 1.00 | 15 |

(Levels 0,1,2,5,6,10,11,13,14,15 have count = 0)

**Rule**: Every pixel with value r_k in input gets value s_k in output.

**For the exam image** (MN = 9×10 = 90 pixels, 4-bit so L=16):
- Pixel value 3 → maps to s = round(15 × 5/90) = round(0.833) = 1
- Pixel value 4 → maps to s = round(15 × 41/90) = round(6.83) = 7
- Pixel value 7 → maps to s = round(15 × 51/90) = round(8.5) = 9
- Pixel value 8 → maps to s = round(15 × 77/90) = round(12.83) = 13
- Pixel value 9 → maps to s = round(15 × 95/90) = round(15.83) = 15 (clamped)
- Pixel value 12 → maps to s = round(15 × 100/90) = 15

Apply mappings to fill output image grid.

### 3.5 Histogram Matching (Specification)
When you want a specific output histogram shape (not necessarily uniform):

**Procedure**:
1. Compute histogram equalization of input image: s = T(r)
2. Compute histogram equalization of target/specified histogram: v = G(z)
3. Find mapping: z = G⁻¹(s) — find z such that G(z) ≈ s

**Use case**: matching the look of one image to another (e.g., day/night photos)

---

## 4. SPATIAL FILTERING

### 4.1 Correlation vs. Convolution

**Correlation** (sliding the filter without flipping):
```
g(x,y) = Σ_s Σ_t w(s,t) · f(x+s, y+t)
```

**Convolution** (filter is rotated 180° first):
```
g(x,y) = Σ_s Σ_t w(s,t) · f(x-s, y-t)
```
Or equivalently, flip the filter kernel 180° then slide it.

**Key fact**: For SYMMETRIC filters (most filters used in practice), correlation = convolution.

**Which to use**: 
- Convolution has nice mathematical properties (associativity, commutativity)
- For edge detection, distinction matters
- NumPy `np.convolve` does true convolution (flips kernel)

### 4.2 Boundary Handling
When filter extends beyond image border:
1. **Zero padding**: fill outside with zeros (most common)
2. **Replicate**: repeat border pixel values
3. **Reflect**: mirror the image at borders
4. **Wrap**: treat image as periodic

**Exam question**: "pad row/column on all four sides by repeating boundary values and average on corners" → replicate padding

### 4.3 Filter Size and Effect
- Larger filter = more neighbors considered = more smoothing/blurring
- 3×3, 5×5, 7×7 are common sizes
- Filter size should DOUBLE for each ½ reduction in scale (for pyramids)

---

## 5. SMOOTHING (LOW-PASS) FILTERS

### 5.1 Box/Averaging Filter
Replaces each pixel with the average of its neighborhood.

**3×3 averaging filter**:
```
       [1 1 1]
1/9 ×  [1 1 1]
       [1 1 1]
```

**5×5 averaging filter**:
```
        [1 1 1 1 1]
        [1 1 1 1 1]
1/25 ×  [1 1 1 1 1]
        [1 1 1 1 1]
        [1 1 1 1 1]
```
- Simple, fast
- Reduces noise but BLURS edges significantly
- Larger mask = more blurring

**Exam application**: Given 16×16 image with boundary padding, apply 3×3 average filter.
- For each interior pixel, compute: (sum of 9 neighbors including center) / 9
- After padding, ALL pixels can be processed (no boundary issues)

### 5.2 Gaussian Filter ⭐⭐
More sophisticated smoothing — center pixel has highest weight, decreasing with distance.

**Continuous 2D Gaussian**:
```
h(x,y) = (1 / 2πσ²) × e^(-(x²+y²) / 2σ²)
```
- σ = standard deviation (controls spread/blur amount)
- Larger σ = more blurring

**Key property**: Gaussian is SEPARABLE:
```
h(x,y) = h(x) × h(y)
```
- Can apply 1D filter in x direction, then 1D filter in y direction
- Reduces computation from O(k²) to O(2k) per pixel

**Integer approximation** (multiply by constant, round):

**For σ = 1 (3×3)**:
```
       [1 2 1]
1/16 × [2 4 2]
       [1 2 1]
```
Sum = 16. Center has weight 4/16 = 0.25.

**For σ = 0.40 (5×5)** — exam question answer:
Compute h(x,y) = e^(-(x²+y²)/(2×0.16)) for x,y ∈ {-2,-1,0,1,2}

Key values (unnormalized):
- Center (0,0): e^0 = 1.000
- (±1,0) or (0,±1): e^(-1/0.32) = e^(-3.125) ≈ 0.044
- (±1,±1): e^(-2/0.32) = e^(-6.25) ≈ 0.0019
- (±2,0): e^(-4/0.32) = e^(-12.5) ≈ 0.0000037 ≈ 0

With σ=0.4, the Gaussian is VERY narrow — almost all weight at center.
Approximate integer mask (scaled to max=1, then multiply by 255):
```
[0  0  0  0  0]
[0  0  1  0  0]
[0  1  4  1  0]
[0  0  1  0  0]
[0  0  0  0  0]
```
(nearly all weight at center and immediate neighbors)

**For σ = 1.4 (5×5)** — standard approximation:
```
        [2  4  5  4  2]
        [4  9  12 9  4]
1/159 × [5  12 15 12 5]
        [4  9  12 9  4]
        [2  4  5  4  2]
```

**For σ = 2 (5×5)**:
Values are more spread. DoG exam question:
- σ=2 Gaussian: [-1, -1, 0, -1, -1] (1D, integer, symmetric) — actually values closer to [1 4 6 4 1]
- Note: for DoG, subtract two Gaussians, result has negative values

### 5.3 Gaussian Variance Estimation from a Mask
**Exam question**: Given 3×3 mask with values [198 225 198; 225 255 225; 198 225 198], what is σ²?

**Method**:
The 2D Gaussian: `h(x,y) = A × e^(-(x²+y²)/2σ²)`
- Center (0,0): max value = A = 255 (after scaling)
- (±1,0) or (0,±1): 225 = 255 × e^(-1/2σ²)
  - 225/255 = e^(-1/2σ²)
  - 0.882 = e^(-1/2σ²)
  - ln(0.882) = -1/2σ²
  - -0.1255 = -1/2σ²
  - σ² = 1/(2 × 0.1255) = **3.98 ≈ 4**

---

## 6. SHARPENING (HIGH-PASS) FILTERS

### 6.1 First Derivatives — Gradient
**Discrete first derivative** in x:
```
∂f/∂x = f(x+1, y) - f(x, y)
```
**Discrete first derivative** in y:
```
∂f/∂y = f(x, y+1) - f(x, y)
```

**Gradient magnitude**:
```
|∇f| = √(Gx² + Gy²) ≈ |Gx| + |Gy|    (approximation for speed)
```

### 6.2 Sobel Operators ⭐⭐
Better than simple difference — uses weighted average of neighbors for better noise tolerance.

**Sobel Gx** (detects VERTICAL edges — responds to horizontal change):
```
[-1  0  1]
[-2  0  2]
[-1  0  1]
```

**Sobel Gy** (detects HORIZONTAL edges — responds to vertical change):
```
[-1 -2 -1]
[ 0  0  0]
[ 1  2  1]
```

**Result**: gradient magnitude = √(Gx² + Gy²)

**Filters to detect horizontal line as edge** (exam question):
Three options:
```
Option 1 (Prewitt):    Option 2 (Sobel):     Option 3:
[-1 -1 -1]             [-1 -2 -1]            [1  1  1]
[ 0  0  0]             [ 0  0  0]            [0  0  0]
[ 1  1  1]             [ 1  2  1]            [-1 -1 -1]
```
All respond to a transition from dark to light in the vertical direction (horizontal edge).

### 6.3 First and Second Derivatives — Manual Computation ⭐⭐

**Given row**: `45  47  47  48  97  48  48  48  198  27`

**First derivative** (∂f/∂x = f(x+1) - f(x)):
```
47-45  47-47  48-47  97-48  48-97  48-48  48-48  198-48  27-198
  2      0      1     49    -49      0      0      150    -171
```

**Second derivative** (∂²f/∂x² = f(x+1) - 2f(x) + f(x-1)):
```
= first_deriv(x) - first_deriv(x-1)
= [0-2, 1-0, 49-1, -49-49, 0-(-49), 0-0, 150-0, -171-150]
= [-2, 1, 48, -98, 49, 0, 150, -321]
```

**Key observations**:
- First derivative: large magnitude AT an edge (step transition)
- Second derivative: zero crossing AT the edge, positive/negative on either side
- For the jump at position 5 (value 97): 1st derivative has peak (+49), 2nd derivative crosses zero
- For the jump at position 9 (value 198): even larger response

### 6.4 Laplacian ⭐⭐
**Second-order derivative** — responds to rate of change.

**2D Laplacian**:
```
∇²f = ∂²f/∂x² + ∂²f/∂y²
```

**Discrete (4-neighbor)**:
```
∇²f(x,y) = f(x+1,y) + f(x-1,y) + f(x,y+1) + f(x,y-1) - 4f(x,y)
```

**Laplacian kernel (4-neighbor)**:
```
[ 0  1  0]
[ 1 -4  1]
[ 0  1  0]
```

**Laplacian kernel (8-neighbor, diagonal included)**:
```
[1  1  1]
[1 -8  1]
[1  1  1]
```

**Applying Laplacian for sharpening**:
```
g(x,y) = f(x,y) - ∇²f    if center coefficient is negative (-4 version)
g(x,y) = f(x,y) + ∇²f    if center coefficient is positive
```

**Combined sharpening kernel** (subtracting Laplacian in one step):
```
[ 0 -1  0]     [ 0  0  0]      [ 1 -2  1]
[-1  5 -1]  or [-1  2 -1]  or  [-2  4 -2]  (depending on formulation)
[ 0 -1  0]     [ 0  0  0]      [ 1 -2  1]
```

### 6.5 Laplacian of Gaussian (LoG) ⭐⭐

**Formula**:
```
LoG(x,y) = -(1/πσ⁴)[1 - (x²+y²)/2σ²] × e^(-(x²+y²)/2σ²)
```

**Shape**: "Mexican hat" — positive center, negative ring around it (or negative center, positive ring depending on sign convention).

**Purpose**:
1. Apply Gaussian first → **smooths/blurs** image (removes noise)
2. Apply Laplacian to result → **detects edges** (zero crossings)
3. Combined: LoG = "edge detector with noise reduction"

**Zero crossings**: where LoG = 0 → location of edges

**Standard 5×5 LoG kernel** (example, σ≈1.4):
```
[ 0  0 -1  0  0]
[ 0 -1 -2 -1  0]
[-1 -2 16 -2 -1]
[ 0 -1 -2 -1  0]
[ 0  0 -1  0  0]
```
(Values vary by σ; center is large positive, surrounded by negatives)

Another common form:
```
[ 0  1  1  1  0]
[ 1  1 -2  1  1]
[ 1 -2-16 -2  1]    ← actually:
[ 1  1 -2  1  1]
[ 0  1  1  1  0]
```

Standard 5×5 LoG (from textbooks):
```
[ 0  0  1  0  0]
[ 0  1  2  1  0]
[ 1  2 -16 2  1]
[ 0  1  2  1  0]
[ 0  0  1  0  0]
```
(negative center version — depends on convention)

### 6.6 Difference of Gaussians (DoG) ≈ LoG ⭐

**Approximation**: `DoG ≈ LoG`

```
DoG(x,y,σ₁,σ₂) = G(x,y,σ₁) - G(x,y,σ₂)
```
where σ₁ < σ₂ (σ₁ is narrower Gaussian)

**Why DoG ≈ LoG**: Taking the difference of two Gaussians at different scales approximates the second derivative of Gaussian.

**Optimal ratio**: σ₂/σ₁ ≈ 1.6 for best LoG approximation.

**Advantage**: Faster to compute than true LoG (just convolve with two Gaussians and subtract)

**Exam question — DoG integer filter (σ=2 and σ=1.5)**:

For σ=2 (1D): Gaussian values at positions -2,-1,0,1,2:
- h(-2) = h(2) = e^(-4/8) = e^(-0.5) ≈ 0.607
- h(-1) = h(1) = e^(-1/8) = e^(-0.125) ≈ 0.882
- h(0) = e^0 = 1.000
- Sum ≈ 0.607+0.882+1+0.882+0.607 = 3.978
- Normalized: [0.153, 0.222, 0.251, 0.222, 0.153]
- Integer (multiply by 27): [4, 6, 7, 6, 4] (approximately) — **[1 4 6 4 1]/16** is standard

For σ=1.5 (1D):
- h(0) = 1, h(±1) = e^(-1/4.5) = e^(-0.222) ≈ 0.801, h(±2) = e^(-4/4.5) ≈ 0.412
- Integer: approximately **[1 3 5 3 1]/13**

DoG = σ=1.5 kernel minus σ=2 kernel (after appropriate normalization).
Result has negative values (bandpass filter).

### 6.7 Unsharp Masking and Highboost Filtering ⭐

**Unsharp Masking**:
```
f_sharp(x,y) = f(x,y) + k × [f(x,y) - f_blur(x,y)]
             = f(x,y) + k × f_mask(x,y)
```
Where `f_mask = f - f_blur` is the "unsharp mask" (high-pass component)

- k = 1: standard unsharp masking
- k > 1: **highboost filtering** (even more sharpening)
- k < 1: less aggressive sharpening

**Combined kernel** (when k=1, using 3×3 Gaussian blur):
Blur kernel: `[1 2 1; 2 4 2; 1 2 1]/16`
Identity kernel: `[0 0 0; 0 1 0; 0 0 0]`
```
Sharpening = Identity - Gaussian_blur
= [0 0 0; 0 1 0; 0 0 0] - [1 2 1; 2 4 2; 1 2 1]/16
= [-1/16, -2/16, -1/16; -2/16, 16/16-4/16, -2/16; ...]
```
Simplified: use the combined kernel directly.

---

## 7. EDGE DETECTION

### 7.1 Properties of an Ideal Edge Detector ⭐⭐
(Exam question: "What are the basic properties of an edge detector?")

1. **Good detection**: minimize false positives (marking non-edges as edges) AND false negatives (missing real edges)
2. **Good localization**: detected edge should be as close as possible to the true edge center
3. **Single response**: only one edge marker per true edge (not multiple parallel lines)

### 7.2 Canny Edge Detector ⭐⭐⭐
(Exam question: "Outline the logic/algorithm of Canny's edge detector")

**Step 1: Gaussian Smoothing**
- Convolve image with Gaussian filter (parameter σ controls blur)
- Removes noise that would otherwise be detected as false edges

**Step 2: Gradient Computation**
- Apply gradient operators (e.g., Sobel) in x and y directions
- Compute gradient magnitude: `M(x,y) = √(Gx² + Gy²)`
- Compute gradient direction: `θ(x,y) = arctan(Gy/Gx)`

**Step 3: Non-Maximum Suppression (NMS)**
- Thin edges to 1-pixel width
- For each pixel: compare its gradient magnitude to neighbors in gradient direction
- If NOT local maximum → suppress to 0
- Result: thin, sharp edges

**Step 4: Double Thresholding**
- Two thresholds: T_H (high) and T_L (low), typically T_H ≈ 2-3 × T_L
- Strong edges: M(x,y) ≥ T_H
- Weak edges: T_L ≤ M(x,y) < T_H
- Suppressed: M(x,y) < T_L

**Step 5: Edge Tracking by Hysteresis**
- Start from strong edges
- Follow connected weak edges — keep them if they connect to a strong edge
- Discard weak edges that don't connect to strong edges
- Result: continuous edge contours

**Parameters**: σ (Gaussian), T_H, T_L

**Why Canny is optimal**: It was designed to simultaneously optimize all three criteria (detection, localization, single response).

---

## 8. MEDIAN FILTER ⭐⭐⭐

### 8.1 How It Works
1. Extract all pixel values in the neighborhood window
2. Sort them in ascending order
3. Output the MIDDLE value (median)

### 8.2 3×3 Median Filter Example (Exam Question)
**Given image** (5×5):
```
 3  4  4  3  5
 2  4  4  3  5
 2  5  9  0  5
 3 44  8  3  4
 5  6  7  9  3
```

**Processing interior pixels** (boundary excluded):

**Position (2,2)** — value 4:
Neighbors: 3,4,4,2,4,4,2,5,9 → Sorted: [2,2,3,4,4,4,4,5,9] → Median = **4**

**Position (2,3)** — value 4:
Neighbors: 4,4,3,4,4,3,5,9,0 → Sorted: [0,3,3,4,4,4,4,5,9] → Median = **4**

**Position (2,4)** — value 3:
Neighbors: 4,3,5,4,3,5,9,0,5 → Sorted: [0,3,3,4,4,5,5,5,9] → Median = **4**

**Position (3,2)** — value 5:
Neighbors: 4,4,3,2,5,9,3,44,8 → Sorted: [2,3,3,4,5,8,9,44,...wait]
Actually: 2,4,4,3,5,9,3,44,8 → all 9: [2,3,3,4,4,5,8,9,44] → Median = **4** (position 5)

**Position (3,3)** — value 9:
Neighbors (3×3 around (3,3)): 4,4,3,5,9,0,44,8,3 → Sorted: [0,3,3,4,4,5,8,9,44] → Median = **4**

**Position (3,4)** — value 0:
Neighbors: 4,3,5,9,0,5,8,3,4 → Sorted: [0,3,3,4,4,5,5,8,9] → Median = **4**

**Position (4,2)** — value 44:
Neighbors: 2,5,9,3,44,8,5,6,7 → Sorted: [2,3,5,5,6,7,8,9,44] → Median = **6**

**Position (4,3)** — value 8:
Neighbors: 5,9,0,44,8,3,6,7,9 → Sorted: [0,3,5,6,7,8,9,9,44] → Median = **7**

**Position (4,4)** — value 3:
Neighbors: 9,0,5,8,3,4,7,9,3 → Sorted: [0,3,3,4,5,7,8,9,9] → Median = **5**

**Output image** (interior values):
```
 3  4  4  3  5      3  4  4  3  5
 2  4  4  4  5      2 [4][4][4] 5
 2  4  4  4  5  →   2 [4][4][4] 5
 3  6  7  5  4      3 [6][7][5] 4
 5  6  7  9  3      5  6  7  9  3
```

**Key insight**: The value 44 (outlier/noise spike) is replaced by 6 — median filter effectively removes impulse noise!

### 8.3 Why Median > Mean for Salt-and-Pepper Noise
- **Mean**: outlier values (0 or 255) directly affect average, spreading the corruption
- **Median**: outlier values are sorted to extremes and IGNORED as the middle value is taken
- Median preserves edges better (edges are step functions — sorted, median stays on correct side)

### 8.4 When to Use Each Filter
| Filter | Best for | Weakness |
|--------|---------|---------|
| Mean (box) | Gaussian noise, general smoothing | Blurs edges, smears impulse noise |
| Gaussian | Gaussian noise | Blurs edges |
| Median | Salt-and-pepper noise | Computationally more expensive, can blur fine lines |

---

## 9. HYBRID IMAGES IN FREQUENCY DOMAIN

**Concept** (Exam question: "Describe creating hybrid images in frequency domain")

A hybrid image contains two different images that are perceived differently at different viewing distances:
- **Up close** (or large on screen): you see image A (the high-frequency content)
- **From a distance** (or small): you see image B (the low-frequency content)

**Creation method**:
1. Take image A (e.g., woman's face) → apply **high-pass filter** → extract sharp edges/details
2. Take image B (e.g., tiger) → apply **low-pass filter** → extract smooth blobs/shapes
3. **Add** the filtered images together: `Hybrid = HPF(A) + LPF(B)`

**Why it works**:
- Human visual system at distance: cannot resolve high frequencies (they appear blended) → sees image B
- Human visual system up close: high frequencies are dominant → sees image A
- The low-pass content of A is removed, so at distance we see B only

**In frequency domain**:
- HPF(A) = A - LPF(A) = A × (1 - H_LP(u,v))
- Or directly: H_HP × F_A + H_LP × F_B

---

## 10. COMPLETE FORMULA SUMMARY — CHAPTER 3

```
Fundamental equation:    g(x,y) = T[f(x,y)]
Point transformation:    s = T(r)

Image negative:          s = (L-1) - r
Log transform:           s = c·log(1+r)       [1 prevents log(0)]
Power-law (gamma):       s = c·r^γ            [γ<1 brightens, γ>1 darkens]
Gamma correction:        pre-process with γ_correction = 1/γ_display

Histogram (unnormalized):  h(r_k) = n_k
Histogram (normalized):    p(r_k) = n_k / MN
Histogram equalization:    s_k = (L-1) × Σ[j=0 to k] p(r_j)
                               = (L-1) × CDF(r_k)

Convolution:   g(x,y) = Σ_s Σ_t w(s,t)·f(x-s,y-t)
Correlation:   g(x,y) = Σ_s Σ_t w(s,t)·f(x+s,y+t)

Gaussian:      h(x,y) = (1/2πσ²) e^(-(x²+y²)/2σ²)
Laplacian:     ∇²f = f(x+1,y)+f(x-1,y)+f(x,y+1)+f(x,y-1)-4f(x,y)
Gradient:      M = √(Gx²+Gy²) ≈ |Gx|+|Gy|

LoG:           -(1/πσ⁴)[1-(x²+y²)/2σ²] e^(-(x²+y²)/2σ²)
DoG:           G(x,y,σ₁) - G(x,y,σ₂)     σ₂/σ₁ ≈ 1.6

Unsharp mask:  g = f + k(f - f_blur)       k=1: unsharp; k>1: highboost

Sharpening:    g = f - ∇²f   (when Laplacian center is negative)
```

---

## 11. EXAM-STYLE Q&A

**Q: Explain g(x,y) = T[f(x,y)]**
> This is the fundamental image processing equation. f(x,y) is the input image, g(x,y) is the output image, and T is an operator applied over a neighborhood of point (x,y). When T operates on a 1×1 neighborhood (single pixel), it becomes an intensity transformation s=T(r). When T operates on larger neighborhoods, it becomes spatial filtering.

**Q: What is the significance of "1" in s = c·log(1+r)?**
> The "+1" ensures that when r=0 (black pixel), log(1+0)=log(1)=0, so the output is also 0. Without it, log(0)=-∞, which is undefined. It maps the minimum input (0) to the minimum output (0).

**Q: Name 7 basic gray-level transformations (Chapter 3)**
> 1. Identity, 2. Negative, 3. Log, 4. Inverse log (exponential), 5. Power-law (nth power), 6. nth root, 7. Piecewise linear (contrast stretching/thresholding)

**Q: What type of filter is applied when a noisy image becomes clean?**
> Looking at the Lena image: original has speckle/grain noise (Gaussian noise or salt-and-pepper). The filtered version appears smoother → a **median filter** or **Gaussian/averaging filter** was applied. If grain is uniform → mean/Gaussian. If there are discrete black/white specks → median.

**Q: What type of noise has vertical stripes?**
> **Periodic noise** — it appears as bright spots in the frequency domain. Removed using a **notch reject filter** in the frequency domain.
