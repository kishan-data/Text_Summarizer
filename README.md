# Text Summarization Web Application using T5 

## About Project
An NLP-based web application that generates concise summaries from lengthy text and conversations using a fine-tuned T5 Transformer model.

## Technologies Used
- Python
- PyTorch
- Hugging Face Transformers
- T5 Transformer
- FastAPI
- HTML
- NLP

## Project Components
- **Model Development:** Fine-tuned T5-small using the SAMSum dataset.
- **Backend (app.py):** FastAPI handles text preprocessing, model inference, and API requests.
- **Frontend (index.html):** Simple interface for submitting text and viewing generated summaries.

## How to Run

Install dependencies:
```bash
pip install fastapi uvicorn transformers torch sentencepiece jinja2
```

Run the application:
```bash
uvicorn app:app --reload
```

Open in browser:
`http://127.0.0.1:8000/`

## Learning Outcomes
- NLP and Text Summarization
- Transformer Fine-Tuning
- Model Integration
- FastAPI Backend Development
- Frontend and Backend Integration
