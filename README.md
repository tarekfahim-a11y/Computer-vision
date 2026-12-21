# Computer Vision Projects

A collection of 10 practical Computer Vision projects implemented in Python using Jupyter Notebooks. The repository explores image processing, feature detection, geometric transformations, object analysis, optical character recognition, crowd analysis, and image classification.

Each notebook focuses on a different application and demonstrates how computer vision techniques can be used to solve practical problems.

## Table of Contents

- [Projects](#projects)
  - [1. Document Scanner](#1-document-scanner)
  - [2. Lane Detection](#2-lane-detection)
  - [3. Panorama Stitcher](#3-panorama-stitcher)
  - [4. Coin Counter](#4-coin-counter)
  - [5. Parking Occupancy Detection](#5-parking-occupancy-detection)
  - [6. Fruit Sizer](#6-fruit-sizer)
  - [7. HDR Fusion](#7-hdr-fusion)
  - [8. Arabic OCR Reader](#8-arabic-ocr-reader)
  - [9. Hajj Crowd Density Analysis](#9-hajj-crowd-density-analysis)
  - [10. Medical Screening Classifier](#10-medical-screening-classifier)
- [Technologies](#technologies)
- [How to Run](#how-to-run)
- [Repository Structure](#repository-structure)
- [Notes](#notes)
- [Author](#author)

---

## Projects

### 1. Document Scanner

**Notebook:** [`1_document_scanner.ipynb`](1_document_scanner.ipynb)

This project turns a photograph of a physical document into a clean, scan-like image.

**What it does**
- Processes an input image to locate the document.
- Identifies the document's boundary and corner points.
- Corrects perspective so the document appears front-facing.
- Applies image enhancement to improve readability.

**Computer Vision concepts**
- Image preprocessing and edge detection.
- Contour detection and corner identification.
- Perspective transformation (homography).
- Thresholding and image enhancement.

**Expected output:** A perspective-corrected document image with an enhanced, scanner-style appearance.

### 2. Lane Detection

**Notebook:** [`2_lane_detector.ipynb`](2_lane_detector.ipynb)

This project identifies lane markings in road imagery or video. It demonstrates a basic driver-assistance computer vision task by detecting lane boundaries and visualizing them on the road scene.

**What it does**
- Prepares road frames for lane analysis.
- Focuses processing on the relevant road region.
- Detects candidate lane markings.
- Estimates and displays lane lines on the original frame.

**Computer Vision concepts**
- Image color and edge processing.
- Region of Interest (ROI) masking.
- Hough Line Transform.
- Lane-line estimation and visualization.

**Included output:** [`2_lane_detector_result_video.mp4`](2_lane_detector_result_video.mp4)

### 3. Panorama Stitcher

**Notebook:** [`3_panorama_stitcher.ipynb`](3_panorama_stitcher.ipynb)

This project combines overlapping photographs to create a wider panoramic image.

**What it does**
- Finds visual features in the input images.
- Matches corresponding features between images.
- Estimates the geometric relationship between images.
- Warps and combines the images into a panorama.

**Computer Vision concepts**
- Feature detection and description.
- Feature matching.
- Homography estimation.
- RANSAC-based outlier rejection.
- Image warping and stitching.

**Expected output:** A single panoramic image assembled from multiple overlapping images.

### 4. Coin Counter

**Notebook:** [`4_coin_counter.ipynb`](4_coin_counter.ipynb)

This project analyzes an image containing coins and uses their visual properties to identify and count them.

**What it does**
- Preprocesses the image to make coin detection easier.
- Detects coin-shaped regions.
- Measures relevant geometric properties.
- Uses the detected coins to produce a count and, where supported by the notebook's classification logic, a value estimate.

**Computer Vision concepts**
- Image filtering and thresholding.
- Shape and circle detection.
- Contour analysis.
- Geometric measurement and object counting.

**Expected output:** An image showing detected coins and the resulting count or value calculation.

### 5. Parking Occupancy Detection

**Notebook:** [`7_parking_occupancy.ipynb`](7_parking_occupancy.ipynb)

This project analyzes parking areas to determine which parking spaces are occupied and which are available.

**What it does**
- Uses a parking-area image or video as input.
- Examines defined parking-space regions.
- Evaluates visual information in each region.
- Displays occupancy status for the parking spaces.

**Computer Vision concepts**
- Image preprocessing.
- Region-based image analysis.
- Feature or pixel-based occupancy assessment.
- Visual status classification.

**Expected output:** A visualization of parking spaces indicating occupied and available spots.

### 6. Fruit Sizer

**Notebook:** [`8_fruit_sizer.ipynb`](8_fruit_sizer.ipynb)

This project applies computer vision to estimate the physical size of fruit from images.

**What it does**
- Processes an image containing fruit.
- Separates the fruit from its background.
- Identifies the fruit's boundaries.
- Uses image measurements and a reference scale, when provided, to estimate physical dimensions.

**Computer Vision concepts**
- Image segmentation and thresholding.
- Contour detection.
- Geometric measurement.
- Pixel-to-real-world scale conversion.

**Expected output:** A visualization of detected fruit with estimated size measurements.

### 7. HDR Fusion

**Notebook:** [`10_hdr_fusion.ipynb`](10_hdr_fusion.ipynb)

This project explores High Dynamic Range (HDR) imaging by combining photographs captured at different exposure levels.

**What it does**
- Takes multiple images of the same scene with different exposures.
- Aligns or prepares the exposure images for merging.
- Combines exposure information to preserve details in bright and dark regions.
- Produces an HDR result and a viewable tone-mapped image.

**Computer Vision concepts**
- Exposure bracketing.
- Image alignment.
- HDR image merging.
- Tone mapping.

**Expected output:** An HDR image intended to retain more scene detail across a wider range of brightness levels.

### 8. Arabic OCR Reader

**Notebook:** [`Project14_Arabic_OCR_Reader.ipynb`](Project14_Arabic_OCR_Reader.ipynb)

This project focuses on recognizing Arabic text from images using Optical Character Recognition (OCR) techniques.

**What it does**
- Processes images containing Arabic writing.
- Prepares text regions or characters for recognition.
- Applies the recognition approach implemented in the notebook.
- Produces predicted Arabic text for the input.

**Computer Vision and machine learning concepts**
- Image preprocessing for text recognition.
- Character or text-region segmentation, where used.
- OCR and Arabic character recognition.
- Model training or inference, depending on the notebook workflow.

**Expected output:** Recognized Arabic text from the supplied image.

### 9. Hajj Crowd Density Analysis

**Notebook:** [`Project17_Hajj_Crowd_Density.ipynb`](Project17_Hajj_Crowd_Density.ipynb)

This project applies computer vision to crowd imagery in a Hajj-related setting, with the goal of analyzing crowd density.

**What it does**
- Processes crowd images or other input data used by the notebook.
- Applies the implemented crowd-analysis method.
- Produces a visual or numerical representation of crowd density.

**Computer Vision concepts**
- Crowd-image analysis.
- Density estimation or crowd-related visual analysis.
- Image-based model inference and result visualization.

**Expected output:** A crowd-density analysis result for the provided input. The exact output format depends on the model and visualization implemented in the notebook.

### 10. Medical Screening Classifier

**Notebook:** [`Project18_Medical_Screening_Classifier.ipynb`](Project18_Medical_Screening_Classifier.ipynb)

This project explores image classification for a medical-screening task. It uses a machine learning model to classify the supplied medical images according to the categories defined by the project.

**What it does**
- Loads and prepares the medical image data.
- Applies the notebook's classification model.
- Evaluates predictions using classification metrics.
- Presents model performance and, where implemented, visual explanations.

**Machine learning concepts**
- Image classification.
- Model training and evaluation.
- Confusion matrix and classification metrics.
- Sensitivity and specificity.
- ROC/precision-recall analysis and model interpretability, where included.

**Expected output:** Predicted class labels and evaluation results. This project is educational and is not a substitute for professional medical diagnosis.

---

## Technologies

The repository is based on Python and Jupyter Notebooks. Depending on the project, the notebooks may use:

- **Python** – Main programming language.
- **Jupyter Notebook** – Interactive development and experimentation.
- **OpenCV** – Image processing and computer vision operations.
- **NumPy** – Numerical operations and array processing.
- **Matplotlib** – Image and result visualization.
- **scikit-image / scikit-learn** – Image processing or machine learning utilities, where required.
- **TensorFlow / Keras or PyTorch** – Deep learning workflows, where required.

The exact dependencies vary between notebooks. Refer to the imports and setup cells at the beginning of each notebook before running it.

## How to Run

### Option 1: Google Colab

Google Colab is a convenient way to run the notebooks without setting up a local Python environment.

1. Open the [repository on GitHub](https://github.com/tarekfahim-a11y/Computer-vision).
2. Open the notebook you want to run.
3. Download the `.ipynb` file, or open it in Colab if the option is available.
4. In Google Colab, select **File → Upload notebook** if you downloaded it.
5. Run the notebook cells in order.
6. Upload or mount any required images, videos, or datasets when prompted.
7. Install any additional packages specified in the notebook.

### Option 2: Run Locally

**1. Clone the repository**

```bash
git clone https://github.com/tarekfahim-a11y/Computer-vision.git
cd Computer-vision
```

**2. Create and activate a virtual environment (recommended)**

Windows:

```bash
python -m venv venv
venv\Scripts\activate
```

Linux / macOS:

```bash
python3 -m venv venv
source venv/bin/activate
```

**3. Install Jupyter Notebook**

```bash
pip install notebook
```

**4. Install the dependencies**

Install the libraries required by the notebook you intend to run. For example, if the notebook imports OpenCV and the other common libraries:

```bash
pip install opencv-python numpy matplotlib scikit-image scikit-learn
```

Deep-learning notebooks may require additional frameworks and compatible versions. Follow the setup instructions inside the relevant notebook.

**5. Start Jupyter Notebook**

```bash
jupyter notebook
```

Open the desired `.ipynb` file in the browser and execute its cells from top to bottom.

## Repository Structure

```text
Computer-vision/
│
├── 1_document_scanner.ipynb
├── 2_lane_detector.ipynb
├── 2_lane_detector_result_video.mp4
├── 3_panorama_stitcher.ipynb
├── 4_coin_counter.ipynb
├── 7_parking_occupancy.ipynb
├── 8_fruit_sizer.ipynb
├── 10_hdr_fusion.ipynb
├── Project14_Arabic_OCR_Reader.ipynb
├── Project17_Hajj_Crowd_Density.ipynb
├── Project18_Medical_Screening_Classifier.ipynb
│
└── README.md
```

## Notes

- Each notebook is a separate project and can be explored independently.
- Some projects require input images, videos, datasets, or pretrained model files. Make sure the required files are available before running the notebook.
- File paths may need to be adjusted depending on whether the notebook is running in Google Colab or locally.
- Install the dependencies required by the specific notebook rather than assuming every project uses the same environment.
- Results depend on the input data and the implementation in each notebook.

## Author

**Tarek Fahim**

- GitHub: [@tarekfahim-a11y](https://github.com/tarekfahim-a11y)
- Repository: [Computer Vision Projects](https://github.com/tarekfahim-a11y/Computer-vision)

---

If you find this repository useful, feel free to ⭐ star it!
