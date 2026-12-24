## Procedure

1. **Load the input image:**
   - Load the input image (e.g., `sample.jpg`) using `cv2.imread()`.
   - Convert the image to RGB or grayscale using `cv2.cvtColor()`, as required.

2. **Apply smoothing filters:**
   - Mean filter using `cv2.blur()`.
   - Gaussian filter using `cv2.GaussianBlur()`.
   - Median filter using `cv2.medianBlur()`.
   - Initially, use a kernel size of 3 × 3 and subsequently experiment with larger kernel sizes, such as 5 × 5 and 7 × 7, to observe their effects.

3. **Apply sharpening filters:**
   - **Laplacian filtering:** Compute the Laplacian response using `cv2.Laplacian()` and subtract it from the original image to obtain the sharpened image.

   - **Unsharp masking:** Obtain the high-frequency details by subtracting the Gaussian-blurred image from the original image. Add the weighted high-frequency details back to the original image to obtain the sharpened image. 
   - Perform intermediate calculations using a signed or floating-point data type and clip the resulting pixel values to the range [0, 255].

4. **Display and compare the results:**
   - Perform a side-by-side visual comparison using Matplotlib's `plt.subplot()` and `plt.imshow()` functions.
   - Display the original image and the five filtered images in a 2 × 3 grid.
   - Provide appropriate titles for each image, indicating the filtering technique used.
   - Maintain the same display size and intensity range for a fair comparison.

5. **Evaluate and record the observations:**
   - Perform a qualitative evaluation based on visual perception using the following criteria:
     - **Noise reduction:** Effectiveness in suppressing unwanted noise.
     - **Edge preservation:** Ability to retain edges and structural details.
     - **Edge enhancement:** Improvement in edge sharpness and fine details.
     - **Blurring:** Loss of fine details due to excessive smoothing.
     - **Artifacts:** Presence of unwanted distortions or noise amplification.

   - Record the observations in the following comparative table:

   | Filtering Technique | Noise Reduction | Edge Preservation | Edge Enhancement | Blurring | Artifacts |
   | --- | --- | --- | --- | --- | --- |
   | Mean Filter | | | | | |
   | Gaussian Filter | | | | | |
   | Median Filter | | | | | |
   | Laplacian Sharpening | | | | | |
   | Unsharp Masking | | | | | |

   - Use qualitative ratings such as Low, Moderate, High, or Not Applicable, supported by brief observations.
   - Compare the effects of different kernel sizes and sharpening strengths.
   - Conclude which filtering technique is most suitable for noise reduction, edge preservation, and image sharpening for the given input image.

