# Digital Image Processing — Complete Study Notes

Comprehensive study notes for Digital Image Processing (DIP) based on **Gonzalez & Woods, Digital Image Processing (4th ed.)**, covering Chapters 3, 4, and 5 plus lecture material on Image Pyramids and Optical Flow.

## Files

| File | Topic | Coverage |
|------|-------|----------|
| [DIP-00-Master-Formula-Sheet-and-Solved-Examples.md](DIP-00-Master-Formula-Sheet-and-Solved-Examples.md) | Master Reference | All formulas + 10 fully solved exam examples |
| [DIP-01-Intensity-Transformations-Spatial-Filtering.md](DIP-01-Intensity-Transformations-Spatial-Filtering.md) | Chapter 3 | Intensity transforms, histogram equalization, spatial filters, edge detection |
| [DIP-02-Frequency-Domain-Filtering.md](DIP-02-Frequency-Domain-Filtering.md) | Chapter 4 | Fourier theory, DFT/IDFT, frequency domain filtering |
| [DIP-03-Image-Restoration.md](DIP-03-Image-Restoration.md) | Chapter 5 | Noise models, restoration filters, inverse/Wiener filtering |
| [DIP-04-Image-Pyramids-Optical-Flow.md](DIP-04-Image-Pyramids-Optical-Flow.md) | Lecture | Gaussian/Laplacian pyramids, optical flow, Lucas-Kanade |

## Topics Covered

### Chapter 3 — Intensity Transformations & Spatial Filtering
- Image negatives, log, power-law (gamma), piecewise linear, contrast stretching
- Histogram equalization (full derivation + worked examples)
- Convolution vs correlation, Gaussian/box/median filters
- Sobel, Laplacian, LoG, DoG, unsharp masking, Canny edge detection

### Chapter 4 — Frequency Domain Filtering
- Complex numbers, Fourier series, impulse/sifting property
- Continuous FT, sinc function, sampling theorem, aliasing
- FFT computational advantage
- 1D and 2D DFT/IDFT with manual computation examples
- DFT properties: DC component, periodicity, symmetry, translation, rotation, centering
- Convolution theorem, zero padding, Butterworth/Gaussian/Ideal filters

### Chapter 5 — Image Restoration & Reconstruction
- Degradation model: G = HF + N
- Noise PDFs: Gaussian, Rayleigh, Erlang, Exponential, Uniform, Salt-and-pepper (with mean/variance)
- Mean filters: Arithmetic, Geometric, Harmonic, Contraharmonic
- Order-statistic filters: Median, Max, Min, Midpoint, Alpha-trimmed mean
- Adaptive filters: Local noise reduction, Adaptive median
- Periodic noise and notch filtering
- Inverse filtering, Wiener filtering
- Atmospheric turbulence and motion blur models

### Lecture — Image Pyramids & Optical Flow
- Gaussian pyramid (REDUCE operation, kernel constraints)
- Laplacian pyramid and image blending
- Lucas-Kanade optical flow
- Coarse-to-fine pyramid flow with scale correction

## Reference
Gonzalez, R. C., & Woods, R. E. (2018). *Digital Image Processing* (4th ed.). Pearson.
