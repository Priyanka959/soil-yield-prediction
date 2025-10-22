# Soil Yield Prediction: Microbial Insights for Arecanut Trees 🌱🧬

A machine learning application that predicts Arecanut tree yield based on soil health parameters, including microbial, nutritional, and environmental data.

## 🔍 Features

- Interactive web interface built with Streamlit
- Predicts crop yield based on multiple parameters:
  - Soil pH
  - Nutrient levels (N, P, K)
  - Organic matter content
  - Beneficial and harmful microbes
  - Microbial biomass
  - Soil organic carbon
  - Microbial and enzyme activity

## 📋 Prerequisites

- Python 3.10 or higher
- Required Python packages:
  ```
  streamlit
  numpy
  pandas
  scikit-learn
  xgboost
  joblib
  ```

## 🚀 Installation & Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/Priyanka959/soil-yield-prediction.git
   cd soil-yield-prediction
   ```

2. Install required packages:
   ```bash
   pip install streamlit numpy pandas scikit-learn xgboost joblib
   ```

3. Download the model file:
   - Due to size limitations, the model file (`ensemble_model.pkl`) is not included in the repository
   - You can generate the model by running the training script or contact the repository owner for access to the pre-trained model

## 💻 Running the Application

1. Start the Streamlit app:
   ```bash
   streamlit run app1.py
   ```

2. Open your web browser and navigate to the URL shown in the terminal (usually http://localhost:8501)

## 🎯 Using the Application

1. **Predict Crop Yield Tab:**
   - Select Arecanut variety
   - Input soil pH level
   - Enter nutrient values (N, P, K)
   - Specify organic matter content
   - Input microbial parameters
   - View the predicted yield

2. **Model Summary Tab:**
   - View information about the model
   - Understand feature importance

3. **Model Performance Tab:**
   - Check model accuracy metrics
   - View performance visualizations

## 🌟 Features in Detail

### Variety Selection
- Mangala
- SK Local
- Sumangala
- Shreemangala

### Input Parameters
- **Soil pH**: 4.0 to 9.0
- **Nutrients**:
  - Nitrogen (N): 50-200
  - Phosphorus (P): 10-80
  - Potassium (K): 50-200
- **Organic Matter**: 5-30 kg compost
- **Microbes**:
  - Beneficial: 10^7 to 10^9 CFU/g
  - Harmful: 0 to 10^5 CFU/g
- **Microbial Parameters**:
  - Biomass C: 100-400 g/kg
  - Soil Organic Carbon: 0.5-5.0%
  - Activity Levels: High/Moderate/Low
  - Enzyme Activity: High/Moderate/Low

## 🤝 Contributing

Feel free to contribute to this project by:
1. Forking the repository
2. Creating your feature branch
3. Committing your changes
4. Pushing to the branch
5. Creating a new Pull Request

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👥 Authors

- **Priyanka959** - *Initial work*

## 🙏 Acknowledgments

- Thanks to all contributors who helped in data collection and model development
- Special thanks to the agricultural science community for domain expertise