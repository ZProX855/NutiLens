# NUTRI·LENS — AI Food Nutrition Analyzer

A futuristic, minimalist web app that uses your phone/laptop camera and Claude Vision AI to instantly analyze food nutrition facts based on portion weight.

## Features
- 📷 Live camera capture or photo upload
- ⚖️ Custom portion weight (grams or kilograms)
- 🤖 Claude Vision AI for accurate food identification
- 📊 Full macro breakdown (protein, carbs, fat, fiber)
- 🔬 Micronutrients (sodium, potassium, calcium, iron, vitamins)
- 💧 Water content & glycemic index
- ❤️ Health score ring visualization
- 🏷️ Smart food tags

## Setup

### 1. Install dependencies
```bash
pip install -r requirements.txt
```

### 2. Run the server
```bash
python app.py
```

### 3. Open in browser
```
http://localhost:5000
```

For mobile access on the same WiFi network:
```
http://YOUR_LOCAL_IP:5000
```

## Usage
1. Tap **Camera** to use your device camera, or **Upload** to select a photo
2. Point at your food and tap **Snap** (or just upload the image)
3. Enter the **weight** of your food portion in grams or kg
4. Tap **Analyze Nutrition** — results appear in seconds!

## Notes
- Results are AI estimates based on visual analysis — not a substitute for medical/dietary advice
- Works best with clear, well-lit photos of single food items
- For mixed dishes, the AI will analyze the overall composition
