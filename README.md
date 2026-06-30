# RAG-PROJECT

A Retrieval-Augmented Generation (RAG) application built using Python, Streamlit, LangChain, ChromaDB, and Google Gemini. This project allows users to upload PDF documents and ask questions based on their content.

## Features

- Upload PDF documents
- Extract text from PDFs
- Split text into chunks
- Generate embeddings
- Store embeddings in ChromaDB
- Retrieve relevant document chunks
- Answer questions using Google Gemini
- Simple Streamlit web interface

## Project Structure

```
RAG-PROJECT/
│── app.py
│── main.py
│── create_database.py
│── requirements.txt
│── .env
│── .gitignore
│── chroma_db/
│── document loaders/
│── retrievers/
│── vector store/
└── .venv/
```

## Technologies Used

- Python
- Streamlit
- LangChain
- ChromaDB
- Google Gemini API
- HuggingFace Embeddings
- PyPDF

## Installation

### Clone the repository

```bash
git clone https://github.com/Aditya-12-k/RAG-PROJECT.git
```

### Navigate to project

```bash
cd RAG-PROJECT
```

### Create virtual environment

```bash
python -m venv .venv
```

### Activate virtual environment

**Windows**

```bash
.venv\Scripts\activate
```

### Install dependencies

```bash
pip install -r requirements.txt
```

## Environment Variables

Create a `.env` file in the project root and add your Google API Key.

```env
GOOGLE_API_KEY=YOUR_API_KEY
```

## Run the Project

```bash
streamlit run app.py
```

## Workflow

1. Upload a PDF document.
2. Text is extracted from the PDF.
3. Text is split into chunks.
4. Embeddings are generated.
5. Embeddings are stored in ChromaDB.
6. User enters a question.
7. Relevant chunks are retrieved.
8. Google Gemini generates the final answer.

## Future Improvements

- Support multiple PDFs
- Chat history
- Source citations
- Better UI
- OCR support for scanned PDFs
- Docker deployment

## Author

**Aditya Kannojiya**

GitHub: https://github.com/Aditya-12-k

## License

This project is licensed under the MIT License.
