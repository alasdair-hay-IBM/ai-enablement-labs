# Curriculum: AI & Agentic Workflows Enablement Programme

## How This Curriculum Works

Each **Phase** represents a maturity level. Each phase contains **Modules**, and each module contains **Labs**. Learners progress through phases sequentially, but can tackle modules within a phase in any order unless noted.

**Time estimates** are per-lab and reflect realistic completion by a non-technical beginner. Short labs are short — there is no padding.

**Every lab produces a tangible, working output.** If a lab cannot produce something the learner can run, use, or demonstrate, it does not belong in this programme.

---

## Phase 0 — Foundations

**Goal:** Understand what AI is, how to talk to it effectively, and how it thinks — without writing a single line of code.
**Tools:** Web browser only. Free accounts only (Claude, ChatGPT free tier, Google AI Studio).
**No code. No installs. No terminal.**

### Module 0.1 — What Is AI, Really?

Demystify AI by interacting with it. Replace fear and hype with practical understanding.

| Lab | Title | Output | Est. Time |
|-----|-------|--------|-----------|
| L01 | Meet Your AI Assistant | A solved real work task using an AI chatbot, plus a side-by-side comparison showing when AI beats search (and when it doesn't) | 20 min |
| L02 | What AI Gets Wrong | A documented collection of AI mistakes (hallucinations, bias, confidently wrong answers) with your corrections and analysis of why each failed | 15 min |
| L03 | The AI Landscape | A personal reference map of major AI tools (Claude, ChatGPT, Gemini, Copilot), what each does best, and which free tiers to use when — tested by running the same task across all of them | 25 min |

### Module 0.2 — Prompt Engineering

Learn to communicate effectively with AI through structured prompting techniques.

| Lab | Title | Output | Est. Time |
|-----|-------|--------|-----------|
| L01 | From Vague to Precise | A before/after comparison showing how structure, role-setting, and constraints transform AI output quality — covers basic prompt anatomy and the persona technique in one exercise | 25 min |
| L02 | Chain of Thought Prompting | A complex business problem (budget analysis, project risk assessment) solved step-by-step by AI using explicit reasoning chains | 30 min |
| L03 | Few-Shot Prompting | An AI that classifies your real data (emails, support tickets, feedback) using examples you provide as training patterns | 30 min |
| L04 | Build a Prompt Library | A reusable, tested collection of 5+ prompt templates for your daily work tasks, stored in a shareable document | 30 min |

### Module 0.3 — How LLMs Think

Build intuition for how large language models (LLMs) work — tokens, context, temperature — through hands-on experiments, not lectures.

| Lab | Title | Output | Est. Time |
|-----|-------|--------|-----------|
| L01 | Tokens & the Context Window | A visual breakdown of how AI reads your text as tokens, plus an experiment that demonstrates what happens when the context window fills up and AI starts "forgetting" | 25 min |
| L02 | Temperature, Top-P & Creativity | Side-by-side outputs showing how temperature and Top-P sampling change AI behaviour from conservative to creative, with a documented "sweet spot" for different task types | 25 min |
| L03 | Model Comparison Scorecard | A structured scorecard comparing 3+ AI models on the same set of tasks (summarisation, analysis, creative writing, reasoning), with notes on how each model's architecture affects its strengths — your ranked recommendations based on real test results | 35 min |

---

## Phase 1 — Applied AI

**Goal:** Use AI tools to solve real business problems. Build solutions you can use tomorrow.
**Tools:** AI chatbots, no-code AI platforms, Google Sheets/Docs. Free tiers only.
**No code required. Some low-code tools introduced.**

### Module 1.1 — AI for Document Work

Automate the document tasks that consume your day.

| Lab | Title | Output | Est. Time |
|-----|-------|--------|-----------|
| L01 | Summarise Anything | Summaries of 3 real documents in 3 different formats (bullet points, executive brief, one-paragraph), plus a reusable summarisation prompt | 20 min |
| L02 | Extract & Structure Data | A structured table extracted from unstructured text (contracts, reports, emails), with a prompt pattern you can reuse on any messy document | 30 min |
| L03 | Draft & Refine Documents | A polished business document (proposal, report, or brief) co-written with AI through multiple revision passes | 35 min |

### Module 1.2 — AI for Data & Analysis

Turn messy data into clear insights without writing formulas.

| Lab | Title | Output | Est. Time |
|-----|-------|--------|-----------|
| L01 | Analyse a Spreadsheet with AI | Insights, patterns, and charts generated from a real dataset using AI — no formulas written by hand | 35 min |
| L02 | Sentiment Analysis Without Code | A sentiment report on customer feedback (reviews, survey responses, support tickets) with categorisation and trend identification | 30 min |
| L03 | Build a Simple Dashboard | A visual dashboard built from raw data using AI-powered no-code tools, ready to share with stakeholders | 45 min |

> ℹ️ **Good to know:** For processing very large datasets (millions of rows), enterprise teams use tools like Apache Spark and PySpark. These are data engineering tools beyond our scope, but knowing they exist helps you ask the right questions when a project outgrows spreadsheet-scale data.

### Module 1.3 — Your First AI Chatbot (No Code)

Build a working chatbot using no-code platforms.

| Lab | Title | Output | Est. Time |
|-----|-------|--------|-----------|
| L01 | Build a FAQ Bot | A chatbot that answers questions about a topic you choose, deployed on a no-code platform with a shareable link | 40 min |
| L02 | Give Your Bot a Knowledge Base | A chatbot that references your own uploaded documents and answers questions grounded in that content | 40 min |
| L03 | Your First RAG Chatbot | A chatbot that retrieves and cites specific information from a document set — your first retrieval-augmented generation system, built without code | 45 min |

---

## Phase 2 — Building Blocks

**Goal:** Learn the technical foundations that power AI applications. Guided code — you will write Python, but never from a blank page.
**Tools:** Google Colab (free), Python, APIs, vector databases.
**Code is introduced here. Every line is explained.**

### Module 2.1 — Python for AI (Not for Engineers)

Learn exactly the Python you need for AI work — nothing more.

| Lab | Title | Output | Est. Time |
|-----|-------|--------|-----------|
| L01 | Your First Notebook | A running Google Colab notebook that takes text input, processes it, and produces output — your first working Python programme | 20 min |
| L02 | Variables, Lists & Loops | A script that takes a list of 10 prompts and processes each one automatically — your first batch automation | 30 min |
| L03 | Functions & Error Handling | A reusable function that wraps a task, handles common errors gracefully, and returns clean results | 30 min |
| L04 | Working with JSON | A script that parses structured API responses, extracts the fields you need, and writes them to a clean format | 30 min |
| L05 | Pydantic & Data Validation | A data model that validates and structures AI outputs so they are reliable and predictable every time | 35 min |

### Module 2.2 — AI APIs & Integrations

Connect to AI services programmatically and build automated pipelines.

| Lab | Title | Output | Est. Time |
|-----|-------|--------|-----------|
| L01 | Your First API Call | A Python script that sends a prompt to the Claude API and prints the response — your first programmatic AI interaction | 30 min |
| L02 | System Prompts & Parameters | An API call with a custom system prompt, temperature control, and max token settings — you control how the AI behaves | 30 min |
| L03 | Structured Outputs with JSON Schema | An API pipeline that reliably returns validated JSON matching a schema you define — no more parsing free text | 45 min |
| L04 | Streaming & Async Processing | A script that processes 10 requests simultaneously with streaming responses — fast, efficient AI at scale | 45 min |

### Module 2.3 — Data Plumbing for AI

Understand how AI applications find and use information — embeddings, vectors, and retrieval.

| Lab | Title | Output | Est. Time |
|-----|-------|--------|-----------|
| L01 | What Are Embeddings? | A visual similarity map showing how AI represents text as numbers and finds related content — built with real data | 35 min |
| L02 | Chunking Strategies | A side-by-side comparison of 4 chunking methods (fixed-size, sentence, paragraph, semantic) on the same document, with quality scores | 45 min |
| L03 | Build a Vector Store | A searchable knowledge base using a vector database (ChromaDB or similar), loaded with your own documents | 45 min |
| L04 | RAG Pipeline from Scratch | A complete retrieval-augmented generation pipeline: document → chunks → embeddings → retrieval → generation, built and tested end to end | 60 min |
| L05 | Reranking & Quality | An improved RAG pipeline that reranks retrieved results before generation, with before/after quality comparison | 45 min |

---

## Phase 3 — Machine Learning & Deep Learning

**Goal:** Build practical models using industry-standard frameworks. You won't become a data scientist — you'll become someone who can build, train, and evaluate ML models for real tasks.
**Tools:** Google Colab (free), scikit-learn, Keras, PyTorch, Hugging Face.
**Guided code throughout. Every concept is connected to a build exercise.**

### Module 3.1 — Machine Learning Fundamentals

Build the core model types that power all AI — from your first classifier to transfer learning.

| Lab | Title | Output | Est. Time |
|-----|-------|--------|-----------|
| L01 | Your First ML Model | A trained classification model (spam detector or sentiment classifier) using scikit-learn — your first model that learns from data | 45 min |
| L02 | Supervised Learning: Regression & Classification | Two models side by side — one that predicts a number (regression) and one that predicts a category (classification) — with evaluation metrics you can explain to a stakeholder | 50 min |
| L03 | Unsupervised Learning: Clustering & Patterns | A clustering model that finds hidden groupings in unlabelled data (customer segments, document themes), with visual output | 45 min |
| L04 | Transfer Learning: Stand on the Shoulders of Giants | A pre-trained model fine-tuned for your specific task — achieving high accuracy with minimal data by leveraging existing knowledge | 50 min |
| L05 | Build a Model Evaluation Report | A notebook that runs accuracy, precision, recall, F1 score, and confusion matrix calculations on multiple models, then generates a formatted comparison report — a reusable evaluation pipeline you can apply to any model | 40 min |

### Module 3.2 — Neural Networks with Keras

Build your first neural networks using Keras — the most beginner-friendly deep learning framework.

| Lab | Title | Output | Est. Time |
|-----|-------|--------|-----------|
| L01 | Your First Neural Network | A working neural network that classifies data, built layer by layer in Keras — you will see the architecture, train it, and watch accuracy improve over epochs | 45 min |
| L02 | Image Classification with CNNs | A convolutional neural network (CNN) that recognises images (handwritten digits or objects), trained on a standard dataset — your first computer vision model | 50 min |
| L03 | Text Classification with Deep Learning | A neural network that classifies text (reviews, emails, tickets) with higher accuracy than traditional ML — built using embeddings and dense layers | 50 min |
| L04 | Tuning & Regularisation | An improved model using dropout, batch normalisation, and learning rate schedules — with before/after performance comparison showing how tuning prevents overfitting | 40 min |

### Module 3.3 — PyTorch Essentials

Learn PyTorch — the framework behind most cutting-edge AI research — through practical, guided exercises.

| Lab | Title | Output | Est. Time |
|-----|-------|--------|-----------|
| L01 | Tensors & Autograd | A notebook of experiments that builds, manipulates, and visualises tensors, then uses automatic differentiation to compute gradients — with printed output at every step so you see exactly what PyTorch is doing | 35 min |
| L02 | Build a Neural Network in PyTorch | The same classification task from Keras, rebuilt in PyTorch — you'll see how PyTorch gives more control over the training loop and compare the two frameworks' code side by side | 50 min |
| L03 | Custom Training Loops | A fully custom training loop with logging, validation, early stopping, and a training progress chart — the pattern used in production PyTorch code | 45 min |

### Module 3.4 — Computer Vision & Generative Architectures

Apply deep learning to images and build with the architectures behind modern generative AI.

| Lab | Title | Output | Est. Time |
|-----|-------|--------|-----------|
| L01 | Vision Transformers (ViT) | An image classifier built using a Vision Transformer instead of a CNN — with a benchmark comparison showing when ViT outperforms traditional approaches | 50 min |
| L02 | Object Detection in Practice | A pre-trained object detection model applied to your own images — bounding boxes, labels, and confidence scores on real-world photos | 45 min |
| L03 | Build a Text Generator | A minimal text generation pipeline built from a pre-trained transformer — you'll load a model, configure generation parameters (temperature, top-k, top-p), and produce outputs, then inspect attention patterns to see which tokens the model focuses on | 45 min |
| L04 | Fine-Tune a Pre-Trained Model | A pre-trained model (BERT, ViT, or similar) fine-tuned on your domain-specific data — achieving strong results with minimal training time and data | 60 min |

---

## Phase 4 — Agentic Workflows

**Goal:** Build AI systems that can take actions, use tools, remember context, and work with human oversight. This is where AI starts working FOR you, not just WITH you.
**Tools:** Python, LangGraph, CrewAI, API integrations, tool calling.
**Structured code with increasing autonomy in design decisions.**

### Module 4.1 — Tool Calling & Function Use

Give your AI the ability to take actions in the real world.

| Lab | Title | Output | Est. Time |
|-----|-------|--------|-----------|
| L01 | Your First Tool Call | An AI that can check the weather by calling a real API — your first agent that interacts with the outside world | 45 min |
| L02 | Multi-Tool Agent | An AI that chooses between 3+ tools (search, calculator, database lookup) based on the user's question — with decision logging so you can see why it picked each tool | 50 min |
| L03 | Build a Custom Tool from Scratch | A new tool designed, built, validated, and integrated into your multi-tool agent — covering schema design, input validation, error handling, and documentation, all as working code | 45 min |

### Module 4.2 — Memory & State Management

Build AI systems that remember and learn from conversations.

| Lab | Title | Output | Est. Time |
|-----|-------|--------|-----------|
| L01 | Conversation Memory | A chatbot that maintains context across a multi-turn conversation — it remembers what you said 10 messages ago and references it accurately | 35 min |
| L02 | Short-Term vs Long-Term Memory | A system with both session memory (current conversation) and persistent memory (knowledge that survives between sessions) — using a vector store for long-term recall | 50 min |
| L03 | Stateful Workflows | A multi-step business process (approval chain, onboarding sequence, research pipeline) that tracks progress across interactions and resumes where it left off | 50 min |

### Module 4.3 — Agentic Orchestration with LangGraph

Build multi-step, multi-agent systems using LangGraph — the industry-standard framework for agentic workflows.

| Lab | Title | Output | Est. Time |
|-----|-------|--------|-----------|
| L01 | The Agentic Loop | A single LangGraph agent that plans, acts, observes, and iterates — the foundational pattern behind all agentic systems | 50 min |
| L02 | Conditional Routing & Branching | A LangGraph workflow with conditional edges that routes to different nodes based on the AI's assessment — handling multiple paths through a single graph | 45 min |
| L03 | Multi-Agent Collaboration | Two LangGraph agents that collaborate on a research task — one gathers information, the other synthesises it — with shared state management | 60 min |
| L04 | Human-in-the-Loop | An agentic workflow that pauses for your approval at key decision points — the pattern required for any production AI system handling consequential actions | 45 min |

### Module 4.4 — Advanced Agentic Patterns

Production-grade patterns for building reliable, scalable agent systems.

| Lab | Title | Output | Est. Time |
|-----|-------|--------|-----------|
| L01 | Error Handling & Guardrails | A robust agent that handles API failures, unexpected outputs, and timeout scenarios gracefully — with retry logic and fallback strategies | 45 min |
| L02 | CrewAI: Role-Based Multi-Agent Systems | A CrewAI-powered team of specialised agents (researcher, writer, reviewer) that collaborate on a complex task with defined roles, goals, and delegation patterns | 60 min |
| L03 | Agent Observability & Tracing | An instrumented agent with LangSmith tracing that logs every decision, tool call, and state change — you can replay and debug any agent run step by step | 45 min |
| L04 | Build an End-to-End Agentic System | A working agentic system for a real business problem — multiple agents, tools, memory, and guardrails — deployed as a runnable prototype with architecture documented in code comments | 60 min |

---

## Phase 5 — Production & Evaluation

**Goal:** Make your AI solutions reliable, measurable, and cost-effective. Build AI you can trust and hand to others.
**Tools:** Evaluation frameworks (Ragas, Arize Phoenix, LangSmith, DeepEval), testing harnesses, monitoring dashboards.
**This phase turns prototypes into production systems.**

### Module 5.1 — Evaluating AI Outputs

Measure whether your AI is actually good at its job.

| Lab | Title | Output | Est. Time |
|-----|-------|--------|-----------|
| L01 | Unit Testing for Prompts | A test suite (using DeepEval or pytest) that catches prompt regressions — run it before every change to ensure quality doesn't slip | 45 min |
| L02 | RAG Evaluation with Ragas | A Ragas evaluation pipeline measuring faithfulness, answer relevance, context precision, and context recall on your RAG system — with a scored report | 50 min |
| L03 | LLM-as-Judge Evaluation | An evaluation pipeline where one AI model judges another's outputs against rubrics you define — scalable quality assessment without manual review | 45 min |
| L04 | Synthetic Test Data Generation | A generated test dataset for evaluating your AI system without needing real production data — covering edge cases, adversarial inputs, and boundary conditions | 45 min |

### Module 5.2 — Observability & Monitoring

See what your AI is doing in production — and catch problems before users do.

| Lab | Title | Output | Est. Time |
|-----|-------|--------|-----------|
| L01 | Tracing with Arize Phoenix | A traced AI application with Arize Phoenix capturing every LLM call, retrieval step, and tool invocation — with an interactive dashboard for exploring traces | 45 min |
| L02 | LangSmith for Production Monitoring | A LangSmith-monitored agent pipeline with alerting on quality drops, latency spikes, and error rate increases | 45 min |
| L03 | Build an Evaluation Dashboard | A Python notebook that pulls metrics from your evaluation and tracing tools, calculates trends, and generates a visual dashboard (using matplotlib/plotly) tracking faithfulness, latency, cost per query, and error rates over time | 50 min |

### Module 5.3 — Cost, Latency & Optimisation

Keep your AI solutions fast and affordable.

| Lab | Title | Output | Est. Time |
|-----|-------|--------|-----------|
| L01 | Token Economics | A Python cost calculator for your AI workflow — a notebook that takes your usage patterns, model choices, and token counts as inputs and projects daily, monthly, and annual spend with visualised breakdowns | 30 min |
| L02 | Latency Audit & Optimisation | A performance profile showing where your pipeline is slow, plus implemented optimisations (caching, batching, model routing) with before/after benchmarks | 50 min |
| L03 | Build a Model Router | A working model router that programmatically sends simple queries to a fast/cheap model and complex queries to a powerful/expensive model — with cost and quality benchmarks proving the routing logic works | 40 min |

### Module 5.4 — AI System Design & Deployment

Architect complete AI solutions and get them in front of real users.

| Lab | Title | Output | Est. Time |
|-----|-------|--------|-----------|
| L01 | Architect & Prototype an AI System | A minimal working prototype of a complete AI solution (RAG + agent + evaluation) — built end to end in a single notebook with architecture decisions documented as inline comments | 60 min |
| L02 | Package Your Solution | A deployable application from your lab work — packaged with a requirements file, configuration management, environment setup script, and a one-command launch instruction | 50 min |
| L03 | Monitoring & Alerting in Production | A production monitoring setup with automated alerts for quality degradation, cost overruns, and system errors — extending the observability tools from Module 5.2 with threshold-based alerting code | 45 min |
| L04 | Build a Self-Documenting System | A system that generates its own operational runbook from code annotations, config files, and test results — the final deliverable is both a running system and the documentation it produces about itself | 50 min |

---

## Appendix A: Topic Coverage Map

This curriculum covers the following AI engineering fundamentals across its phases:

| Topic | Phase | Where Covered |
|-------|-------|---------------|
| Prompt Engineering | 0 | M0.2 (all labs) |
| Model Mechanics (Tokens, Context Windows) | 0 | M0.3-L01 |
| Temperature & Top-P Sampling | 0 | M0.3-L02 |
| Model Architectures (Transformers, Attention) | 0, 3 | M0.3-L03, M3.4-L03 |
| Generative AI & LLMs | 0-1 | M0.1, M0.3, M1.3 |
| Python Programming | 2 | M2.1 (all labs) |
| API Design & Integration | 2 | M2.2 (all labs) |
| Pydantic & JSON Schema | 2 | M2.1-L05, M2.2-L03 |
| Asynchronous Programming | 2 | M2.2-L04 |
| Embeddings & Vector Databases | 2 | M2.3 (all labs) |
| RAG (Chunking, Retrieval, Reranking) | 2 | M2.3-L02 through L05 |
| Machine Learning (Supervised) | 3 | M3.1-L01, M3.1-L02 |
| Machine Learning (Unsupervised) | 3 | M3.1-L03 |
| Transfer Learning | 3 | M3.1-L04, M3.4-L04 |
| Model Evaluation (ML Metrics) | 3 | M3.1-L05 |
| Keras (Neural Network Library) | 3 | M3.2 (all labs) |
| PyTorch (Machine Learning Library) | 3 | M3.3 (all labs) |
| Computer Vision | 3 | M3.2-L02, M3.4-L01, M3.4-L02 |
| Vision Transformer (ViT) | 3 | M3.4-L01 |
| Generative Model Architectures | 3 | M3.4-L03 |
| Fine-Tuning Pre-Trained Models | 3 | M3.4-L04 |
| Tool Calling | 4 | M4.1 (all labs) |
| Memory Management | 4 | M4.2 (all labs) |
| Agentic Orchestration (LangGraph) | 4 | M4.3 (all labs) |
| Multi-Agent Systems (CrewAI) | 4 | M4.4-L02 |
| Human-in-the-Loop | 4 | M4.3-L04 |
| Advanced Agentic Patterns | 4 | M4.4 (all labs) |
| AI System Design | 4-5 | M4.4-L04, M5.4-L01 |
| Evaluation (Ragas) | 5 | M5.1-L02 |
| Evaluation (DeepEval / pytest) | 5 | M5.1-L01 |
| LLM-as-Judge Evaluation | 5 | M5.1-L03 |
| Observability (Arize Phoenix) | 5 | M5.2-L01 |
| Observability (LangSmith) | 4-5 | M4.4-L03, M5.2-L02 |
| Synthetic Data Generation | 5 | M5.1-L04 |
| Cost & Latency Auditing | 5 | M5.3 (all labs) |
| Model Routing | 5 | M5.3-L03 |
| Deployment & Packaging | 5 | M5.4-L02, M5.4-L03 |

---

## Appendix B: Topics Excluded (and Why)

| Topic | Reason for Exclusion |
|-------|---------------------|
| Apache Spark / PySpark | Data engineering infrastructure for processing datasets at cluster scale. Not required for building AI workflows. Mentioned as awareness in Phase 1 Module 1.2 callout. |
| Data Science (as a standalone discipline) | Statistical modelling, hypothesis testing, and experimental design are a separate discipline. This curriculum covers the ML and data skills needed specifically for AI workflow building. |
| MLOps / Kubernetes | Infrastructure management for deploying ML models at enterprise scale. Deployment basics are covered in M5.4, but container orchestration is beyond scope for this audience. |
| Reinforcement Learning | Specialised ML paradigm primarily used in robotics, game AI, and recommendation systems. Not a core requirement for building business AI workflows. |

---

## Appendix C: Programme Statistics

| Metric | Count |
|--------|-------|
| Total Phases | 6 (Phase 0-5) |
| Total Modules | 20 |
| Total Labs | 77 |
| Phase 0 Labs (no code) | 10 |
| Phase 1 Labs (no/low code) | 9 |
| Phase 2 Labs (guided code) | 14 |
| Phase 3 Labs (guided code) | 16 |
| Phase 4 Labs (structured code) | 14 |
| Phase 5 Labs (structured code) | 14 |
| Shortest Lab | 15 min (P0-M01-L02) |
| Longest Lab | 60 min (multiple) |
| Average Lab Time | ~41 min |
| Total Estimated Programme Time | ~53 hours |

---

## Appendix D: Generatability Notes

Every lab in this curriculum can be procedurally generated within a Claude Chat or Cowork session. Here is how each phase maps to generation approach:

| Phase | Generation Method | What Claude Produces |
|-------|------------------|---------------------|
| 0 | Markdown lab files | Step-by-step instructions, sample prompts, expected output examples, comparison templates |
| 1 | Markdown lab files + sample data | Instructions referencing specific no-code tools, sample datasets (CSV/text), prompt patterns |
| 2 | Markdown + Python notebooks | Complete Google Colab notebooks (.ipynb or .py) with every cell explained, sample data files, solution outputs |
| 3 | Markdown + Python notebooks | Full ML/DL notebooks with model training code, evaluation scripts, visualisation code, sample datasets |
| 4 | Markdown + Python scripts | LangGraph/CrewAI agent code, tool definitions, memory implementations, complete working pipelines |
| 5 | Markdown + Python scripts + config | Evaluation harnesses, monitoring setup scripts, dashboard notebooks, deployment packages |

**Platform dependencies** (labs that reference specific third-party tools):
- Phase 0-1: Claude, ChatGPT (free tier), Google AI Studio — all free, browser-based, widely available.
- Phase 1 M1.3: No-code chatbot platform (e.g., Poe, CustomGPT, or Botpress free tier) — lab specifies one platform with alternatives noted.
- Phase 2+: Google Colab (free) — all code labs run here. Claude API requires a free-tier key.
- Phase 4-5: LangSmith and Arize Phoenix have free tiers. CrewAI is open source.

Each lab includes a **"What You Need"** section that links to setup guides, ensuring no learner encounters an unresolved dependency.
