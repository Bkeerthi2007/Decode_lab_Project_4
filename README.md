# AI-Based OCR Text Recognition System

## Project Overview
This project is an AI-based Optical Character Recognition (OCR) system developed using Python, OpenCV, and Tesseract OCR. It extracts text from images through image preprocessing and validates the extracted text using confidence scores.

## Technologies Used
- Python
- OpenCV
- Tesseract OCR
- Pytesseract
- NumPy

## Features
- Image loading and processing
- Grayscale conversion
- Gaussian Blur
- Image deskewing
- Adaptive Thresholding
- Text extraction using Tesseract OCR
- Confidence score calculation
- Validation of extracted text

## Image Processing Steps
1. Load the input image.
2. Convert the image into grayscale.
3. Apply Gaussian Blur to reduce noise.
4. Perform deskewing to correct image alignment.
5. Apply Adaptive Thresholding.
6. Extract text using Tesseract OCR.
7. Calculate confidence scores and validate the results.

## Project Structure
```text
AI_Project_4_OCR_Text_Recognition/
│
├── input_images/
│   └── sample.png
│
├── output/
│   ├── extracted_text.txt
│   └── processed_image.png
│
├── main.py
├── requirements.txt
└── README.md
```

## Sample Output
- Average Confidence: **94.73%**
- Validation: **PASSED**

## How to Run

1. Install Python.
2. Install Tesseract OCR separately.
3. Install the required Python libraries:

```bash
pip install -r requirements.txt
```

4. Run the project:

```bash
python main.py
```

## Output Files
- `extracted_text.txt` – Contains extracted text and confidence results.
- `processed_image.png` – Contains the processed image.

## Author
**Keerthi Reddy**

GitHub: [Bkeerthi2007](https://github.com/Bkeerthi2007)
