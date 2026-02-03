# 2023-SE-24-DIP_Lab_Task_06: Noise Reduction with Mean, Median, and Gaussian Filters

This README provides a comprehensive explanation for the notebook **2023-SE-24-DIP_Lab_Task_06.ipynb**, describing its objectives, step-by-step procedures, and expected outcomes. The notebook demonstrates the application and comparison of mean, median, and Gaussian filters for noise reduction in digital images using Python and OpenCV.

## Objective
- To apply mean, median, and Gaussian filters to noisy images.
- To analyze and compare the effectiveness of each filter for noise reduction.
- To understand the impact of kernel size on filtering results.

## Task Breakdown

### 1. Import Required Libraries
- **Libraries Used:**
  - `cv2` (OpenCV): Image processing operations.
  - `numpy`: Numerical operations.
  - `matplotlib.pyplot`: Visualization.
  - `google.colab.files`: For image upload (if using Google Colab).

### 2. Image Upload and Loading
- **Process:**
  - Upload images using Colab's file upload utility (if applicable).
  - Read two images (`image1.jpg`, `image2.jpg`) using OpenCV.
  - Convert images from BGR to RGB for proper display.

### 3. Display Original Images
- **Process:**
  - Display both original images side by side using Matplotlib.

### 4. Apply Filters (5x5 Kernel)
- **Mean Filter:**
  - Smooths the image by averaging neighboring pixel values.
  - Applied using `cv2.blur()`.
- **Median Filter:**
  - Replaces each pixel with the median value of its neighborhood.
  - Effective for impulse (salt-and-pepper) noise.
  - Applied using `cv2.medianBlur()`.
- **Gaussian Filter:**
  - Performs weighted smoothing based on a Gaussian distribution.
  - Produces natural-looking results and preserves edges.
  - Applied using `cv2.GaussianBlur()`.

### 5. Display Filtered Results
- **Process:**
  - Use a custom function to display original and filtered images for both inputs.
  - Compare the visual effects of each filter.

### 6. Filter Comparison and Analysis
- **Process:**
  - Summarize the strengths and weaknesses of each filter in markdown cells.
  - Discuss which filter is best for different types of noise and image characteristics.

### 7. Effect of Larger Kernel Size
- **Process:**
  - Apply each filter with a larger kernel (e.g., 15x15 for mean and Gaussian, 11 for median) to demonstrate the impact on smoothing and blurring.
  - Display results for comparison.

## Code Structure
- Each step is implemented in a separate code cell for clarity and modularity.
- Comments and markdown cells are provided throughout to explain each operation and its purpose.

## Expected Outcomes
- **Filtered Images:** Visual understanding of how each filter affects image quality and noise.
- **Comparison:** Clear analysis of which filter is best for different noise types and image scenarios.
- **Kernel Size Impact:** Demonstration of how increasing kernel size affects smoothing and blurring.

## Requirements
- Python 3.x
- OpenCV (`cv2`)
- NumPy
- Matplotlib
- (Optional) Google Colab for file upload

## How to Run
1. Open the notebook in Jupyter, VS Code, or Google Colab.
2. Ensure the image files `image1.jpg` and `image2.jpg` are present in the working directory.
3. Run each cell sequentially to observe the outputs and visualizations.

## Notes
- If images fail to load, check the file paths and formats.
- You can experiment with different kernel sizes and filter parameters.
- The final conclusion and comparison provide guidance for filter selection in practical scenarios.

---

**This notebook provides hands-on experience with noise reduction and filter comparison in digital image processing.**
