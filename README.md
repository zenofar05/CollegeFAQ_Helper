# 🎓 College FAQ Helper

A simple web-based application designed to help college students find answers to frequently asked questions using approved college information.

**Project Status:** Learning and Building 🚧

---

## 📌 About the Project

College FAQ Helper is a student-support application that aims to provide quick and reliable answers to common college-related questions.

Instead of repeatedly visiting the college office to clarify basic doubts, students can enter their questions and receive relevant information from an approved FAQ document.

The project uses Python and Flask for the web application, with AI integration planned to improve the answering process.

---

## 🎯 Objectives

- Provide quick answers to common student questions.
- Reduce repetitive enquiries to college office staff.
- Use approved college information as the answer source.
- Display the relevant FAQ heading for transparency.
- Provide fallback answers when AI services are unavailable.

---

## ✨ Planned Features

- Student question input.
- FAQ section matching.
- AI-generated answers based only on relevant FAQ content.
- Displaying the FAQ source heading.
- Handling unknown questions.
- Fallback responses when AI is unavailable.
- Application health checking.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web framework |
| HTML | Web page structure |
| CSS | Page styling |
| Gemini API | AI integration |
| Git and GitHub | Version control |

---

## 📂 Project Structure

```text
CollegeFAQ_Helper/
│
├── app.py
├── ask_gemini.py
├── day4/
│   └── faq.md
├── docs/
│   ├── ai-use.md
│   ├── intent.md
│   ├── requirements.md
│   ├── team.md
│   ├── units.md
│   └── design.md
├── static/
│   └── style.css
├── templates/
│   └── index.html
├── requirements.txt
└── README.md
```

---

## 🔄 Application Workflow

1. Student opens the College FAQ Helper.
2. Student enters a question.
3. Flask server receives the question.
4. The system searches for a matching FAQ section.
5. AI uses the relevant FAQ content to prepare an answer.
6. The application displays the answer along with its source.

If no matching FAQ section is found, the application provides an appropriate unknown-question response.

---

## 🚀 Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/zenofar05/CollegeFAQ_Helper.git
```

### 2. Navigate to the project

```bash
cd CollegeFAQ_Helper
```

### 3. Create a virtual environment

```bash
python3 -m venv .venv
```

### 4. Activate the virtual environment

```bash
source .venv/bin/activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the application

```bash
python3 app.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000/
```

---

## 🔐 Security

- API keys must be stored in environment variables.
- Never expose API keys in source code.
- Never upload `.env` files containing secrets to GitHub.

---

## 📈 Future Improvements

- Improve FAQ search accuracy.
- Add better question understanding.
- Improve the user interface.
- Add automated testing.
- Improve AI failure handling.

---

## 👩‍💻 Development

This project is being developed as a learning project to understand Python, Flask, AI integration, documentation, testing and GitHub workflows.

---

**College FAQ Helper – Making college information easier to access.**