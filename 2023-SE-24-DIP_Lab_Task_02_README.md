# 2023-SE-24-DIP_Lab_Task_02: Object Counting Using Connected Component Labeling

This README provides a detailed explanation for the notebook **2023-SE-24-DIP_Lab_Task_02.ipynb**, describing its objectives, step-by-step procedures, and expected outcomes. The notebook demonstrates how to count distinct objects in an image using connected component labeling (CCL) in Python with OpenCV and NumPy.

## Objective
- To count the number of distinct objects in a given image.
- To understand image thresholding and connected component labeling techniques.

## Task Breakdown

### 1. Import Required Libraries
- **Libraries Used:**
  - `cv2` (OpenCV): For image processing operations.
  - `numpy`: For numerical operations and array manipulations.
  - `matplotlib.pyplot`: For image visualization.

### 2. Image Loading
- **Process:**
  - Load the image from a specified path using OpenCV.
  - Check if the image loads successfully.

### 3. Grayscale Conversion
- **Process:**
  - Convert the loaded color image to grayscale using `cv2.cvtColor()`.

### 4. Image Thresholding
- **Process:**
  - Apply binary thresholding to the grayscale image using Otsu's method (`cv2.THRESH_BINARY_INV + cv2.THRESH_OTSU`).
  - This separates the objects from the background, making them easier to detect.

### 5. Connected Component Labeling (CCL)
- **Process:**
  - Use `cv2.connectedComponentsWithStats()` to label each connected object in the binary image.
  - The function returns:
    - `num_labels`: Total number of labels (including background).
    - `labels`: Label matrix for each pixel.
    - `stats`: Statistics for each label (bounding box, area, etc.).
    - `centroids`: Centroid coordinates for each label.
  - Subtract 1 from `num_labels` to exclude the background and get the number of objects.

### 6. Visualization
- **Process:**
  - Create a colored map to visualize labeled objects using HSV color space.
  - Set the background to black for clear distinction.
  - Display both the original and labeled images side by side using Matplotlib.

## Code Structure
- Each step is implemented in a separate code cell for clarity.
- Comments are provided throughout the code to explain each operation and its purpose.

## Expected Outcomes
- **Original Image:** Visual confirmation of the input image.
- **Labeled Image:** Each detected object is assigned a unique color, and the total count is displayed.
- **Console Output:** The number of objects detected in the image.

## Requirements
- Python 3.x
- OpenCV (`cv2`)
- NumPy
- Matplotlib

## How to Run
1. Open the notebook in Jupyter or VS Code.
2. Ensure the image path is correct and the image file exists.
3. Run each cell sequentially to observe the outputs and visualizations.

## Notes
- If the image fails to load, check the file path and format.
- You can experiment with different thresholding techniques or connectivity options for CCL.
- The first label (0) is always the background; object counting excludes this.

---

**This notebook demonstrates a fundamental technique for object counting in digital image processing, forming the basis for more advanced analysis and segmentation tasks.**
