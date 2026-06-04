PROJECT: DeepFake Image Detection System (BSCS-FYP-2026)
DEVELOPER: ZAID AHMED
-----------------------------------------------------------

1. SYSTEM REQUIREMENTS:
- Python 3.9 or higher installed.
- Internet connection (only for the first-time installation).

2. LIBRARIES AND THEIR ROLES:

- streamlit: 
  Used for Web Interface (UI) to upload images and show reports.
  
- Pillow (PIL): 
  Used for Image Processing, Resizing, and Grayscale conversion.
  
- numpy: 
  Used for Mathematical Analysis and calculating Pixel Variance.
  
- opencv-python: 
  Used for Forensic Computer Vision and detecting AI artifacts.
  
- tensorflow: 
  Used for CNN (Convolutional Neural Network) model management.

3. INSTALLATION COMMANDS (Run in CMD):

Step A: Update Pip (Recommended)
python -m pip install --upgrade pip

Step B: Install All Libraries
pip install streamlit Pillow numpy opencv-python tensorflow

4. HOW TO RUN THE SOFTWARE:
- Open Command Prompt (CMD) in the project folder.
- Type the following command and press Enter:

streamlit run app.py

-----------------------------------------------------------