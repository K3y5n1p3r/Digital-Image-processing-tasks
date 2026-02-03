# 2023-SE-24-DIP_Lab_Task_09: Color Image Processing and Segmentation

This README provides a comprehensive explanation for the notebook **2023-SE-24-DIP_Lab_Task_09.ipynb**, describing its objectives, step-by-step procedures, and expected outcomes. The notebook demonstrates color channel visualization, color space conversion, white balancing, color-based masking, and segmentation using Python, OpenCV, and NumPy.

## Objective
- To analyze and process color images using various color spaces.
- To perform white balancing and color-based segmentation.
- To compare segmentation results across different color spaces.

## Task Breakdown

### 1. Import Required Libraries
- **Libraries Used:**
  - `cv2` (OpenCV): Image processing operations.
  - `numpy`: Numerical operations.
  - `matplotlib.pyplot`: Visualization.

### 2. Image Loading and Display
- **Process:**
  - Load a color image (`image Alpha.jpeg`) using OpenCV.
  - Convert from BGR to RGB for correct display.
  - Display the original image using Matplotlib.

### 3. RGB Channel Separation
- **Process:**
  - Split the RGB image into Red, Green, and Blue channels.
  - Display each channel separately to visualize color distribution.

### 4. Color Space Conversion
- **Process:**
  - Convert the image to HSV, YCbCr, and Lab color spaces using OpenCV.
  - Display each converted image for comparison.

### 5. White Balancing
- **Process:**
  - Implement a custom white balance function to normalize color channels.
  - Display the white-balanced image.

### 6. Color-Based Masking (Red Detection)
- **Process:**
  - Convert the image to HSV color space.
  - Define lower and upper bounds for red color.
  - Create a mask and apply it to the image to isolate red regions.
  - Display the mask and masked image.

### 7. Thresholding and Segmentation in Different Color Spaces
- **Process:**
  - Apply binary thresholding to the Red channel (RGB), Hue channel (HSV), and Cb channel (YCbCr).
  - Display segmentation results for each color space.

## Code Structure
- Each step is implemented in a separate code cell for clarity and modularity.
- Functions are defined for white balancing and masking.
- Comments are provided throughout the code to explain each operation and its purpose.

## Expected Outcomes
- **Channel Visualizations:** Understanding of how each color channel contributes to the image.
- **Color Space Comparison:** Insight into the advantages of different color spaces for processing and segmentation.
- **White Balanced Image:** Improved color fidelity and normalization.
- **Color-Based Masking:** Effective isolation of specific colors (e.g., red) in the image.
- **Segmentation Results:** Comparison of segmentation effectiveness across RGB, HSV, and YCbCr spaces.

## Requirements
- Python 3.x
- OpenCV (`cv2`)
- NumPy
- Matplotlib

## How to Run
1. Open the notebook in Jupyter or VS Code.
2. Ensure the image file `image Alpha.jpeg` is present in the working directory.
3. Run each cell sequentially to observe the outputs and visualizations.

## Notes
- If the image fails to load, check the file path and format.
- You can experiment with different threshold values and color ranges for masking and segmentation.
- Color space selection can significantly impact segmentation quality.

---

**This notebook provides hands-on experience with color image analysis, enhancement, and segmentation in digital image processing.**
