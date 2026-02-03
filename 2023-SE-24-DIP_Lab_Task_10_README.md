# 2023-SE-24-DIP_Lab_Task_10: Image Compression Using Huffman Coding and JPEG-like DCT

This README provides a comprehensive explanation for the notebook **2023-SE-24-DIP_Lab_Task_10.ipynb**, describing its objectives, step-by-step procedures, and expected outcomes. The notebook demonstrates image compression using Huffman coding and JPEG-like DCT quantization, and evaluates compression quality using standard metrics in Python, OpenCV, and NumPy.

## Objective
- To implement and compare Huffman coding and JPEG-like DCT-based image compression.
- To evaluate compression performance using metrics such as Compression Ratio, MSE, PSNR, and Rate Distortion.

## Task Breakdown

### 1. Import Required Libraries
- **Libraries Used:**
  - `cv2` (OpenCV): Image processing operations.
  - `numpy`: Numerical operations.
  - `heapq`, `math`, `collections.Counter`: Huffman coding and metrics.
  - `matplotlib.pyplot`: Visualization.

### 2. Huffman Coding
- **Process:**
  - Flatten the grayscale image and count pixel frequencies.
  - Build a Huffman tree using a priority queue.
  - Generate binary codes for each pixel value.
  - Calculate the total number of encoded bits for the compressed image.

### 3. JPEG-like DCT Compression
- **Process:**
  - Pad the image to a multiple of 8 for block processing.
  - Subtract 128 from pixel values for DCT centering.
  - Apply 2D DCT to each 8x8 block.
  - Quantize DCT coefficients using a standard quantization matrix scaled by quality factor.
  - Dequantize and apply inverse DCT to reconstruct the image.
  - Remove padding and clip values to valid range.

### 4. Compression Metrics
- **Process:**
  - **MSE (Mean Squared Error):** Measures average squared difference between original and compressed images.
  - **PSNR (Peak Signal-to-Noise Ratio):** Evaluates quality of compressed image.
  - **Compression Ratio:** Ratio of original size (in bits) to compressed size (in bits).
  - **Rate Distortion:** Bits per pixel in the compressed image.

### 5. Visualization
- **Process:**
  - Display original and compressed images side by side using Matplotlib.
  - Print calculated metrics for analysis.

## Code Structure
- Classes and functions are defined for Huffman tree construction, code generation, DCT compression, and metric calculation.
- Each step is implemented in a separate code cell for clarity and modularity.
- Comments are provided throughout the code to explain each operation and its purpose.

## Expected Outcomes
- **Compressed Image:** Visual confirmation of compression effectiveness.
- **Metrics:** Quantitative assessment of compression quality and efficiency.
- **Comparison:** Understanding of trade-offs between Huffman and DCT-based compression.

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
- You can experiment with different quality factors for JPEG compression.
- Huffman coding is lossless, while JPEG-like DCT is lossy but more efficient for natural images.

---

**This notebook provides hands-on experience with image compression algorithms and quality assessment in digital image processing.**
