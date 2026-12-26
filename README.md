<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/deep-khimani/deep-khimani/main/assets/hero-dark.svg">
  <img width="100%" alt="Deep Khimani. Software engineer: satellite ground systems and machine learning." src="https://raw.githubusercontent.com/deep-khimani/deep-khimani/main/assets/hero-light.svg">
</picture>

<br>

I'm a software engineer at **Azista Aerospace** in Hyderabad, where I build PyQt6 interfaces for satellite ground systems. My own projects are in applied machine learning: question answering over documents, computer vision that runs without a GPU, and prediction models tested on data they haven't seen.

I hold a B.Tech in Robotics and Automation from Symbiosis Institute of Technology, Pune. You can reach me at [deepkhimani@gmail.com](mailto:deepkhimani@gmail.com).
<!-- LinkedIn: replace the last sentence above with
You can reach me at [deepkhimani@gmail.com](mailto:deepkhimani@gmail.com) or on [LinkedIn](https://www.linkedin.com/in/YOUR-HANDLE).
-->

## Selected work

### [Mastani.ai](https://github.com/deep-khimani/Mastani.ai-A-RAG-Powered-System-for-Historical-Inquiry)

Answers questions about the history of Pune using source PDFs. The text is split into 1,000-character chunks, embedded and stored in ChromaDB. For each question, the five closest chunks go to Gemini as context for its answer.

`Python` `LangChain` `ChromaDB` `Gemini` `Gradio`

### [Entry and exit counter](https://github.com/deep-khimani/Real-Time-Human-Detection-Pose-Estimation-with-Entry-Exit-Counting)

Counts people crossing a line in a video, on an ordinary laptop CPU. The slow step, detection, runs on one frame in 60. Lightweight trackers follow each person in between, and every path that crosses the line adds to the entry or exit count. A second notebook tracks body and hand pose from a webcam.

`Python` `OpenCV` `MediaPipe` `NumPy`

### [Fake news detection](https://github.com/deep-khimani/Real-Time-Fake-News-Detection-with-NLP-and-Ensemble-ML)

Classifies news headlines as real or fake, including live ones fetched from NewsAPI. Trained on 50,075 headlines from the WELFake dataset, the best of three models is right on 89.6% of the 21,462 it had never seen.

`Python` `scikit-learn` `XGBoost` `NLTK` `Streamlit`

### [DataLens Pro](https://github.com/deep-khimani/DataLens-Pro-An-Auto-EDA-Web-App)

Opens a CSV or Excel file in the browser and shows a preview, summary statistics and interactive charts. Choose one of ten chart types and it offers only the columns that suit it. [Try the live app](https://datalens-pro-an-auto-eda-web-app.onrender.com/) (it can take a minute to wake up).

`Python` `Flask` `pandas` `Chart.js`

## Model results

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/deep-khimani/deep-khimani/main/assets/results-dark.svg">
  <img width="100%" alt="Accuracy on held-out data. Fake news: random forest 89.6%, logistic regression 89.5%, XGBoost 86.1%, against 51.0% for always guessing the commonest class. Speech emotion: SVM 78.9%, XGBoost 71.3%, logistic regression 69.6%, k-nearest neighbours 61.4%, neural network 57.3%, against 29.8%." src="https://raw.githubusercontent.com/deep-khimani/deep-khimani/main/assets/results-light.svg">
</picture>

Accuracy on held-out data, as recorded in the [fake news](https://github.com/deep-khimani/Real-Time-Fake-News-Detection-with-NLP-and-Ensemble-ML/blob/main/Fake_News_Detection.ipynb) and [speech emotion](https://github.com/deep-khimani/Comparative-Analysis-of-ML-Algorithms-for-Speech-Emotion-Recognition-Using-MFCC-Features) notebooks.

## More projects

- **[Food delivery ETA](https://github.com/deep-khimani/Food-Delivery-ETA-Prediction-Analysis-Visualization-and-Modeling)** predicts delivery time from distance, traffic, weather and vehicle. Built on 45,593 orders, it is off by 3.3 minutes on average for orders held back for testing (R² 0.80).
- **[Speech emotion recognition](https://github.com/deep-khimani/Comparative-Analysis-of-ML-Algorithms-for-Speech-Emotion-Recognition-Using-MFCC-Features)** compares classifiers on audio features from the RAVDESS recordings.
- **[GenAI Risk Mirror](https://github.com/deep-khimani/GenAI-Risk-Mirror-Smart-Risk-Assessment-for-Health-Finance)** turns a health or finance questionnaire into a written report with AI21's Jamba model and exports it as a PDF.
- **[Uber trips, 2016](https://github.com/deep-khimani/A-Predictive-Analysis-of-Uber-s-2016-Ride-Hailing-Data)** explores a year of trips by hour, weekday and purpose.

## Tools

| Area | What I use |
|:--|:--|
| **Interfaces** | PyQt6, Flask, Streamlit, Gradio |
| **Machine learning** | scikit-learn, XGBoost, NLTK, librosa |
| **LLM applications** | LangChain, ChromaDB, Gemini API, AI21 |
| **Computer vision** | OpenCV, MediaPipe |
| **Data** | pandas, NumPy, Matplotlib, Seaborn, Plotly |

<br>

<sub>The plot at the top is a simulated 550 km satellite pass as seen from Hyderabad: horizon at the edge, straight up at the centre, one dot per minute.</sub>
