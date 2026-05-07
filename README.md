An AI-powered Aircraft Maintenance Prediction Web Application developed using Python, Streamlit, and Machine Learning.
The application predicts aircraft maintenance requirements, tracks expired aircraft components, and displays maintenance history for Airbus and Boeing aircraft.

Features

✅ Airbus and Boeing Dashboard
✅ Aircraft Registration Selection
✅ AI-based Maintenance Prediction
✅ Expired Components Detection
✅ Maintenance History Tracking
✅ Alert & Warning Notifications
✅ Interactive Streamlit User Interface
✅ Background Images on Every Page
✅ Aircraft Data Visualization

Technologies Used
Python
Streamlit
Pandas
NumPy
Scikit-learn
Matplotlib
Pillow (PIL)
Joblib

Project Structure
Aircraft_Maintenance_Project/
│
├── app.py
├── requirements.txt
├── README.md
│
├── data/
│   ├── aircraft_data.csv
│   ├── maintenance_history.csv
│   ├── UI.jpeg
│
├── models/
│   ├── maintenance_model.pkl
│
├── images/
│   ├── airbus.jpg
│   ├── boeing.jpg
│
└── pages/
    ├── dashboard.py
    ├── prediction.py
    ├── history.py
    
Installation
Step 1: Clone the Repository
git clone <repository-url>
Step 2: Open Project Folder
cd Aircraft_Maintenance_Project
Step 3: Install Required Libraries
pip install -r requirements.txt
Run the Application
streamlit run app.py

The application will automatically open in your browser.

Requirements
Create a requirements.txt file with:
streamlit
pandas
numpy
scikit-learn
matplotlib
pillow
joblib

How the System Works
User opens the dashboard.
Select Airbus or Boeing aircraft.
Choose a registered aircraft.
Aircraft flight data is loaded.
Machine learning model analyzes the data.
Maintenance prediction is generated.
Expired components are displayed.
Maintenance history and alerts are shown.
Machine Learning Workflow
Input Features
Flight Hours
Engine Temperature
Fuel Consumption
Pressure Levels
Aircraft Age
Maintenance Frequency
Prediction Output
Maintenance Required
No Maintenance Required
Dashboard Modules
Dashboard Page

Displays:

Airbus and Boeing selection
Aircraft overview
Alerts and notifications
Prediction Page

Displays:

Aircraft maintenance prediction
Prediction probability
Aircraft health condition
Maintenance History Page

Displays:

Previous maintenance records
Repair history
Component replacement details
Expired Components Page

Displays:

Expired aircraft components
Component expiry dates
Critical maintenance alerts
Advantages of the System
Improves aircraft safety
Reduces unexpected failures
Supports predictive maintenance
Saves maintenance time
Reduces maintenance cost
Enhances monitoring efficiency
Future Enhancements
Real-time aircraft monitoring
IoT sensor integration
Cloud database support
Mobile application support
AI chatbot assistant
Email/SMS alert system
Advanced analytics dashboard
Deployment

The project can be deployed using:

Streamlit Community Cloud
Render
Railway
Heroku

Author
Janhvi Bhurley

License
This project is developed for educational and research purposes.
