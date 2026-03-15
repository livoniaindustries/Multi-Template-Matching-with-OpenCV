# Multi Template Matching with OpenCV

This project demonstrates **multi-template matching using OpenCV in Python**.  
It detects multiple occurrences of a template inside an image and removes duplicate detections using **Non-Maximum Suppression (NMS)**.

---

## Features

- Detect multiple instances of a template in an image
- Uses OpenCV template matching
- Applies Non-Maximum Suppression (NMS) to remove overlapping detections
- Displays detections **before and after NMS**

---

## Installation

Create a virtual environment:

```bash
python -m venv venv
```
Activate the environment.
```
```
Windows
```
venv\Scripts\activate
```
macOS / Linux
```
source venv/bin/activate
```
Install dependencies:
```
pip install opencv-python numpy imutils
```
Run the script with an input image and template image:
```
python multi_template_matching.py --image images/8_diamonds.png --template images/diamonds_template.png
```
