# Rice Plant Pests and Diseases Detection

A web app that automatically detects pests and diseases on rice plants using a YOLOv11 model and the Streamlit framework.

## 📌 Description

This app was built to help farmers, agricultural extension workers, and researchers identify pest and disease attacks on rice plants early. Upload an image of a rice plant's leaf or another part of the plant, and the system will process it and show the detected pest or disease along with its confidence score.

## 🚀 Key Features

- Upload rice plant images directly from your device
- Automatic detection of 4 target classes:
  - Rice Leaf Folder
  - Bacterial Leaf Blight
  - Blast
  - Stem Borer
- Adjustable confidence threshold to filter predictions
- Option to show or hide bounding boxes
- Download the detection result (annotated image)

## 🖼️ Live App

The app is publicly available at:

🔗 [https://riceplant-pests-diseases-detection.streamlit.app/](https://riceplant-pests-diseases-detection.streamlit.app/)

## 🛠️ Tech Stack

- Python
- Streamlit
- OpenCV
- Pillow (PIL)
- Ultralytics YOLOv11

## 📂 Project Structure

```
├── deteksi_padi.py     # Main Streamlit script
├── requirements.txt    # pip dependencies
├── packages.txt        # System dependencies (for Streamlit Cloud deployment)
├── README.md           # This project description
├── best.pt             # Trained YOLOv11 model
```

## ✅ Running Locally

1. Clone the repository:
	```bash
	git clone https://github.com/cabbbbsss/riceplant-pests-diseases-detection
	cd riceplant-pests-diseases-detection
	```

2. Create a virtual environment (optional):
	```bash
	python -m venv venv
	source venv/bin/activate  # Windows: venv\Scripts\activate
	```

3. Install dependencies:
	```bash
	pip install -r requirements.txt
	```

4. Run the app:
	```bash
	streamlit run deteksi_padi.py
	```

## 📈 Dataset and Model

The YOLOv11 model was trained on combined data from:
- A public Roboflow dataset
- Documentation from the Agricultural Plant Protection Center (Balai Perlindungan Tanaman Pertanian) of Gorontalo Province

The model covers 4 classes and was optimized with hyperparameter tuning for the best accuracy.

## 📃 License

This project was developed for academic research purposes. Please contact the developer for any other use.

email: sbrinaslsbla@gmail.com
