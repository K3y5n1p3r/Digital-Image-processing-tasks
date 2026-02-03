# 2023-SE-24-DIP_Lab_Task_12: Image Segmentation Using Thresholding, K-means, and Mean Shift

This README provides a comprehensive explanation for the notebook **2023-SE-24-DIP_Lab_Task_12.ipynb**, describing its objectives, step-by-step procedures, and expected outcomes. The notebook demonstrates image segmentation using global, local, and adaptive thresholding, as well as clustering-based methods (K-means and Mean Shift) in Python with scikit-image and scikit-learn.

## Objective
- To segment images using multiple thresholding techniques and clustering algorithms.
- To compare the effectiveness of each segmentation method.

## Task Breakdown

### 1. Import Required Libraries and Load Image
- **Libraries Used:**
  - `matplotlib.pyplot`: Visualization.
  - `skimage.io`, `skimage.color`, `skimage.filters`, `skimage.transform`: Image loading, color conversion, filtering, resizing.
  - `sklearn.cluster`: KMeans and MeanShift clustering.
  - `numpy`: Numerical operations.
- **Process:**
  - Load a color image (`image Alpha.jpeg` or sample image).
  - Convert to grayscale for thresholding and clustering.

### 2. Global Thresholding (Otsu's Method)
- **Process:**
  - Apply Otsu's method to determine a global threshold.
  - Binarize the image using the computed threshold.
  - Display the result.

### 3. Local Thresholding
- **Process:**
  - Use `threshold_local` with a block size (e.g., 51) and offset to compute local thresholds.
  - Binarize the image using the local threshold map.
  - Display the result.

### 4. Adaptive Thresholding
- **Process:**
  - Use `threshold_local` with a block size and zero offset for adaptive thresholding.
  - Binarize the image using the adaptive threshold map.
  - Display the result.

### 5. K-means Clustering Segmentation
- **Process:**
  - Flatten the grayscale image and convert to float.
  - Apply K-means clustering for k=2, k=3, and k=4 clusters.
  - Reshape cluster labels to image dimensions and display segmented images for each k.

### 6. Mean Shift Clustering Segmentation
- **Process:**
  - Reshape the color image to a list of pixels and normalize values.
  - Estimate bandwidth for Mean Shift clustering.
  - Apply Mean Shift clustering and reshape labels to image dimensions.
  - Display the segmented image.

## Code Structure
- Each segmentation method is implemented in a separate code cell for clarity and modularity.
- Comments are provided throughout the code to explain each operation and its purpose.

## Expected Outcomes
- **Segmented Images:** Visual understanding of how each method partitions the image.
- **Comparison:** Ability to compare the strengths and weaknesses of thresholding and clustering-based segmentation.
- **Parameter Effects:** Experimentation with block size, offset, and number of clusters for optimal results.

## Requirements
- Python 3.x
- scikit-image
- scikit-learn
- NumPy
- Matplotlib

## How to Run
1. Open the notebook in Jupyter or VS Code.
2. Ensure the image file (`image Alpha.jpeg` or `image22.jpeg`) is present in the working directory, or use the sample image provided.
3. Run each cell sequentially to observe the outputs and visualizations.
4. Adjust parameters (block size, offset, k, bandwidth) to experiment with segmentation quality.

## Notes
- If the image fails to load, check the file path and format.
- K-means and Mean Shift clustering can be applied to grayscale or color images for different segmentation effects.
- Thresholding is fast and effective for simple images; clustering is more robust for complex scenes.

---

**This notebook provides hands-on experience with advanced image segmentation techniques in digital image processing.**
