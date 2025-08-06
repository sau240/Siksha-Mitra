Siksha Mitra — Offline AI Tutor using Gemma
An offline multilingual AI tutor powered by Gemma LLM, designed for low-connectivity rural environments. Built to assist kids with math/science learning through images, voice, and interactive prompts.

**Table of Contents:-**
- Overview
- Features
- Project Structure
- Setup Instructions
- Working Commands

**How it Works:- **
- Tech Stack
- License
- Acknowledgements

**Overview:-**
- This project uses the lightweight gemma:2b LLM locally (via Ollama), to provide AI-based tutoring features without internet access. It supports:
- Text-based Q&A
- Image-based diagram explanation (OCR)
- Voice-controlled language switching
- Contextual conversation history (MongoDB)
- Structured responses (ideal for kids)
- Multi-language support (English, Hindi, Marathi, Gujarati, Russian, Bhojpuri)


| Feature              | Description                                                             |
| -------------------- | ----------------------------------------------------------------------- |
| Text Input           | User asks a question via text                                           |
| Image Input          | Upload blackboard/book images for explanation via OCR                   |
| Voice-Based Language | Commands like "Bhasha Badlo to Hindi" switch the response language      |
| Quiz Mode            | Asks for MCQs or riddles on specific topics                             |
| Contextual Memory    | Stores previous interactions in MongoDB for continued conversation flow |
| Multilingual Support | Gemma gives responses in multiple languages based on user preference    |


Project Structure
│
├── static/                     # CSS and static files
├── templates/                  # HTML templates (index.html)
├── venv/                       # Python virtual environment
├── app.py                      # Main Flask application
├── requirements.txt            # Python dependencies
└── README.md                   # This documentation

**Setup Instructions**
_Clone the Repository_

git clone https://github.com/sau240/Siksha-Mitra
cd Siksha-Mitra

**Set up Virtual Environment**

python -m venv venv
venv\Scripts\activate       # On Windows
source venv/bin/activate    # On Linux/macOS

**Install Dependencies**

pip install -r requirements.txt
Install Tesseract OCR
Download from: https://github.com/tesseract-ocr/tesseract


**Update this line in app.py with your install path:**

1.) pytesseract.pytesseract.tesseract_cmd = r'C:\Program Files\Tesseract-OCR\tesseract.exe'
    Run Ollama + Gemma

2.) ollama run gemma:2b
    Start the Flask Server

3.) python app.py


| Command                                            | Description                                                  |
| -------------------------------------------------- | ------------------------------------------------------------ |
| `git init`                                         | Initializes a new Git repository                             |
| `git remote add origin <url>`                      | Connects local repo to GitHub                                |
| `git pull origin main --allow-unrelated-histories` | Merges remote with local (useful during first push conflict) |
| `git push origin main`                             | Pushes your committed changes to GitHub                      |
| `git add .`                                        | Stages all changes                                           |
| `git commit -m "message"`                          | Commits staged changes                                       |
| `git branch -M main`                               | Renames default branch to `main`                             |


**Tech Stack**
- Frontend: HTML, CSS (custom, responsive)
- Backend: Python (Flask)
- Model: Gemma 2B via Ollama
- OCR: Tesseract
- Database: MongoDB Atlas
- Hosting/Local Execution: Offline, lightweight server

License
This project is released under the MIT License. You are free to use, modify, and distribute with attribution.

