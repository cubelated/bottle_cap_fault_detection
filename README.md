# Bottle Cap Fault Detection

A computer vision project for detecting faults in bottle caps using **Python** and **OpenCV**. This project was developed as part of a master’s degree coursework/research project and demonstrates traditional image processing techniques for visual quality inspection.

## Overview

This project detects whether a bottle cap is damaged by analyzing structural line patterns in an image. It uses edge detection and Hough Line Transform to identify horizontal line segments, then checks whether unexpected line positions indicate a possible defect.

The system is designed as a simple rule-based image inspection prototype for bottle cap quality control.

---

## Features

* Bottle cap image loading and resizing
* Gaussian blur preprocessing
* Grayscale image conversion
* Canny edge detection
* Hough Line Transform for line detection
* Horizontal line filtering
* Center-line intersection analysis
* Rule-based fault classification
* Visual debugging windows for:

  * Original image
  * Edge-detected image
  * Detected line image

---

## Project Structure

```text
Bottle-Cap-Fault-Detection/
│
├── bottle_cap.py
├── images/
│   └── img01.png
└── README.md
```

---

## How It Works

The detection pipeline follows these steps:

```text
Input Image
    ↓
Resize Image
    ↓
Gaussian Blur
    ↓
Grayscale Conversion
    ↓
Canny Edge Detection
    ↓
Hough Line Detection
    ↓
Horizontal Line Filtering
    ↓
Center Intersection Analysis
    ↓
Fault Classification
```

The system checks detected horizontal line positions. If unexpected center-line intersections are found outside the expected upper and lower bottle cap partitions, the bottle cap is classified as damaged.

---

## Requirements

Install the required Python packages:

```bash
pip install opencv-python numpy matplotlib
```

---

## Usage

Place the bottle cap image inside the `images/` directory:

```text
images/img01.png
```

Then run:

```bash
python bottle_cap.py
```

---

## Output

The program prints one of the following results:

```text
Bottle is damaged.
```

or:

```text
Bottle is okay.
```

It also displays three visual output windows:

* `original` — the resized input image
* `edges` — the Canny edge detection result
* `lines` — detected horizontal lines and intersection points

---

## Main Techniques Used

### 1. Gaussian Blur

Used to reduce image noise before edge detection.

### 2. Canny Edge Detection

Used to extract the main edge features of the bottle cap.

### 3. Hough Line Transform

Used to detect straight line structures in the cap image.

### 4. Rule-Based Fault Detection

Detected horizontal lines are grouped into expected upper and lower partitions. Any remaining line outside these expected regions is treated as a possible defect.

---

## Example Code Logic

```python
if isFault == True:
    print("Bottle is damaged.")
else:
    print("Bottle is okay.")
```

---

## Limitations

This project is a prototype and uses handcrafted image processing rules. Accuracy may be affected by:

* Lighting conditions
* Image angle
* Background noise
* Bottle cap position
* Image resolution
* Threshold values
* Different bottle cap designs

For production use, the system should be improved with a larger image dataset, automated calibration, and possibly a machine learning or deep learning model.

---

## Technologies Used

* Python
* OpenCV
* NumPy
* Matplotlib

---

## Academic Context

This project was developed as part of a master’s degree project/coursework to explore computer vision techniques for visual defect detection and industrial quality inspection.

---

## Disclaimer

This project is intended for academic and experimental purposes. It is not a production-ready industrial inspection system. Detection performance depends heavily on image quality, camera setup, lighting, and rule calibration.
