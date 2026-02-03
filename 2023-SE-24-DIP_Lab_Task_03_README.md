# 2023-SE-24-DIP_Lab_Task_03: Display RGB Components, Grayscale, and Binary Image

This README provides a comprehensive explanation for the notebook **2023-SE-24-DIP_Lab_Task_03.ipynb**, describing its objectives, step-by-step procedures, and expected outcomes. The notebook demonstrates how to read a colored image and visualize its RGB components, convert it to grayscale, and then to a binary image using Python and OpenCV.

## Objective
- To read a colored image and display its Red, Green, and Blue components separately.
- To convert the image into Grayscale.
- To convert the Grayscale image into a Binary image.

## Task Breakdown

### 1. Import Required Libraries
- **Libraries Used:**
  - `cv2` (OpenCV): For image processing operations.
  - `matplotlib.pyplot`: For image visualization.

### 2. Image Loading
- **Process:**
  - Load the image file (`Coin.jpg`) using OpenCV's `cv2.imread()`.

### 3. Color Space Conversion
- **Process:**
  - Convert the image from BGR (OpenCV default) to RGB using `cv2.cvtColor()` for correct color display in Matplotlib.

### 4. RGB Channel Separation
- **Process:**
  - Split the RGB image into its Red, Green, and Blue components using `cv2.split()`.
  - Each channel is visualized separately to show the intensity distribution of each color.

### 5. Grayscale Conversion
- **Process:**
  - Convert the original image to grayscale using `cv2.cvtColor()` with the `cv2.COLOR_BGR2GRAY` flag.

### 6. Binary Thresholding
- **Process:**
  - Apply a binary threshold to the grayscale image using `cv2.threshold()`.
  - Pixels above the threshold (127) are set to 255 (white), others to 0 (black).

### 7. Visualization
- **Process:**
  - Display the following images using Matplotlib:
    - Original RGB image
    - Red component
    - Green component
    - Blue component
    - Grayscale image
    - Binary image
  - Each image is shown in a subplot for easy comparison.

## Code Structure
- Each step is implemented in a separate code cell for clarity and modularity.
- Comments are provided throughout the code to explain each operation and its purpose.

## Expected Outcomes
- **Original RGB Image:** Visual confirmation of the input image in correct color format.
- **Red, Green, Blue Components:** Separate visualization of each color channel.
- **Grayscale Image:** Simplified representation of the image, useful for further processing.
- **Binary Image:** Clear separation of foreground and background, foundational for segmentation tasks.

## Requirements
- Python 3.x
- OpenCV (`cv2`)
- Matplotlib

## How to Run
1. Open the notebook in Jupyter or VS Code.
2. Ensure the image file `Coin.jpg` is present in the working directory.
3. Run each cell sequentially to observe the outputs and visualizations.

## Notes
- If the image fails to load, check the file path and format.
- You can experiment with different threshold values in the binary thresholding step.
- The color maps (`Reds`, `Greens`, `Blues`) are used for better visualization of individual channels.

---

**This notebook provides a foundational understanding of color image decomposition and basic image transformations in digital image processing.**
