# 2023-SE-24-DIP_Lab_Task_01: Introduction to Digital Image Processing

This README provides a comprehensive explanation for the notebook **2023-SE-24-DIP_Lab_Task_01.ipynb**, covering the objectives, step-by-step procedures, and expected outcomes. The notebook demonstrates fundamental image processing operations using Python, OpenCV, and Matplotlib.

## Objective
- To introduce basic image processing techniques.
- To understand image loading, visualization, color channel separation, grayscale conversion, and binary thresholding.

## Task Breakdown

### 1. Image Loading and Display
- **Libraries Used:** `cv2` (OpenCV), `matplotlib.pyplot`.
- **Process:**
  - Load an image from a specified path using OpenCV.
  - Check if the image loads successfully.
  - Convert the image from BGR (OpenCV default) to RGB for correct display in Matplotlib.
  - Display the original image using Matplotlib.

### 2. Color Channel Separation
- **Process:**
  - Split the loaded image into its Blue, Green, and Red channels using `cv2.split()`.
  - Display each channel as a grayscale image to visualize the intensity of each color component.

### 3. Grayscale Conversion
- **Process:**
  - Convert the original color image to grayscale using `cv2.cvtColor()` with the `cv2.COLOR_BGR2GRAY` flag.
  - Display the grayscale image using Matplotlib.

### 4. Binary Thresholding
- **Process:**
  - Apply a binary threshold to the grayscale image using `cv2.threshold()`.
  - Pixels above the threshold (127) are set to 255 (white), others to 0 (black).
  - Display the resulting binary image.

## Code Structure
- Each step is implemented in a separate code cell for clarity and modularity.
- Comments are provided throughout the code to explain each operation and its purpose.

## Expected Outcomes
- **Original Image:** Visual confirmation of successful image loading and correct color representation.
- **Color Channels:** Understanding of how each color channel contributes to the overall image.
- **Grayscale Image:** Simplified representation of the image, useful for further processing.
- **Binary Image:** Clear separation of foreground and background, foundational for segmentation tasks.

## Requirements
- Python 3.x
- OpenCV (`cv2`)
- Matplotlib

## How to Run
1. Open the notebook in Jupyter or VS Code.
2. Ensure the image path is correct and the image file exists.
3. Run each cell sequentially to observe the outputs and visualizations.

## Notes
- If the image fails to load, check the file path and format.
- You can experiment with different threshold values in the binary thresholding step.

---

**This notebook serves as a foundation for more advanced digital image processing tasks.**
