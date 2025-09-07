# Invoice Information Extraction System

## Objective
This project aims to build a scalable system that extracts structured data from invoice documents in image or PDF format. The system can extract fields such as invoice number, invoice date, and line items. Additional fields can be added by updating configurations or retraining models with minimal effort.

## Approach Overview
Two methods are implemented for extracting information:

### Method 1: OCR Extraction Using DocTR and Regular Expressions
- Uses DocTR for OCR with a PyTorch backend.
- Applies rule-based parsing using customizable regular expressions.
- Suitable for clean, structured invoice templates.
- No training required.
- Link to code: [Method 1 - Using docTR.ipynb](https://colab.research.google.com/drive/1ClXR4eoTF2UF-DnkVqf7jQIBVXGpuPGu?usp=sharing)

### Method 2: YOLOv5 Object Detection with OCR Post-processing
- Uses YOLOv5 for object detection of invoice fields.
- Uses pytesseract for OCR on detected regions.
- Suitable for complex and variable layouts.
- Requires annotated dataset and training.
- Link to code: [Method 2 - Using YOLOv5.ipynb](https://colab.research.google.com/drive/1dtMiOZTu1Dy9YJvCTK3xl585zzLbxMon?usp=sharing)

## Tools and Libraries
- DocTR, PyTorch, and OpenCV
- pytesseract for OCR
- pdf2image for PDF conversion
- Pandas and JSON for data processing

## Dataset
The YOLOv5 model was trained on a Kaggle dataset called "High Quality Invoice Images for OCR" by Osama Hosam Abdellatif with real-world invoice images and annotations.

## How to Use
1. Clone the repository.
2. Install required dependencies (see `requirements.txt` if available).
3. Run either notebook in Google Colab for a step-by-step execution.
4. For local execution, ensure the environment matches dependencies and input document paths.

## Extensibility
- Add new regex patterns to extract additional fields in Method 1.
- Extend YOLOv5 training to new field classes in Method 2.
- Integrate the pipeline into larger systems or web apps as needed.

## License
Specify your license here.

---

Feel free to customize this README further to suit your project's details and share it with your GitHub repository.
