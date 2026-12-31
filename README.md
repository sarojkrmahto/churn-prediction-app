# Customer Churn Prediction App

A web application built with **Streamlit** and **TensorFlow** to predict whether a bank customer is likely to churn based on their profile and account details using **neural networks**.

## Live Demo
- **App URL:** [churn-prediction-app](https://churn-prediction-app-ann-based.streamlit.app)

## Features
- Interactive web interface built with **Streamlit**
- Real-time churn prediction using a trained deep learning model (`model.h5`)
- Automatic preprocessing of inputs using saved encoders using **Label Encoder** and **One Hot Encoder** and a scaler using **Standard Scaler**

## Input Features
The app accepts the following customer details:
- **Geography** (categorical)
- **Gender** (categorical)
- **Age** (18–92)
- **Credit Score**
- **Balance**
- **Estimated Salary**
- **Tenure** (0–10 years)
- **Number of Products** (1–4)
- **Has Credit Card** (0 = No, 1 = Yes)
- **Is Active Member** (0 = No, 1 = Yes)

## Tech Stack
- **Frontend / Deployment:** Streamlit & Streamlit Community Cloud
- **Deep Learning:** TensorFlow
- **Data Processing & ML:** NumPy, Pandas, Scikit-learn
- **Visualization:** Matplotlib, TensorBoard

## Project Structure
```text
churn-prediction-app/
├── app.py                          # Main Streamlit web application
├── Churn_Modelling.csv             # Dataset used for training
├── experiments.ipynb               # Data preprocessing & model training notebook
├── prediction.ipynb                # Notebook for testing predictions
├── model.h5                        # Trained TensorFlow/Keras model
├── label_encoder_gender.pkl        # Saved LabelEncoder for Gender
├── one_hot_encoder_geography.pkl   # Saved OneHotEncoder for Geography
├── scaler.pkl                      # Saved feature scaler
├── requirements.txt                # Python dependencies
└── README.md
```

## Run Locally

1. **Clone the repository**
   ```bash
   git clone [https://github.com/sarojkrmahto/churn-prediction-app.git](https://github.com/sarojkrmahto/churn-prediction-app.git)
   cd churn-prediction-app
   ```
2. **Create and activate a virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate      # On Windows: venv\Scripts\activate
   ```
3. **Install dependencies**
   ```Bash
   pip install -r requirements.txt
   ```
4. **Run the Streamlit app**
   ```Bash
   streamlit run app.py
   ```
   
## License
This project is licensed under the **GNU General Public License** — see the `LICENSE` file for details.
