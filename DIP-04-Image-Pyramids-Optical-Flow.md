# DIP: Image Pyramids, Blending & Optical Flow
## Complete Study Notes — Lecture 09 (Burt & Adelson 1983, Efros CMU)

---

## 1. INTRODUCTION TO IMAGE PYRAMIDS

### 1.1 What is a Pyramid?
An image pyramid is a multi-resolution representation of an image:
- Multiple copies of the image at different resolutions
- Each level is **1/4 the size** (1/2 width × 1/2 height) of the previous level
- **Lowest level (level 0)** = original image = **highest resolution**
- **Highest level (level k)** = smallest image = **lowest resolution**

**Structure** (for N=2^k image):
```
Level k (top):    1×1   ← smallest, lowest resolution
Level k-1:        2×2
Level k-2:        4×4
   ...
Level 1:         N/2 × N/2
Level 0 (base):   N×N   ← original, highest resolution
```

**Total storage**: 1 + 1/4 + 1/16 + ... = **4/3** the size of the original image
(sum of geometric series = 4/3 × original size)

### 1.2 Types of Pyramids
1. **Gaussian Pyramid** — smoothed, subsampled versions of image
2. **Laplacian Pyramid** — differences between Gaussian pyramid levels (bandpass)

### 1.3 Applications
1. **Improve Search** (coarse-to-fine):
   - Search at coarse level (few computations, small image)
   - Narrow down candidates, refine at finer level
   - Template matching, face detection, image registration
2. **Precomputation**:
   - Mip-mapping in computer graphics (texture mapping at different distances)
   - Need different blur levels precomputed for fast access
3. **Image Processing**:
   - Editing frequency bands separately
   - Image blending (seamless compositing)
   - Optical flow estimation (Lucas-Kanade)

---

## 2. THE SAMPLING PROBLEM

### 2.1 Naive Subsampling (WRONG WAY)
If you just take every other pixel (drop rows and columns):
- Frequencies above the new Nyquist aliase
- Creates **moiré patterns** and jagged artifacts
- **Never do this without pre-filtering first**

### 2.2 Correct Method: Gaussian Pre-filtering ⭐⭐
```
CORRECT PROCEDURE:
1. Convolve image with Gaussian filter (anti-aliasing)
2. Then subsample (take every other pixel)
```

**Why Gaussian pre-filtering?**
- Gaussian removes frequencies above the new Nyquist rate
- Prevents aliasing when resolution is halved
- Gaussian is smooth → no ringing artifacts

**Filter size doubles** for each ½ size reduction. Why?
- When image is 1/2 resolution, each new pixel covers 2× the spatial area
- To filter the same absolute frequency, you need a filter 2× larger (in pixels)
- Result: 3×3 at full res → 5×5 at half res → but in practice, same kernel is applied since image is already smaller

---

## 3. GAUSSIAN PYRAMID ⭐⭐⭐

### 3.1 Construction Algorithm
```
Algorithm REDUCE (Gaussian Pyramid):
REPEAT:
  1. Convolve with Gaussian kernel w
  2. Subsample by 2 (take every other pixel/row)
UNTIL minimum resolution reached
```

**Mathematical formulation (1D)** [from slides]:
```
g_l(i) = Σ[m=-2 to 2] ŵ(m) · g_{l-1}(2i + m)
```
Where:
- `g_l` = image at level l (after reduce)
- `g_{l-1}` = image at level l-1 (before reduce, finer resolution)
- `ŵ(m)` = 1D filter kernel (symmetric, 5-tap)
- The index `2i` picks every other pixel (subsampling by 2)
- m ranges from -2 to +2 (5-element window)

**2D version** (separable filter):
```
g_l(i,j) = Σ_m Σ_n ŵ(m,n) · g_{l-1}(2i+m, 2j+n)
```
Or separably: apply 1D filter to rows, then 1D filter to columns.

**Notation**:
- g_0 = IMAGE (original)
- g_1 = REDUCE[g_0]
- g_2 = REDUCE[g_1]
- ...and so on

### 3.2 The Convolution Mask ⭐⭐⭐

**Properties of kernel ŵ**:
1. **Separable**: `w(m,n) = ŵ(m) · ŵ(n)` — 2D filter = outer product of 1D filters
2. **Symmetric**: `ŵ(i) = ŵ(-i)` — even function, symmetric about center
3. **Sum to 1**: `a + 2b + 2c = 1` (all weights sum to 1 → preserves mean intensity)
4. **Equal contribution**: `a + 2c = 2b` (all nodes at each level contribute same total weight to next level)

**5-element kernel**: `[c, b, a, b, c]`
- ŵ(0) = a (center weight)
- ŵ(-1) = ŵ(1) = b
- ŵ(-2) = ŵ(2) = c

**Solving for weights** given a:
From constraint 1: `a + 2b + 2c = 1`
From constraint 2: `a + 2c = 2b` → `b = (a + 2c)/2`

Substituting: `a + 2·(a+2c)/2 + 2c = 1`
→ `a + a + 2c + 2c = 1`
→ `2a + 4c = 1`

Setting b = 1/4 (standard choice): c = (1-a)/4 - something... Let's use the standard solution:

**Standard Gaussian kernel (a = 0.4)**:
```
ŵ(0) = 0.4
ŵ(±1) = 0.25  (= 1/4)
ŵ(±2) = 0.05
```
Array: **[0.05, 0.25, 0.40, 0.25, 0.05]**
Sum check: 0.05+0.25+0.40+0.25+0.05 = 1.00 ✓
Equal contribution check: 0.4 + 2×0.05 = 0.5 = 2×0.25 ✓

This is the **approximate Gaussian** (Burt & Adelson 1983).

**Triangular kernel (a = 0.5)**:
```
ŵ(0) = 0.5
ŵ(±1) = 0.25
ŵ(±2) = 0.0
```
Array: **[0, 0.25, 0.5, 0.25, 0]**
This gives a triangular (bilinear) shape.

**2D Gaussian kernel** (outer product for a=0.4):
```
w(m,n) = ŵ(m) × ŵ(n)
```
The 5×5 matrix:
```
       0.05    0.25    0.40    0.25    0.05
0.05 [0.0025 0.0125 0.0200 0.0125 0.0025]
0.25 [0.0125 0.0625 0.1000 0.0625 0.0125]
0.40 [0.0200 0.1000 0.1600 0.1000 0.0200]
0.25 [0.0125 0.0625 0.1000 0.0625 0.0125]
0.05 [0.0025 0.0125 0.0200 0.0125 0.0025]
```
Sum = 1.0 ✓

### 3.3 Worked Reduce Example (1D)
Given row: [10, 50, 100, 50, 10, 50, 100, 50] (8 pixels, level l-1)
Kernel: ŵ = [0.05, 0.25, 0.40, 0.25, 0.05]

Computing g_l(2) (output pixel at position i=2):
```
g_l(2) = ŵ(-2)·g_{l-1}(4-2) + ŵ(-1)·g_{l-1}(4-1) + ŵ(0)·g_{l-1}(4) + ŵ(1)·g_{l-1}(4+1) + ŵ(2)·g_{l-1}(4+2)
       = 0.05·g_{l-1}(2) + 0.25·g_{l-1}(3) + 0.40·g_{l-1}(4) + 0.25·g_{l-1}(5) + 0.05·g_{l-1}(6)
       = 0.05×100 + 0.25×50 + 0.40×10 + 0.25×50 + 0.05×100
       = 5 + 12.5 + 4 + 12.5 + 5
       = 39
```

---

## 4. EXPAND OPERATION ⭐⭐⭐

### 4.1 Purpose
EXPAND takes a smaller image and produces a larger one (upsampling):
- Used to reconstruct Laplacian pyramid
- Used in pyramid EXPAND exam questions
- g1,1 = EXPAND[g1] (one level finer)

### 4.2 Algorithm
```
EXPAND procedure:
1. UPSAMPLE: Insert zeros between existing pixels (double dimensions)
2. CONVOLVE: Apply 4×ŵ (same kernel but multiplied by 4)
```

**Why multiply by 4?**
After inserting zeros, only 1/4 of the pixels have values; the rest are 0. To preserve average intensity (energy), we multiply the convolution kernel by 4.

**Mathematical formula**:
```
EXPAND(g_l)(i,j) = 4 Σ_m Σ_n ŵ(m,n) · g_l((i-m)/2, (j-n)/2)
```
(only for integer (i-m)/2 and (j-n)/2 — i.e., when i-m is even)

**1D version**:
```
EXPAND(g_l)(i) = 4 Σ[m=-2 to 2] ŵ(m) · g_l((i-m)/2)
```
(only when (i-m) is even)

### 4.3 Worked Expand Example ⭐⭐⭐

**Exam question**: Expand the following row: `[12, _, 30, _, 43, _, 11, _, 45, _, 20, _, 20, _]`
(Original pixels at even positions, zeros at odd positions after upsampling)
Using kernel ŵ = [0.05, 0.25, 0.40, 0.25, 0.05], multiplied by 4 = [0.2, 1.0, 1.6, 1.0, 0.2]

Original row (before expand): `[12, 30, 43, 11, 45, 20, 20]` (7 values)
After upsampling (inserting zeros): `[12, 0, 30, 0, 43, 0, 11, 0, 45, 0, 20, 0, 20]` (13 values)

Target expanded row has 14 positions (≈2×7 = 14, with boundary Xs shown in exam).

**Computing output at each position** using 4ŵ = [0.2, 1.0, 1.6, 1.0, 0.2]:

Position 0 (aligns to upsampled position 0):
```
= 0.2×? + 1.0×? + 1.6×12 + 1.0×0 + 0.2×30
= 1.6×12 + 0.2×30 = 19.2 + 6 = 25.2 ≈ 25
(boundary handled by replication or zero)
```

Position 1 (aligns to upsampled position 1, which is 0):
```
= 1.6×0 + 1.0×12 + 0.2×? ... 
Using nearest valid neighbors: = 0.2×12 + 1.0×12 + 1.6×0 + 1.0×30 + 0.2×0
= 2.4 + 12 + 0 + 30 + 0 = 44.4... 
```

**Simpler exam approach**: Use [0.25, 0.5, 0.25] kernel for expand:
For each OUTPUT pixel:
- If aligned with input pixel: output = input value (weight 1.0 at center, but kernel = [0,0,1,0,0] effectively)
- If between two input pixels: output = average of two neighbors

Actually the cleanest approach for exam:

**Step 1**: Upsample — place original values at positions 0, 2, 4, 6, ... in output row
- Positions: 0→12, 2→30, 4→43, 6→11, 8→45, 10→20, 12→20

**Step 2**: Fill in-between values using Gaussian weighting
For an intermediate position (odd index i between values at i-1 and i+1):
```
output[i] = ŵ(-1)·input[(i-1)/2] + ŵ(0)·0 + ŵ(1)·input[(i+1)/2]
```
But since ŵ(0) is the zero slot:
Effectively: `output[i] = 0.5·left + 0.5·right` for simple case

With the full 5-tap [0.2, 1.0, 1.6, 1.0, 0.2] applied to upsampled:

Position 1: neighbors in upsampled are at 0(=12), 2(=30), -2(=X)
= 1.6×0 + 1.0×12 + 0.2×30 ≈ 12+6 = 18 (approximately — depends on boundary)
= more accurately ≈ (12+30)/2 = 21

For exam purposes, use the approximation:
- Even positions: use the original value
- Odd positions: interpolate between adjacent original values

**Exam from practice questions**: Expand row `[12, 30, 43, 11, 45, 20, 20]`
Using ŵ = [0.05, 0.25, 0.40, 0.25, 0.05]:

Upsampled: [12, 0, 30, 0, 43, 0, 11, 0, 45, 0, 20, 0, 20]
Apply 4ŵ = [0.2, 1.0, 1.6, 1.0, 0.2]:

```
pos  0: [X  X  12  0  30]×[0.2,1.0,1.6,1.0,0.2] = 1.6×12+1.0×0+0.2×30 = 19.2+6=25 (boundary)
pos  1: [X  12  0  30  0]×[0.2,1.0,1.6,1.0,0.2] = 0.2×12+1.6×0+1.0×30 = 2.4+30=32
pos  2: [12  0  30  0  43]×[0.2,1.0,1.6,1.0,0.2] = 0.2×12+1.0×0+1.6×30+1.0×0+0.2×43 = 2.4+48+8.6=59
pos  3: [0  30  0  43  0]×[...] = 0.2×0+1.0×30+1.6×0+1.0×43+0.2×0 = 30+43=73
pos  4: [30  0  43  0  11]×[...] = 0.2×30+1.0×0+1.6×43+1.0×0+0.2×11 = 6+68.8+2.2=77
pos  5: [0  43  0  11  0]×[...] = 1.0×43+1.0×11 = 54
pos  6: [43  0  11  0  45]×[...] = 0.2×43+1.6×11+0.2×45 = 8.6+17.6+9=35
pos  7: [0  11  0  45  0]×[...] = 1.0×11+1.0×45 = 56
pos  8: [11  0  45  0  20]×[...] = 0.2×11+1.6×45+0.2×20 = 2.2+72+4=78
pos  9: [0  45  0  20  0]×[...] = 1.0×45+1.0×20 = 65
pos 10: [45  0  20  0  20]×[...] = 0.2×45+1.6×20+0.2×20 = 9+32+4=45
pos 11: [0  20  0  20  X]×[...] = 1.0×20+1.0×20 = 40
pos 12: [20  0  20  X  X]×[...] = 0.2×20+1.6×20 = 4+32=36 (boundary)
pos 13: boundary
```

**Rounded result**: [25, 32, 59, 73, 77, 54, 35, 56, 78, 65, 45, 40, 36, X]

### 4.4 Expand of 2D Image (Exam Question)

**Given**: 5×8 image → Expand to ~10×16 image

**Step 1**: Double the dimensions: insert a zero column after each column, insert a zero row after each row.

For a 5×8 input:
- Original pixel at (i,j) → position (2i, 2j) in expanded
- All odd row/column positions start as 0

**Step 2**: Convolve with `4ŵ` kernel.

**Simplified approach (using triangular kernel [0.25, 0.5, 0.25])**:
For each position in output:
- If at even row AND even col: copy original value
- If at odd row, even col: average of rows above and below
- If at even row, odd col: average of cols left and right
- If at odd row AND odd col: average of all 4 diagonal neighbors

**Example** with input:
```
10  10  10  10  10  10  10  10
10  50  50  10 100 100  10  10
10 100 100 100 100  50  10  10
10  10  10 100 100 200 200  10
10  50  50  50  50 100 200  50
```

Step 1 — Upsample to 9×15 (before boundary):
```
Original at even positions; zeros at odd positions
```

Step 2 — Apply 4ŵ to fill in values:
- Interior even-even positions: copy directly from input
- Odd positions: interpolate from neighbors

---

## 5. LAPLACIAN PYRAMID ⭐⭐⭐

### 5.1 Definition
```
L_l = g_l - EXPAND(g_{l+1})
```
Or equivalently:
```
b̃_k = l̃_k - EXPAND(l̃_{k+1})
```
Where:
- `g_l` = Gaussian pyramid level l
- `EXPAND(g_{l+1})` = g_{l+1} upsampled back to level l's size
- `L_l` = Laplacian pyramid level l = the **difference** = the **residual / detail**

### 5.2 What Laplacian Pyramid Contains
- Each level contains the **detail lost** when going from level l to level l+1
- These are **bandpass** images — they respond to specific frequency bands
- High levels → coarse features (low frequencies)
- Low levels → fine detail (high frequencies)

**Pixel values can be negative** (difference can be negative)!

### 5.3 Reconstruction from Laplacian Pyramid
Reverse process — add back the details:
```
g_l = L_l + EXPAND(g_{l+1})
```
Starting from top (coarsest level g_K = L_K) and working down:
```
g_{K-1} = L_{K-1} + EXPAND(g_K)
g_{K-2} = L_{K-2} + EXPAND(g_{K-1})
...
g_0 = L_0 + EXPAND(g_1)    ← original image reconstructed
```

**Perfect reconstruction**: if no information is discarded, g_0 exactly equals original image.

### 5.4 Why Laplacian Pyramid?
- Compact representation (stores differences, not full images)
- Good for image compression (differences have small values → few bits needed)
- Good for image blending (blend each frequency band separately)
- Relates to "Mexican hat" wavelet / LoG

---

## 6. IMAGE BLENDING WITH PYRAMIDS ⭐⭐

### 6.1 The Blending Problem
Naive approach: paste two images together with a hard seam → visible ugly boundary
Better: blend at the boundary using a transition zone

**Problem with simple linear blend** (just average in transition zone):
- Creates low-frequency "ghosts" of both images
- Blurs fine detail in transition zone

**Solution: Multi-resolution blending** (Burt & Adelson, 1983)

### 6.2 Laplacian Blending Algorithm
```
1. Build Laplacian pyramids LA and LB for both images
2. Build Gaussian pyramid GM for the mask M (binary mask or smooth transition)
3. Blend each level: LS_l = GM_l · LA_l + (1 - GM_l) · LB_l
4. Reconstruct the blended image from LS pyramid
```

**Why it works**:
- Coarse scales (low freq): blend over wide region (smooth transition for large features)
- Fine scales (high freq): blend over narrow region (sharp seam for fine details)
- Each frequency band is blended at the appropriate scale

**Result**: seamless image compositing (the "orange/apple" half-blend example)

---

## 7. OPTICAL FLOW WITH PYRAMIDS ⭐⭐⭐

### 7.1 What is Optical Flow?
Optical flow = the apparent motion of pixels between two consecutive frames.
- For each pixel (x,y), find motion vector (u,v): where does this pixel move?
- Output: dense vector field over the image

### 7.2 Brightness Constancy Assumption
```
I(x, y, t) = I(x+u, y+v, t+1)
```
Pixel intensity stays constant between frames (moving with velocity (u,v)).

**Linearizing** (Taylor expansion for small motions):
```
I_x · u + I_y · v + I_t = 0
```
Where:
- I_x = ∂I/∂x (x gradient)
- I_y = ∂I/∂y (y gradient)  
- I_t = ∂I/∂t (temporal derivative = difference between frames)

**Problem**: One equation, two unknowns (u,v) → UNDERDETERMINED (aperture problem)

### 7.3 Lucas-Kanade Method
**Assumption**: flow is constant in a local window W.
Stack equations for all pixels in window:
```
[I_x(p₁)  I_y(p₁)] [u]   [-I_t(p₁)]
[I_x(p₂)  I_y(p₂)] [v] = [-I_t(p₂)]
[   ...      ...  ]         [  ...   ]
```

Solve least squares:
```
[Σ I_x²    Σ I_xI_y] [u]   [-Σ I_xI_t]
[Σ I_xI_y  Σ I_y²  ] [v] = [-Σ I_yI_t]
```
This is a 2×2 linear system solvable by matrix inversion.

**When is it solvable?** When the matrix `A^T A` has two large eigenvalues:
- Both eigenvalues large → corner-like region → well-conditioned → good optical flow
- One large, one small → edge region → aperture problem → only component perpendicular to edge
- Both small → flat region → no flow observable

### 7.4 Problem with Lucas-Kanade: Large Motions
- The linearization assumes SMALL motion (Taylor expansion is only valid for small u,v)
- For large motions: the brightness constancy equation breaks down
- **Typical limit**: works well for motions < 1-2 pixels between frames

### 7.5 Coarse-to-Fine with Pyramids ⭐⭐⭐

**The key insight**: At a COARSER scale (smaller image), the same physical motion appears SMALLER in pixels.

**Algorithm**:
```
1. Build Gaussian pyramids for frames I and J (levels 0 to K)
2. Start at coarsest level K:
   - Compute optical flow (u_K, v_K) using Lucas-Kanade
   - Large motion in original = small motion at coarse level ✓
3. Propagate to level K-1:
   - Scale up flow: u_{K-1,init} = 2 × u_K, v_{K-1,init} = 2 × v_K
   - Warp frame J toward frame I using this initial estimate
   - Compute RESIDUAL flow on warped frames (should be small now)
   - Add: u_{K-1} = u_{K-1,init} + δu
4. Repeat until finest level 0
5. Final flow = u_0, v_0
```

### 7.6 Scaling Flow Between Pyramid Levels ⭐⭐⭐

**Exam question**: Flow at level l (image is 1/2 scale) is (u_l, v_l).
How to modify for level l-1 (full scale)?

```
(u_{l-1}, v_{l-1}) = 2 × (u_l, v_l)
```
Because: if the image is 1/2 scale, a motion of 1 pixel at that scale = motion of **2 pixels** at full scale.

**Example from exam**:
Optical flow vectors at 1/2 scale:
```
(-1,2)  (0,1)  (2,1)
(2,0)   (1,2)  (-1,1)
(2,0)   (1,1)  (1,0)
```
To use as initial guess at FULL SCALE (next finer level), multiply by 2:
```
(-2,4)  (0,2)  (4,2)
(4,0)   (2,4)  (-2,2)
(4,0)   (2,2)  (2,0)
```

**Why? Physically**: each pixel at the coarser level covers a 2×2 area at the finer level. A 1-pixel displacement at coarse = 2-pixel displacement at fine.

**Also need to EXPAND the flow field** (upsample from coarse to fine grid):
- Flow field at level l is (M/2) × (N/2)
- Need to expand to M × N
- Use bilinear interpolation or pyramid expand

### 7.7 Full Pyramid Optical Flow Example

**Given** (from exam): Two images, each 1/2 of original size. Computed flow:
```
(-1,2)  (0,1)  (2,1)
(2,0)   (1,2)  (-1,1)
(2,0)   (1,1)  (1,0)
```

**Steps to use at next level**:

**Step 1**: Scale the flow values by 2:
```
(-2,4)  (0,2)  (4,2)
(4,0)   (2,4)  (-2,2)
(4,0)   (2,2)  (2,0)
```

**Step 2**: Expand the spatial grid (3×3 → 6×6 or more):
Use bilinear interpolation (or EXPAND operation) to get flow at each pixel of the finer image.

**Step 3**: Warp the second frame using this initial estimate.

**Step 4**: Compute residual flow on the warped pair (should be small).

**Step 5**: Add residual to initial estimate.

---

## 8. GAUSSIAN FILTER INTEGER EQUIVALENT ⭐⭐

### 8.1 Why Integer Masks?
- Floating-point operations are slow on some hardware
- Integer arithmetic is faster and avoids floating-point rounding
- Multiply all values by a constant → round to nearest integer → divide result by same constant

### 8.2 Procedure
Given floating-point Gaussian filter:
```
[0.0085  0.0223  0.0307  0.0223  0.0085]
[0.0223  0.0583  0.0802  0.0583  0.0223]
[0.0307  0.0802  0.1105  0.0802  0.0307]
[0.0223  0.0583  0.0802  0.0583  0.0223]
[0.0085  0.0223  0.0307  0.0223  0.0085]
```

**Method**: Find scale factor = 1 / min_nonzero_value or round to make smallest value ≈ 1.
Here: 0.0085 × 118 ≈ 1, so multiply all by ~118:

0.0085 × 118 ≈ 1
0.0223 × 118 ≈ 3
0.0307 × 118 ≈ 4 (3.62)
0.0583 × 118 ≈ 7
0.0802 × 118 ≈ 9 (9.46)
0.1105 × 118 ≈ 13

**Approximate integer mask** (scale factor ≈ 115):
```
[ 1   3   4   3   1]
[ 3   7   9   7   3]
[ 4   9  13   9   4]
[ 3   7   9   7   3]
[ 1   3   4   3   1]
```
Sum = 4×1 + 8×3 + 4×4 + 4×7 + 8×9... let's compute:
Corners (×4): 4×1 = 4
Edge-middle (×4): 4×3 = 12, 4×4 = 16... actually sum = 115 (divide output by 115)

**Simpler standard integer Gaussian (σ≈1, 5×5)**:
```
[ 1  4  7  4  1]
[ 4 16 26 16  4]
[ 7 26 41 26  7]   / 273
[ 4 16 26 16  4]
[ 1  4  7  4  1]
```
Sum = 273; center = 41/273 ≈ 0.15

---

## 9. SUMMARY — COMPLETE FORMULA SHEET

```
PYRAMID STRUCTURE:
- Level 0: original image (N×N)
- Level l: (N/2^l) × (N/2^l)
- Total storage: 4/3 × original size

GAUSSIAN PYRAMID:
- Kernel: ŵ = [c, b, a, b, c] with:
  a + 2b + 2c = 1  (sum to 1)
  a + 2c = 2b      (equal contribution)
  Standard Gaussian (a=0.4): [0.05, 0.25, 0.40, 0.25, 0.05]

REDUCE (1D):
  g_l(i) = Σ[m=-2 to 2] ŵ(m) · g_{l-1}(2i + m)

EXPAND (1D):
  EXPAND(g_l)(i) = 4 Σ ŵ(m) · g_l((i-m)/2)   [only even (i-m)]

LAPLACIAN PYRAMID:
  L_l = g_l - EXPAND(g_{l+1})
  Reconstruction: g_l = L_l + EXPAND(g_{l+1})

LAPLACIAN BLENDING:
  LS_l = G_M_l · LA_l + (1 - G_M_l) · LB_l
  Reconstruct LS pyramid → blended image

OPTICAL FLOW (Lucas-Kanade):
  Brightness constancy: I_x·u + I_y·v + I_t = 0
  Normal equations:
  [Σ I_x²    Σ I_xI_y][u] = [-Σ I_xI_t]
  [Σ I_xI_y  Σ I_y²  ][v]   [-Σ I_yI_t]

COARSE-TO-FINE FLOW:
  Scale from level l to l-1: multiply flow by 2
  (u_{l-1}, v_{l-1}) = 2 × (u_l, v_l)
  Then expand to full resolution grid

SAMPLING/ALIASING:
  Nyquist rate: f_s ≥ 2 f_max
  Anti-aliasing: apply Gaussian BEFORE subsampling
  Filter size doubles for each ½ resolution reduction
```

---

## 10. EXAM Q&A

**Q: Write the algorithm for generating a Gaussian Pyramid Image**
> 1. Start with original image g_0. 2. REDUCE operation: convolve g_l with Gaussian kernel ŵ=[0.05,0.25,0.40,0.25,0.05] (separably applied to rows then columns). 3. Subsample by 2: take every other row and column. 4. Repeat until desired number of levels or minimum resolution (e.g., 1×1). 5. Result: pyramid g_0, g_1, g_2, ..., g_K where each level is 1/4 the size of the previous.

**Q: Each level is 1/4 the size — why?**
> Subsampling by 2 in BOTH x and y directions: width/2 × height/2 = 1/4 area.

**Q: Why filter BEFORE subsampling?**
> Subsampling at rate 1/2 reduces the Nyquist frequency by half. Any frequency above the new Nyquist will alias into apparent lower frequencies, creating moiré/artifacts. Gaussian filter removes those high frequencies BEFORE they can alias.

**Q: What is the Laplacian pyramid and what does it store?**
> The Laplacian pyramid stores the DIFFERENCE between each Gaussian pyramid level and the expanded (upsampled) version of the next coarser level: L_l = g_l - EXPAND(g_{l+1}). Each level stores the detail/residual information at that scale — essentially bandpass images. The original image can be perfectly reconstructed by summing upward: g_l = L_l + EXPAND(g_{l+1}).

**Q: How do you scale optical flow vectors from coarse to fine pyramid level?**
> Multiply by 2. If the flow at a coarser level (half resolution) is (u,v), then the corresponding flow at the finer level (full resolution) is (2u, 2v). This is because one pixel at coarse level corresponds to 2 pixels at fine level, so the same physical motion covers twice as many pixels.

**Q: Why use coarse-to-fine for optical flow?**
> Lucas-Kanade's linearization is only valid for small motions (< 1-2 pixels). Large motions appear small at coarse pyramid levels (because the image is smaller). We compute rough flow at coarse level, scale up, then refine with small residual corrections at finer levels. This handles large motions without violating the small-motion assumption.

**Q: What is the total storage of a Gaussian pyramid compared to original?**
> 4/3 of the original image. Proof: original = 1, level 1 = 1/4, level 2 = 1/16, ... = 1 × (1 + 1/4 + 1/16 + ...) = 1/(1-1/4) = 4/3.

**Q: What are the constraints on the convolution mask for pyramid construction?**
> (1) Separable: w(m,n) = ŵ(m)·ŵ(n) — for efficient computation. (2) Symmetric: ŵ(i) = ŵ(-i) — to avoid spatial shifts. (3) Sum to 1: a+2b+2c=1 — to preserve mean intensity. (4) Equal contribution: a+2c=2b — all pixels at level l contribute equally to level l+1.
