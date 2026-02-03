# 2023-SE-24-DIP_Lab_Task_08: Motion Blur Restoration Using Multiple Techniques

This README provides a comprehensive explanation for the notebook **2023-SE-24-DIP_Lab_Task_08.ipynb**, describing its objectives, step-by-step procedures, and expected outcomes. The notebook demonstrates practical motion blur restoration using several complementary image enhancement and restoration methods in Python, OpenCV, and NumPy.

## Objective
- To restore a motion-blurred image using multiple robust techniques.
- To compare the effectiveness of different restoration methods.
- To assess restoration quality using sharpness metrics and visual comparison.

## Task Breakdown

### 1. Import Required Libraries and Upload Image
- **Libraries Used:**
  - `cv2` (OpenCV): Image processing operations.
  - `numpy`: Numerical operations.
  - `matplotlib.pyplot`: Visualization.
  - `google.colab.files`: For image upload and download (if using Colab).
- **Process:**
  - Upload a motion-blurred image and read it in color and grayscale formats.
  - Display the original image and report its size.

### 2. Method 1: Unsharp Masking
- **Process:**
  - Create a blurred version of the image using Gaussian blur.
  - Apply unsharp masking: combine the original and blurred images to enhance edges.
  - Display the restored image.

### 3. Method 2: Simple Deconvolution
- **Process:**
  - Create a small motion blur kernel.
  - Apply a simple inverse kernel using `cv2.filter2D` for deconvolution.
  - Display the restored image.

### 4. Method 3: Bilateral Filter + Sharpening
- **Process:**
  - Apply a bilateral filter for edge-preserving smoothing.
  - Use a strong sharpening kernel to enhance details.
  - Display the restored image.

### 5. Method 4: Adaptive Sharpening
- **Process:**
  - Calculate local variance to identify blurred regions.
  - Apply sharpening more strongly to areas with higher blur.
  - Display the adaptively restored image.

### 6. Method 5: Frequency Domain (Wiener-inspired Filtering)
- **Process:**
  - Perform FFT on the image.
  - Apply a high-pass filter in the frequency domain to enhance edges.
  - Perform inverse FFT to obtain the restored image.
  - Display the result.

### 7. Comparison of All Methods
- **Process:**
  - Display all restored images side by side for visual comparison.
  - Select the best method (usually Unsharp Masking) for final output.

### 8. Before/After Comparison
- **Process:**
  - Display the original and best restored image side by side.

### 9. Quality Metrics
- **Process:**
  - Calculate image sharpness using the variance of the Laplacian.
  - Report improvement in sharpness after restoration.

### 10. Save and Download Results
- **Process:**
  - Save original, restored, and comparison images to disk.
  - Download the best result and comparison image (if using Colab).

## Code Structure
- Each restoration method is implemented in a separate code block for clarity.
- Functions are defined for image sharpness calculation and restoration steps.
- Comments and print statements explain each operation and its purpose.

## Expected Outcomes
- **Restored Images:** Visual understanding of how each method improves image quality.
- **Comparison:** Clear analysis of which method works best for motion blur restoration.
- **Quality Metrics:** Quantitative assessment of sharpness improvement.
- **Saved Results:** Easy access to restored images for further use.

## Requirements
- Python 3.x
- OpenCV (`cv2`)
- NumPy
- Matplotlib
- (Optional) Google Colab for file upload/download

## How to Run
1. Open the notebook in Jupyter, VS Code, or Google Colab.
2. Upload your motion-blurred image when prompted.
3. Run each cell sequentially to observe the outputs and visualizations.
4. Download the best restored image and comparison if desired.

## Notes
- If the image fails to load, check the file path and format.
- You can experiment with kernel sizes and filter parameters for different results.
- Unsharp masking is generally the most stable method for this type of restoration.

---

**This notebook provides hands-on experience with practical motion blur restoration using multiple robust techniques in digital image processing.**
