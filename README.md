# 🤖 AI Resume Analyzer

🚀 An AI-powered Resume Screening and Ranking System built using Python, Natural Language Processing (NLP), and Machine Learning techniques.

This project analyzes multiple PDF resumes against a given job description, extracts important candidate information, calculates matching scores, and ranks candidates based on their suitability.

## ✨ Features

- 📄 **Multiple Resume Upload:** Upload multiple PDF resumes for analysis.
- 📝 **Resume Text Extraction:** Extract text from PDF resumes using PDFPlumber.
- 🔍 **OCR Support:** Extract text from scanned resumes using Tesseract OCR.
- 🛠️ **Skill Extraction:** Identify relevant technical and professional skills.
- 🎓 **Education Extraction:** Identify candidates' educational qualifications.
- 💼 **Experience Extraction:** Extract relevant work experience.
- 📊 **Resume Matching:** Compare resumes with job descriptions using TF-IDF and Cosine Similarity.
- 🎯 **Matching Score:** Calculate candidate matching scores.
- 🏆 **Candidate Ranking:** Rank candidates based on their final scores.
- ⭐ **Top 3 Candidates:** Identify the top three matching profiles.

## 🧰 Technologies Used

| Technology | Purpose |
|---|---|
| 🐍 Python | Core programming language |
| 🧠 NLP | Resume text analysis |
| 🤖 Scikit-learn | Machine learning techniques |
| 📊 TF-IDF | Text vectorization |
| 📐 Cosine Similarity | Resume similarity calculation |
| 📄 PDFPlumber | PDF text extraction |
| 🔎 Tesseract OCR | Scanned document extraction |
| 🐼 Pandas | Data processing |
| 🎛️ IPyWidgets | Notebook interface |
| ☁️ Google Colab | Development environment |

## ⚙️ How It Works

1. 📥 Upload multiple PDF resumes.
2. 📝 Enter the job description.
3. 🔍 Extract candidate information from resumes.
4. 🛠️ Identify relevant skills, education, and experience.
5. 📊 Compare resumes with the job description.
6. 🎯 Calculate matching scores.
7. 🏆 Rank candidates and display the Top 3 profiles.

## 🧮 Matching Score Calculation

The system uses a weighted scoring approach:

**Final Score = (70% × TF-IDF Similarity) + (30% × Skill Matching Score)**

Candidates are ranked according to their final matching scores.

## 📂 Project Structure

```text
AI-Resume-Analyzer/
│
├── 📓 Resume.ipynb
├── 📖 README.md
└── 📦 requirements.txt
```

## 🚀 How to Run the Project

1. Open `Resume.ipynb` in Google Colab.
2. Install the required Python libraries.
3. Run the notebook cells in sequence.
4. Enter a job description.
5. Upload multiple PDF resumes.
6. View extracted information, matching scores, and candidate rankings.

**Note:** OCR functionality also requires Tesseract and Poppler system installations.

## 🔮 Future Improvements

- 🌐 Develop a professional web interface using Streamlit.
- 🧠 Improve resume parsing and skill extraction.
- 📥 Add downloadable candidate ranking reports.
- 📄 Support additional resume formats.

## 👩‍💻 Author

**Saniya Koyal**

## 📌 Project Note

This project is developed for educational purposes to demonstrate the practical application of Python, NLP, and resume screening techniques.

AI-generated matching scores should support human evaluation, not replace hiring decisions.
