# 2023-SE-24-DIP_Lab_Task_05: Spatial Filtering & Convolution

This README provides a comprehensive explanation for the notebook **2023-SE-24-DIP_Lab_Task_05.ipynb**, describing its objectives, step-by-step procedures, and expected outcomes. The notebook demonstrates spatial filtering, convolution, noise addition, and noise removal techniques using Python, OpenCV, and NumPy.

## Objective
- To apply various spatial filters (mean, median, Gaussian, Laplacian, custom convolution) to images.
- To analyze the effects of different filters on noise removal and image sharpening.
- To compare filter performance for different types of noise.

## Task Breakdown

### 1. Import Required Libraries
- **Libraries Used:**
  - `cv2` (OpenCV): Image processing operations.
  - `numpy`: Numerical operations.
  - `matplotlib.pyplot`: Visualization.

### 2. Image Loading and Grayscale Conversion
- **Process:**
  - Load two images (`image1.jpg`, `image2.jpg`) using OpenCV.
  - Convert images from BGR to RGB for display.
  - Convert both images to grayscale for filtering.

### 3. Spatial Filtering
- **Mean Filter:**
  - Apply a 3x3 mean filter using `cv2.blur()`.
- **Median Filter:**
  - Apply a 3x3 median filter using `cv2.medianBlur()`.
- **Gaussian Filter:**
  - Apply a 3x3 Gaussian filter using `cv2.GaussianBlur()`.
- **Visualization:**
  - Display original and filtered images for both inputs side by side.

### 4. Image Sharpening
- **Laplacian Filter:**
  - Apply Laplacian filter using `cv2.Laplacian()` for edge enhancement and sharpening.
  - Display results for both images.
- **Custom 3x3 Convolution Kernel:**
  - Define and apply a sharpening kernel using `cv2.filter2D()`.
  - Display results for both images.

### 5. Noise Addition
- **Salt & Pepper Noise:**
  - Add impulse noise using a custom function.
- **Gaussian Noise:**
  - Add Gaussian noise using NumPy's random normal distribution.

### 6. Noise Removal
- **Salt & Pepper Noise:**
  - Apply median and Gaussian filters to noisy images.
  - Compare effectiveness visually.
- **Gaussian Noise:**
  - Apply mean and Gaussian filters to noisy images.
  - Compare effectiveness visually.

### 7. Results and Comparison
- **Visualization:**
  - Display all results using Matplotlib for easy comparison.
- **Conclusion:**
  - Summarize which filters are best for each noise type and why.
  - Provide a comparison table for reference.

## Code Structure
- Each step is implemented in a separate code cell for clarity and modularity.
- Functions are defined for noise addition and filtering.
- Comments are provided throughout the code to explain each operation and its purpose.

## Expected Outcomes
- **Filtered Images:** Visual understanding of how each filter affects image quality and noise.
- **Sharpened Images:** Enhanced edges and details using Laplacian and custom convolution.
- **Noise Removal:** Demonstration of filter effectiveness for salt & pepper and Gaussian noise.
- **Comparison Table:** Clear summary of best practices for noise removal.

## Requirements
- Python 3.x
- OpenCV (`cv2`)
- NumPy
- Matplotlib

## How to Run
1. Open the notebook in Jupyter or VS Code.
2. Ensure the image files `image1.jpg` and `image2.jpg` are present in the working directory.
3. Run each cell sequentially to observe the outputs and visualizations.

## Notes
- If images fail to load, check the file paths and formats.
- You can experiment with different kernel sizes and noise probabilities.
- The final conclusion and comparison table provide guidance for filter selection in practical scenarios.

---

**This notebook provides hands-on experience with spatial filtering, convolution, and noise management in digital image processing.**
