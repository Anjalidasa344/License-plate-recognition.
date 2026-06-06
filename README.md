# License Plate Recognition System 🚗🔍

## Overview

The License Plate Recognition (LPR) System is a computer vision project that automatically detects and recognizes vehicle license plate numbers from images or video streams.

The system uses image processing and Optical Character Recognition (OCR) techniques to identify license plates and extract the alphanumeric characters present on them.

This project is useful for:

- Traffic Monitoring
- Parking Management Systems
- Toll Collection Systems
- Security and Surveillance
- Vehicle Access Control

---

## Features

✅ Automatic license plate detection

✅ Character recognition using OCR

✅ Image preprocessing for improved accuracy

✅ Supports vehicle images and video streams

✅ Displays detected plate numbers

✅ Stores recognition results

---

## Technologies Used

- Python 3
- OpenCV
- NumPy
- EasyOCR / Tesseract OCR
- Matplotlib

---

## Project Structure

```text
License-Plate-Recognition/
│
├── images/                     # Sample vehicle images
├── output/                     # Detected license plate results
├── main.py                     # Main application
├── detect_plate.py             # Plate detection module
├── recognize_plate.py          # OCR recognition module
├── requirements.txt            # Required libraries
└── README.md                   # Project documentation
