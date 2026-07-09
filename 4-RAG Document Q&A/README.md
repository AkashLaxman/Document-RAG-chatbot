Setup and run

1. Create and activate a virtual environment (PowerShell):

```powershell
cd "c:\Users\akash\Downloads\4-RAG+Document+Q&A\4-RAG Document Q&A"
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2. (Optional) Upgrade pip correctly:

```powershell
python -m pip install --upgrade pip
```

3. Install dependencies:

```powershell
pip install -r requirements.txt
```

4. Create a `.env` file by copying `.env.example` and filling keys:

```powershell
copy .env.example .env
# then edit .env to add your API keys
```

5. Place your PDF research papers into the `research_papers` folder.

6. Run the Streamlit app (OpenAI embeddings):

```powershell
streamlit run main.py
```

Or run the HuggingFace-embeddings variant:

```powershell
streamlit run app_huggingfaceembedding.py
```

Notes:
- If `faiss-cpu` fails to install, try the platform-specific wheel or consult FAISS install docs.
- If an import error appears for a package, install the missing package and re-run.