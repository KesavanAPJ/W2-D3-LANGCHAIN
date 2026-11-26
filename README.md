# LangChain RAG Building Blocks

A beginner-friendly, step-by-step set of Jupyter notebooks that walk through the building blocks of a **RAG (Retrieval-Augmented Generation)** app with [LangChain](https://python.langchain.com/).

Each notebook covers one step, explains it in plain language, and includes runnable code.

## Notebooks

| # | Notebook | What you learn |
|---|----------|----------------|
| 1 | [01_Data_Ingestion.ipynb](01_Data_Ingestion.ipynb) | Loading your data with **Document Loaders** (`TextLoader`, `PyPDFLoader`, `CSVLoader`, `WebBaseLoader`) |
| 2 | [02_Text_Splitter.ipynb](02_Text_Splitter.ipynb) | Breaking large text into smaller **chunks** with `RecursiveCharacterTextSplitter` |
| 3 | [03_Embeddings.ipynb](03_Embeddings.ipynb) | Turning text into **vectors** (free HuggingFace `all-MiniLM-L6-v2` or OpenAI embeddings) |
| 4 | [04_Vector_Store.ipynb](04_Vector_Store.ipynb) | Storing and searching vectors by meaning with **FAISS**, plus saving/loading the store |
| 5 | [05_Retriever.ipynb](05_Retriever.ipynb) | Fetching the most relevant chunks for a question with `.as_retriever()` |
| 6 | [06_Chains.ipynb](06_Chains.ipynb) | Joining prompts, models and parsers into a pipeline (uses `ChatOpenAI`) |
| 7 | [07_LangSmith.ipynb](07_LangSmith.ipynb) | **Tracing** and debugging your app with LangSmith |

## RAG pipeline at a glance

```
Load data → Split into chunks → Embed → Store in vector DB → Retrieve → Chain with LLM → Trace with LangSmith
```

## Project files

```
├── 01_Data_Ingestion.ipynb … 07_LangSmith.ipynb   # the lessons
├── sample.txt          # small text file used by the data ingestion notebook
├── my_store/           # saved FAISS vector store (created in notebook 4)
├── requirements.txt    # Python dependencies
├── .env.example        # template for your API keys
└── .gitignore          # keeps .env and venv/ out of git
```

## Setup

1. **Clone the repo**

   ```bash
   git clone https://github.com/KesavanAPJ/W2-D3-LANGCHAIN.git
   cd W2-D3-LANGCHAIN
   ```

2. **Create and activate a virtual environment**

   ```bash
   python -m venv venv
   # Windows
   venv\Scripts\activate
   # macOS / Linux
   source venv/bin/activate
   ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   pip install langchain-openai python-dotenv jupyter
   ```

   `langchain-openai` and `python-dotenv` are needed for the OpenAI examples (notebooks 3, 6 and 7).

4. **Add your API keys**

   Copy `.env.example` to `.env` and fill in your own keys:

   ```env
   OPENAI_API_KEY=your_openai_api_key

   LANGSMITH_TRACING=true
   LANGSMITH_API_KEY=your_langsmith_api_key
   LANGSMITH_PROJECT=simple-rag-app
   ```

   - OpenAI key: <https://platform.openai.com/api-keys>
   - LangSmith key (free): <https://smith.langchain.com>

   > `.env` is listed in `.gitignore` — never commit your real keys.

5. **Run the notebooks**

   ```bash
   jupyter notebook
   ```

   Open them in order, starting with `01_Data_Ingestion.ipynb`.

## Notes

- Notebooks 1, 2, 4 and 5 run fully **free and locally** (HuggingFace embeddings + FAISS) with no API key.
- Loading the saved FAISS store uses `allow_dangerous_deserialization=True`. Only load stores you created yourself.
