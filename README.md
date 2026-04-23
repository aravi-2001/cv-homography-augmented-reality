# Homography Estimation & Augmented Reality

Implements planar homography estimation from feature correspondences and applies it to real-time augmented reality (AR) video overlay and panoramic image stitching.

---

## Overview

A homography `H` is a 3×3 matrix that maps points on one planar surface to another under perspective projection. This project:

1. Detects and matches keypoints between images using **SIFT** and **BRIEF** descriptors
2. Estimates `H` robustly via **RANSAC**
3. Applies the homography for:
   - **Augmented Reality**: replace a book cover in live video with a custom image/video
   - **Panorama Stitching**: stitch two overlapping images into a seamless wide-angle view
4. Analyzes BRIEF descriptor **rotation invariance** at various angles

---

## Approach

### Feature Detection & Matching

- **SIFT** keypoints: scale-invariant interest point detection
- **BRIEF** descriptors: binary string descriptors computed from intensity comparisons within a patch
- Matched using Hamming distance with ratio test filtering

### Homography via RANSAC

The Direct Linear Transform (DLT) algorithm stacks point pairs into `Ap = 0` and solves via SVD. RANSAC runs DLT on 4-point random samples repeatedly, keeping the hypothesis with the most inliers (points within a reprojection threshold).

### Augmented Reality Pipeline

1. Detect book cover keypoints in the current video frame
2. Compute `H` from book → video frame
3. Warp the replacement image/video frame using `H`
4. Blend the warped content into the video output

### Panorama Stitching

Compute the homography between two overlapping images and warp one into the coordinate frame of the other, then blend for a seamless panorama.

---

## Results

### Feature Matching at Different Scales

BRIEF descriptor matches shown at varying numbers of keypoints:

| 250 matches | 750 matches | 1000 matches | 2000 matches |
|------------|------------|-------------|-------------|
| ![](results/q2_2_4_250_2.png) | ![](results/q2_2_4_750_2.png) | ![](results/q2_2_4_1000_2.png) | ![](results/q2_2_4_2000_2.png) |

### Feature Matching — Reference Result

![Feature Matching](results/q2_2_4.png)

### BRIEF Rotation Invariance Analysis

Matching performance degrades as image rotation increases (BRIEF is not rotation-invariant):

| 60° | 180° | 270° |
|-----|------|------|
| ![](results/q2_1_6_60.png) | ![](results/q2_1_6_180.png) | ![](results/q2_1_6_270.png) |

### Panorama Stitching

Two overlapping images stitched into a single wide-angle panorama:

![Panorama](results/pana.png)

---

## File Structure

```
hw2/
├── python/
│   ├── matchPics.py          # SIFT/BRIEF feature detection and matching
│   ├── planarH.py            # Homography estimation (DLT + RANSAC)
│   ├── ar.py                 # Augmented reality video overlay
│   ├── HarryPotterize.py     # Harry Potter book AR demo
│   ├── briefRotTest.py       # BRIEF rotation invariance analysis
│   └── loadVid.py            # Video I/O utilities
├── ec/
│   ├── panaroma.py           # Panorama stitching
│   └── ar_ec.py              # Extended AR demo
└── data/
    ├── cv_cover.jpg           # Source book cover
    ├── cv_desk.png            # Desk scene with book
    ├── hp_cover.jpg           # Replacement cover image
    ├── pano_left.jpg          # Left panorama image
    ├── pano_right.jpg         # Right panorama image
    ├── book.mov               # Input AR video
    └── ar_source.mov          # Replacement video content
results/                       # Homography visualizations and panorama output
```

---

## How to Run

```bash
pip install numpy scipy opencv-python matplotlib

# Feature matching and homography
cd hw2/python
python matchPics.py

# AR overlay on video
python ar.py

# Panorama stitching
cd ../ec
python panaroma.py
```

---

## Dependencies

- Python 3.7+
- NumPy
- SciPy
- OpenCV (`opencv-python`)
- Matplotlib
