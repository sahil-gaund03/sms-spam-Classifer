<h1> SMS Spam Detection </h1>
SMS Spam Detection using Machine Learning
This project implements a binary classification model to detect whether a text message is Spam or Ham (legitimate). It utilizes Natural Language Processing (NLP) techniques and Machine Learning algorithms to analyze message content and predict its category.

🚀 Project Overview
The workflow of this project includes:

Data Cleaning: Handling missing values, removing duplicates, and renaming columns for clarity.

Exploratory Data Analysis (EDA): Visualizing data distribution (Spam vs. Ham) and analyzing message statistics like character, word, and sentence counts.

Text Preprocessing: Tokenization, stop-word removal, and stemming/lemmatization.

Model Building & Evaluation: Training ML models (e.g., Naive Bayes) to classify the processed text.

📊 Dataset Insights
Total Messages: 5,169 unique records.

Imbalanced Data: The dataset is naturally imbalanced with significantly more "Ham" messages (~87%) than "Spam" messages (~13%).

Statistics: * Spam messages generally contain more characters and words compared to Ham messages.

Average character length: ~79 characters.

🛠️ Requirements & Dependencies
To run this notebook, you will need Python installed along with the following libraries:

numpy

pandas

matplotlib

seaborn

nltk (Natural Language Toolkit)

scikit-learn

You can install the dependencies using pip:

Bash
pip install numpy pandas matplotlib seaborn nltk scikit-learn
📖 How to Use
Clone the Repository:

Bash
git clone https://github.com/your-username/sms-spam-detection.git
Dataset: Ensure you have the SMS dataset (e.g., sms1.csv). Update the file path in the pd.read_csv() cell to point to your local file location.

Run the Notebook: Open Sms Spam Dectection ML.ipynb in Jupyter Notebook or Google Colab and run the cells sequentially.

🧠 Model Workflow
Label Encoding: Converted target labels (ham/spam) into numerical format (0/1).

NLP Tokenization: Used nltk.word_tokenize and nltk.sent_tokenize for granular text analysis.

Feature Engineering: Created new features like num_characters, num_words, and num_sentences.

📈 Visualizations
The project includes several plots to understand the data:

Pie Chart: Showing the percentage of Spam vs. Ham.

Histograms: Comparing the length of Spam messages against Ham messages using seaborn.

Author
Sahil First-year student at Elphinstone College, Mumbai IBM Certified in Python for Data Science & AI

Note: This project was developed as part of a focus on Applied & Generative AI and NLP with Python
