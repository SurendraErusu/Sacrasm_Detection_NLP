# sacrasm_server

Setup and Installation

Follow these steps to set up the sarcasm detection server and install all the necessary dependencies:

1. Install Required Libraries
You can install the necessary Python libraries using pip. It is recommended to use a virtual environment to avoid conflicts with other projects.

Option 1: Using requirements.txt
To install all dependencies at once, use the provided requirements.txt file:
pip install -r requirements.txt

Option 2: Manual Installation
Alternatively, you can install the dependencies individually:
pip install streamlit transformers torch shap tensorflow lightgbm numpy matplotlib scikit-learn pickle-mixin transformers-interpret

3. Download Pre-trained Models
Ensure you have the pre-trained models for BERT and LSTM:
The Transformer model (BERT) should be stored in the ./sarcasm_model directory.
The LSTM model should be stored in the ./sarcasm_model_lstm directory.
These models can be trained separately or obtained from the project repository if available.

Running the Server
1. Start the Streamlit Web App
Once the setup is complete and the models are in place, you can start the Streamlit app by running:
streamlit run app.py

This command will start a local server and open the application in your default web browser. The app will provide an input box where users can enter a sentence and click the "Predict" button to classify whether the sentence is sarcastic or not.

2. User Interaction
After the app is running, users can type a sentence into the text area provided in the app.
Once the user clicks the "Predict" button, the app will classify the sentence as either "Sarcastic" or "Not Sarcastic".
The app also includes SHAP visualizations that highlight the important words contributing to the prediction. These visualizations provide an explanation for the model’s decision, showing which words were most influential in determining whether the sentence is sarcastic or not.