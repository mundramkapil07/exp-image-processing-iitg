## Theory

Intensity transformations operate directly on pixel intensities in the spatial domain. Let the
input image be f(x, y) and the transformed output be g(x, y).

1. Image Negative
    • Highlights details in dark regions.
    • Transformation:
               g(x, y) = L − 1 − f(x, y)
where L is the number of intensity levels (256 for 8-bit).

2. Gamma Correction (Power-law Transform)
        • Adjusts image brightness non-linearly.
        • Transformation:
                     g(x, y) = c · f(x, y)
        γ
        • γ < 1: image becomes brighter; γ > 1: image becomes darker.

3. Contrast Stretching
        • Expands intensity range to improve contrast:
                     g(x, y) = f(x, y) − fmin
        fmax − fmin
            (L − 1)

These techniques are common preprocessing steps in medical imaging, computer vision, and
document enhancement.
---

### Theory PDF

<iframe src="theory.pdf" title="Theory PDF: intensity transformation" width="100%" height="800" style="border: 0;"></iframe>

