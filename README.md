# CareerLens Agent

CareerLens Agent is an Agentic RAG application for job-search document analysis. It helps users manage job descriptions, resumes, project notes, and interview preparation materials, then generates job-fit analysis, resume diagnosis, and mock interview suggestions with retrievable evidence.

The system combines task planning, tool routing, hybrid retrieval, reflection, and long-term memory. It is designed as a compact full-stack RAG project that demonstrates how an LLM application can move beyond single-turn QA and become a traceable workflow.

## Features

- Account registration, login, multi-session chat, and streaming responses.
- Document upload for `txt`, `md`, and `pdf` files.
- Agent task planning for job matching, resume diagnosis, mock interview, and open-ended analysis.
- Tool routing across long-term memory search, hybrid retrieval, job matching, resume diagnosis, and mock interview tools.
- Hybrid retrieval with Milvus dense vector search, BM25 sparse retrieval, and RRF fusion.
- Reflection step for checking evidence coverage and tool-call status.
- Long-term memory update for stable user preferences and preparation notes.
- Frontend visualization of the agent plan, tool calls, reflection result, and memory update.
- Evaluation scripts for retrieval and generation quality.

## Architecture

```plain
CareerLens Agent
├── Frontend
│   └── Vue 3 + Tailwind CSS single-page workspace
├── API Service
│   └── FastAPI, SQLAlchemy, SQLite, SSE streaming
├── Agent Layer
│   └── Planner, tool routing, reflection, long-term memory
├── RAG Layer
│   └── LangChain, Qwen, DashScope Embedding
├── Retrieval Layer
│   └── Milvus Lite dense retrieval + BM25 sparse retrieval + RRF fusion
└── Evaluation
    └── Hit Rate, MRR, faithfulness, answer relevancy
```

## Project Structure

```plain
├── app/
│   ├── api/                  # FastAPI service
│   ├── core/                 # Agent, RAG, prompts, retrieval, upload logic
│   ├── evaluation/           # Evaluation pipeline
│   ├── models/               # SQLAlchemy models
│   └── utils/                # Utility modules
├── data/                     # Example job-search knowledge-base files
├── docs/                     # Project notes
├── html/                     # Vue 3 + Tailwind frontend
├── screenshots/              # Feature screenshots
├── run_evaluation.py         # Evaluation entrypoint
├── requirements.txt
└── README.md
```

## Setup

Python 3.10 is recommended.

```bash
conda create -n careerlens python=3.10
conda activate careerlens
pip install -r requirements.txt
```

Set the DashScope API key:

```bash
export DASHSCOPE_API_KEY="your-dashscope-api-key"
```

## Run

Start the backend from the project root:

```bash
python -m app.api.api_service
```

Open the frontend:

```plain
http://localhost:8000/html/index.html
```

Register an account first, then log in to the workspace.

## Upload Documents

You can upload documents from the main workspace, or start the Streamlit upload console:

```bash
streamlit run ./app/core/app_file_uploder.py
```

Example files are provided in `data/`:

```plain
01_大模型算法岗JD样例.txt
02_个人简历项目素材.txt
03_面试追问题库样例.txt
04_简历表达优化规则.txt
05_项目答辩速记.txt
```

## Evaluation

```bash
python run_evaluation.py --retrieval
python run_evaluation.py --gen
python run_evaluation.py
```

The evaluation pipeline covers retrieval hit rate, MRR, answer faithfulness, and answer relevancy.

## Screenshots

### Login

![Login](screenshots/01_login_page.png)

### Register

![Register](screenshots/02_register_page.png)

### Job Match

![Job Match](screenshots/03_job_match.png)

### Document Upload

![Document Upload](screenshots/04_upload_page.png)

### Upload Success

![Upload Success](screenshots/05_upload_success.png)

### Resume Diagnosis

![Resume Diagnosis](screenshots/06_resume_diagnosis.png)

### Mock Interview

![Mock Interview](screenshots/07_mock_interview.png)

### Follow-up Question

![Follow-up Question](screenshots/08_send_question.png)

## Notes

- Runtime database files, vector-store files, logs, caches, and API keys are intentionally excluded from the repository.
- The frontend uses CDN resources for Vue, Tailwind CSS, and Axios. For offline deployment, replace them with local static assets.
- The default configuration uses local SQLite and Milvus Lite files under `database/`, which will be created at runtime.
