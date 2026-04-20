# Crop-monitoring-using-computer-vision
Computer Vision System for Crop Monitoring and Disease Detection

## Project Structure
- `app.py`: Main Flask application
- `plant_disease_recog_model_pwp.keras`: Pre-trained disease detection model
- `plant_disease.json`: Disease classification labels
- `requirements.txt`: Python dependencies
- `models/`: Directory for model files
- `static/`: Static assets (CSS, JS, images)
- `templates/`: HTML templates
- `uploadimages/`: Temporary upload directory

## Model Setup

1. **Download the Model**
   - The model file `plant_disease_recog_model_pwp.keras` is already included in the project root

2. **Verify Model Location**
   - The model should be in the project root directory
   - Check using:
     ```bash
     ls plant_disease_recog_model_pwp.keras
     ```

## Installation

1. Install Python dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

1. **Run the Server**
   ```bash
   python app.py
   ```

2. **Access the Application**
   - Open `http://localhost:5000` in your browser
   - Upload plant leaf images for disease detection

## Web Interface Features
- Responsive design using Bootstrap
- Image upload functionality
- Disease prediction results display
- Sample background images included

## File Structure Details
- `static/css/`: Contains Bootstrap and custom styles
- `static/js/`: Contains Bootstrap JavaScript
- `static/images/`: Contains background images and logo
- `templates/home.html`: Main application template
