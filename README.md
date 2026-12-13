<h1 align="center">Hi, I'm Kumara Swamy 👋</h1>
<h3 align="center">AI Engineer · Agentic Systems · LLM Fine-tuning & Distributed Training</h3>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1000&color=2F81F7&center=true&vCenter=true&width=640&lines=Building+multi-agent+systems+with+LangGraph;Fine-tuning+LLMs+with+LoRA+%2F+QLoRA;Distributed+GPT-NeoX+training+on+multi-GPU+clusters;RAG%2C+evals+and+guardrails+for+production+AI" alt="Typing SVG" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/kumar-swami-1928b728b/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:kumarswami106@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://leetcode.com/u/kumarswami106/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode"/></a>
  <img src="https://img.shields.io/badge/Hyderabad,_India-4A4A4A?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Hyderabad, India"/>
</p>
<p align="center">
  <img src="https://komarev.com/ghpvc/?username=Kumarswami22&style=for-the-badge&color=2F81F7&label=Profile+views" alt="Profile views"/>
  <img src="https://img.shields.io/badge/Open_to_work-AI%2FML_Engineer-2ea44f?style=for-the-badge" alt="Open to work"/>
  <img src="https://img.shields.io/badge/Experience-1.5_years-8A2BE2?style=for-the-badge" alt="Experience"/>
</p>

---

## 🧠 About me

I'm an AI engineer with **1.5 years of experience** building agentic systems and training and fine-tuning LLMs in production at **Mobius Networks**.

- 🤖 Built a **multi-agent AutoML workflow**: agents for data profiling, preprocessing, model selection and evaluation coordinate through tool calling. The model-selection agent picks and configures the best-fit ML, DL or LLM model for each use case.
- 🎯 Fine-tuned SLMs and LLMs (incl. **Gemma-3**) with **LoRA/QLoRA**, improving task accuracy by **18%**.
- ⚡ Engineered a distributed **GPT-NeoX** training pipeline (mixed precision, gradient checkpointing, fault tolerance) that cut training time by **~25%**.
- ☸️ Deployed **10+ reusable ML/DL models** on a secured Kubernetes cluster with role-based access control.
- 🔭 Open to **AI/ML Engineer** roles in GenAI and agentic applications.

---

## 🚀 Featured projects

<table>
<tr>
<td width="50%" valign="top">

### 📰 [AI Trend Monitoring & Alert Platform](https://github.com/Kumarswami22/AI-Trend-Monitoring-Alert-Platform-servers)
A LangGraph multi-agent pipeline that collects AI news, GitHub repos, arXiv/HF papers, benchmarks and startups in parallel, dedupes and ranks them, and emails a weekly AI digest.

- Grounded summarizer with a quality-check node that rejects made-up links and numbers
- Idempotent delivery: a crashed run never emails anyone twice
- 160+ offline tests, strict mypy

`LangGraph` `Ollama (Qwen2.5)` `SQLAlchemy` `APScheduler` `GitHub Actions` `Docker`

</td>
<td width="50%" valign="top">

### 🔎 [Autonomous AI Research Agent](https://github.com/Kumarswami22/autonomous-research-agent)
A ReAct research agent that picks among 7 tools (web search, PDF RAG, read-only SQL, sandboxed calculator, report writer) and answers with numbered citations.

- Guardrails: step limits, per-tool timeouts, repeated-call detection, prompt-injection delimiters
- Live agent steps streamed over SSE to a 6-page Streamlit app
- 266 automated tests

`LangGraph` `FastAPI` `Streamlit` `PostgreSQL` `ChromaDB` `Redis`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📊 RAG Evaluation & Hallucination Reduction
A RAG system over 2,000 technical documents with LLaMA 3.1 and FAISS, served through FastAPI and evaluated with RAGAS (faithfulness, relevancy, context precision and recall).

- Reduced the hallucination rate by **32%** by tuning chunk size, overlap and top-k

`LLaMA 3.1` `LangChain` `FAISS` `RAGAS` `FastAPI`

</td>
<td width="50%" valign="top">

### 🗣️ More LLM projects
- [**Natural Language to SQL**](https://github.com/Kumarswami22/Natural-Language-to-SQL-Tool): ask a MySQL database questions in plain English
- [**LLM Cold Email Generator**](https://github.com/Kumarswami22/LLM-Powered-Cold-Email-Automation-Tool): scrapes job posts and writes personalized emails with a vector store of portfolio links
- [**Figma OCR pipeline**](https://github.com/Kumarswami22/figma-ocr): extracts UI components from Figma designs

</td>
</tr>
</table>

---

## 🛠️ Tech stack

**LLMs & GenAI**
<p>
  <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" />
  <img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white" />
  <img src="https://img.shields.io/badge/GPT--NeoX-412991?style=flat-square" />
  <img src="https://img.shields.io/badge/Gemma--3-4285F4?style=flat-square&logo=google&logoColor=white" />
  <img src="https://img.shields.io/badge/LLaMA_3.1-0467DF?style=flat-square&logo=meta&logoColor=white" />
  <img src="https://img.shields.io/badge/Qwen2.5-615CED?style=flat-square" />
  <img src="https://img.shields.io/badge/LoRA%20%2F%20QLoRA-FF6F00?style=flat-square" />
  <img src="https://img.shields.io/badge/vLLM-30A2FF?style=flat-square" />
</p>

**Agents, RAG & Evals**
<p>
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white" />
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenAI_Agents_SDK-412991?style=flat-square&logo=openai&logoColor=white" />
  <img src="https://img.shields.io/badge/MCP-000000?style=flat-square" />
  <img src="https://img.shields.io/badge/ChromaDB-FF6446?style=flat-square" />
  <img src="https://img.shields.io/badge/FAISS-0467DF?style=flat-square&logo=meta&logoColor=white" />
  <img src="https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/RAGAS-8A2BE2?style=flat-square" />
  <img src="https://img.shields.io/badge/Langfuse-0A0A0A?style=flat-square" />
  <img src="https://img.shields.io/badge/LangSmith-1C3C3C?style=flat-square&logo=langchain&logoColor=white" />
  <img src="https://img.shields.io/badge/W%26B-FFBE00?style=flat-square&logo=weightsandbiases&logoColor=black" />
</p>

**ML, Backend & MLOps**
<p>
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=python,pytorch,tensorflow,sklearn,fastapi,postgres,mysql,redis,docker,kubernetes,aws,githubactions,git,linux&perline=14" />
  </a>
</p>
<p>
  <img src="https://img.shields.io/badge/Kubeflow-326CE5?style=flat-square&logo=kubeflow&logoColor=white" />
  <img src="https://img.shields.io/badge/KServe%20%2F%20Triton-76B900?style=flat-square&logo=nvidia&logoColor=white" />
  <img src="https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white" />
  <img src="https://img.shields.io/badge/MinIO-C72E49?style=flat-square&logo=minio&logoColor=white" />
  <img src="https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white" />
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" />
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" />
</p>

---

## 🧩 Problem solving

<p align="center">
  <a href="https://leetcode.com/u/kumarswami106/"><img src="https://leetcard.jacoblin.cool/kumarswami106?theme=dark&font=Fira%20Code&ext=heatmap" alt="LeetCode stats"/></a>
</p>

---

## 🎓 Education

**B.Tech in Data Science**, Hyderabad Institute of Technology and Management (2021 to 2025)

---

<p align="center">
  <i>Always happy to talk about agents, LLM training and production AI. Feel free to reach out!</i>
</p>
