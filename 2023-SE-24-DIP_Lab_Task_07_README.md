# 2023-SE-24-DIP_Lab_Task_07: Frequency Domain Filtering (LPF & HPF)

This README provides a comprehensive explanation for the notebook **2023-SE-24-DIP_Lab_Task_07.ipynb**, describing its objectives, step-by-step procedures, and expected outcomes. The notebook demonstrates frequency domain filtering using Ideal, Butterworth, and Gaussian Low Pass and High Pass Filters, and compares them with spatial domain filtering using Python, OpenCV, and NumPy.

## Objective
- To apply and compare frequency domain filters (LPF & HPF) on grayscale images.
- To understand the effects of different filter types and cutoff values.
- To compare frequency domain filtering with spatial domain filtering.

## Task Breakdown

### 1. Import Required Libraries
- **Libraries Used:**
  - `cv2` (OpenCV): Image processing operations.
  - `numpy`: Numerical operations and FFT.
  - `matplotlib.pyplot`: Visualization.

### 2. Image Loading
- **Process:**
  - Load a grayscale image using OpenCV (`cv2.imread()` with `cv2.IMREAD_GRAYSCALE`).

### 3. Fourier Transform
- **Process:**
  - Compute the 2D Fourier Transform of the image using NumPy's FFT functions.
  - Shift the zero-frequency component to the center for visualization and filtering.

### 4. Frequency Domain Filter Masks
- **Ideal Low Pass Filter (LPF):**
  - Create a circular mask that passes frequencies within a cutoff radius.
- **Butterworth LPF:**
  - Create a smooth mask using the Butterworth formula with adjustable order.
- **Gaussian LPF:**
  - Create a mask using the Gaussian function for smooth frequency attenuation.
- **High Pass Filters (HPF):**
  - Create HPF masks by subtracting the corresponding LPF mask from 1.

### 5. Filter Application
- **Process:**
  - Multiply the FFT of the image by the filter mask.
  - Perform inverse FFT to obtain the filtered image in the spatial domain.
  - Display the filtered images for each filter type and cutoff value.

### 6. Comparison with Spatial Filtering
- **Process:**
  - Apply a spatial Gaussian blur using OpenCV's `cv2.GaussianBlur()`.
  - Display and compare results with frequency domain filters.

### 7. Visualization
- **Process:**
  - Display original, filtered, and comparison images using Matplotlib.
  - Use clear titles and axis settings for professional presentation.

## Code Structure
- Functions are defined for image loading, FFT computation, filter mask creation, filter application, and image display.
- Each filter type is applied and visualized in separate code cells for clarity.
- Comments are provided throughout the code to explain each operation and its purpose.

## Expected Outcomes
- **Filtered Images:** Visual understanding of how each frequency domain filter affects image quality and details.
- **Comparison:** Clear analysis of differences between Ideal, Butterworth, and Gaussian filters, and between frequency and spatial domain filtering.
- **Parameter Effects:** Ability to experiment with cutoff values and filter orders to observe their impact.

## Requirements
- Python 3.x
- OpenCV (`cv2`)
- NumPy
- Matplotlib

## How to Run
1. Open the notebook in Jupyter or VS Code.
2. Ensure the image file (e.g., `cat.jpg`, `building.jpg`) is present in the working directory.
3. Run each cell sequentially to observe the outputs and visualizations.
4. Adjust cutoff values and filter orders to experiment with filter effects.

## Notes
- If the image fails to load, check the file path and format.
- You can experiment with different images and filter parameters for deeper understanding.
- Frequency domain filtering is powerful for selective enhancement and noise reduction.

---

**This notebook provides hands-on experience with advanced frequency domain filtering techniques in digital image processing.**
