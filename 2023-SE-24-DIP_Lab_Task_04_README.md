# 2023-SE-24-DIP_Lab_Task_04: Color Components, Connected Component Labeling, and Histogram Equalization

This README provides a comprehensive explanation for the notebook **2023-SE-24-DIP_Lab_Task_04.ipynb**, describing its objectives, step-by-step procedures, and expected outcomes. The notebook demonstrates color channel visualization, connected component labeling, histogram equalization (built-in and manual), contrast stretching, and histogram analysis using Python, OpenCV, NumPy, and scikit-image.

## Objective
- To visualize RGB color components of an image.
- To perform connected component labeling on a binary image.
- To apply histogram equalization (built-in and manual) and contrast stretching.
- To compare the effects using histograms.

## Task Breakdown

### 1. Import Required Libraries
- **Libraries Used:**
  - `cv2` (OpenCV): Image processing operations.
  - `numpy`: Numerical operations.
  - `matplotlib.pyplot`: Visualization.
  - `skimage.measure`: Connected component labeling.

### 2. Image Loading and RGB Visualization
- **Process:**
  - Load the image (`Task3.jpg`) using OpenCV.
  - Convert from BGR to RGB for correct display.
  - Split the image into Red, Green, and Blue components and display each using Matplotlib.

### 3. Connected Component Labeling
- **Process:**
  - Convert the RGB image to grayscale.
  - Apply binary thresholding to create a binary image.
  - Use `skimage.measure.label()` to label connected components (objects) in the binary image.
  - Visualize the labeled components with a color map.

### 4. Histogram Equalization (Built-in)
- **Process:**
  - Convert the image to YUV color space.
  - Apply OpenCV's built-in histogram equalization to the Y (luminance) channel.
  - Convert back to RGB and display the result.

### 5. Histogram Equalization (Manual Implementation)
- **Process:**
  - Compute the histogram and cumulative distribution function (CDF) of the grayscale image.
  - Normalize the CDF and map the grayscale values to equalized values.
  - Display the manually equalized image.

### 6. Contrast Stretching
- **Process:**
  - Find the minimum and maximum pixel values in the grayscale image.
  - Stretch the pixel values to span the full range (0-255).
  - Display the contrast-stretched image.

### 7. Comparison and Visualization
- **Process:**
  - Display the original, built-in equalized, manual equalized, and contrast-stretched images side by side.
  - Plot histograms for each processed image to compare the effects of each technique.

## Code Structure
- Each step is implemented in a separate code cell for clarity and modularity.
- Functions are defined for manual histogram equalization and contrast stretching.
- Comments are provided throughout the code to explain each operation and its purpose.

## Expected Outcomes
- **RGB Components:** Visual understanding of how each color channel contributes to the image.
- **Connected Component Labeling:** Identification and visualization of distinct objects in the binary image.
- **Histogram Equalization:** Enhanced contrast in images, both with built-in and manual methods.
- **Contrast Stretching:** Improved dynamic range of the grayscale image.
- **Histograms:** Clear comparison of pixel value distributions before and after processing.

## Requirements
- Python 3.x
- OpenCV (`cv2`)
- NumPy
- Matplotlib
- scikit-image

## How to Run
1. Open the notebook in Jupyter or VS Code.
2. Ensure the image file `Task3.jpg` is present in the working directory.
3. Run each cell sequentially to observe the outputs and visualizations.

## Notes
- If the image fails to load, check the file path and format.
- You can experiment with different threshold values and color maps.
- Manual histogram equalization provides insight into the underlying process.

---

**This notebook demonstrates advanced image enhancement and analysis techniques, essential for effective digital image processing.**
