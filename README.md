# IPL_WIN_PREDICTOR
A Machine Learning web application that predicts the winning probability of IPL teams during the second innings based on the current match situation.

The model is built using Logistic Regression and deployed through an interactive Streamlit web application.

🚀 Features
Predicts win probability for both IPL teams
Takes current score, target, overs, wickets, teams, and venue as inputs
Calculates runs remaining, balls remaining, wickets remaining, CRR, and RRR
Provides real-time probability predictions through a Streamlit interface
🛠️ Tech Stack
Python
Pandas & NumPy – Data preprocessing
Scikit-learn – Machine Learning and Logistic Regression
Streamlit – Web application
Matplotlib – Data visualization
📊 Dataset

The project uses historical IPL match and ball-by-ball datasets (matches.csv and deliveries.csv) for data preprocessing, feature engineering, and model training.

⚙️ How It Works
Historical IPL data is cleaned and processed.
Match features such as runs left, balls left, wickets remaining, CRR, and RRR are generated.
Categorical features such as teams and city are encoded.
A Logistic Regression model is trained using the processed data.
The trained model is integrated with Streamlit to predict winning probabilities.
💻 Run Locally

Clone the repository:

git clone <your-repository-url>
cd ipl-win-predictor

Install dependencies:

pip install -r requirements.txt

Run the application:

streamlit run app.py
📁 Project Structure
├── app.py
├── Ipl_win_predictor.ipynb
├── matches.csv
├── deliveries.csv
├── pipe.pkl
└── requirements.txt
