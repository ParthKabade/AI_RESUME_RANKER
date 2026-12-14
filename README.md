[README.md](https://github.com/user-attachments/files/36339908/README.md)
# AI Resume Ranker

A Flask web application that compares PDF resumes with a job description and ranks them by text similarity and matching skills. It is a lightweight screening aid; its score is based on the text and fixed skill list in this project.

## Features

- Enter a job description and upload multiple PDF resumes.
- Extract text from each PDF with PyPDF2.
- Preprocess text with spaCy by lowercasing, lemmatizing, and removing stop words and non-alphabetic tokens.
- Compare the job description with resumes using TF-IDF vectors and cosine similarity.
- Add a 0.05 score bonus for each matching skill, with the final score capped at 1.0.
- Show resumes in descending score order.
- Save the latest results to `ranking_report.csv` and download that report from the page's `/download` route.

## Technologies

- Python and Flask
- spaCy (`en_core_web_sm` language model)
- scikit-learn (TF-IDF and cosine similarity)
- PyPDF2
- HTML and CSS

## Project structure

```text
.
├── app.py                 # Flask routes, uploads, ranking results, and CSV report
├── utils.py               # PDF extraction, text preprocessing, skills, and ranking
├── requirements.txt       # Python package dependencies
├── resumes/               # Uploaded and sample PDF resumes
├── static/
│   └── style.css          # Page styling
├── templates/
│   └── index.html         # Upload form and ranking results
└── ranking_report.csv     # Latest generated ranking report
```

## Requirements

- Python 3
- The packages listed in `requirements.txt`
- The spaCy English model `en_core_web_sm`

## Setup and run

From the project directory, create and activate a virtual environment if desired, then install the dependencies and language model:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m spacy download en_core_web_sm
```

On Windows, activate the environment with `.venv\Scripts\activate` instead of the `source` command.

Start the application:

```bash
python app.py
```

Open <http://127.0.0.1:5000> in a browser. Enter a job description, select PDF resumes, and submit the form. Use the download link on the results page to download the CSV report.

## How the ranking works

1. The app extracts text from each uploaded PDF.
2. The job description and resume text are lowercased, lemmatized, and filtered through spaCy.
3. `TfidfVectorizer` converts the text into TF-IDF vectors.
4. Cosine similarity between the job description and each resume gives the base score.
5. The app adds `0.05` for each skill shared by the job description and resume, then caps the score at `1.0`.
6. Results are sorted from highest to lowest score and written to `ranking_report.csv`.

The skill matcher uses a fixed list in `utils.py`: Python, Java, C, machine learning, deep learning, NLP, SQL, Flask, Django, data analysis, TensorFlow, Keras, and OpenCV. Scores are heuristic relevance indicators and should not be treated as hiring decisions.

## Author

**Parth Kabade**  

