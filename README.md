![Saurav · Data engineering and machine learning](./signal.svg)

[LinkedIn](https://www.linkedin.com/in/saurav7109/) · [CodeChef](https://www.codechef.com/users/chsaurav_13) · [Portfolio source](https://github.com/charlesaurav13/Porfolio_Saurav) · [All repositories](https://github.com/charlesaurav13?tab=repositories)

# Hi, I’m Saurav Pandey 👋

I’m a data engineer with experience at **ZS Associates**. My background is in building data pipelines and ETL workflows. Here on GitHub, I work on document search, machine learning and the web apps that put those models in front of people.

A few years ago, I was trying to get a browser to recognize a handwritten digit. Lately, I’ve been working on a different kind of recognition problem. **When two insurance policies describe the same rule in different words, can I pull out the details someone needs to compare them?**

That question is behind one of my recent projects. If you’re here for the engineering, start with the two PDF pipelines below. They share a few tools, but what happens after retrieval is quite different.

[Featured work](#featured-work) · [Toolbox](#toolbox) · [Project archive](#project-archive) · [GitHub snapshot](#github-snapshot)

## Featured work

### 01　[Search arXiv papers on your own machine](https://github.com/charlesaurav13/arxiv-agentic-rag)

**Python · Docling · SQLite · LanceDB · Ollama · LangGraph**

Say you remember the idea behind a paper but you’ve forgotten the exact term the authors used. A keyword search can miss the right passage. On the other hand, if you know the name of a specific model, you probably want that exact match near the top.

I combined keyword and vector search to handle both cases. The pipeline downloads papers, splits them along section boundaries and embeds the passages locally. It merges the two result lists using reciprocal rank fusion.

The part I find most interesting is the difference between two API routes.

- `/ask` retrieves passages and returns an answer with sources.
- `/agentic_ask` checks whether the passages are relevant. If they fall short, the agent can rewrite the query up to twice before generating an answer.

I adapted the [production agentic RAG course](https://github.com/jamwithai/production-agentic-rag-course) architecture to run locally with SQLite, LanceDB and a command-line ingestion job. You can try it without Docker or a cloud model key.

### 02　[Compare prior authorization rules across insurance policies](https://github.com/charlesaurav13/PayerPolicyRAG)

**FastAPI · Next.js · OpenDataLoader · ChromaDB · Cross-encoder reranking**

How long does an initial approval last? Does the insurer require someone to try another treatment first? What changes when it’s time to renew?

I built a tool that takes plaque psoriasis policy PDFs and extracts **12 prior authorization fields per drug brand**. You can upload multiple documents, follow each file’s progress and expand the results to inspect individual requirements.

| Stage | What happens |
| --- | --- |
| Prepare | Remove repeated headers and footers, convert the PDF to Markdown and split it into overlapping passages. |
| Retrieve | Combine keyword and semantic matches, then use a second model to rerank the passages. |
| Compare | Extract the fields for each brand and display them alongside a weighted access score from 1 to 100. |

The score is a summary. The field table is where you can see *why* two brands scored differently, down to details like the length of the initial authorization.

### 03　[Paper trading with Kronos-mini](https://github.com/charlesaurav13/kronos-sol-trader)

**Python · AsyncIO · Time-series forecasting**

What happens between a model predicting a price move and a simulated position closing? This SOL/USDT experiment keeps those steps separate.

The [forecasting module](https://github.com/charlesaurav13/kronos-sol-trader/blob/feature/kronos-trader/kronos_model.py) produces a signal. The [order manager](https://github.com/charlesaurav13/kronos-sol-trader/blob/feature/kronos-trader/order_manager.py) handles incoming prices, tracks open positions and records why a trade closed. That separation lets me inspect a forecast and the trading rules independently.

### 04　[Build a visual pipeline editor](https://github.com/charlesaurav13/vectorshift-frontend-assessment)

**React · React Flow · FastAPI**

Most of my pipelines start in Python. For this frontend assessment, I worked from the other end, building a canvas where someone can connect nodes to describe a workflow. The repository includes both the editor and its Python backend.

## Toolbox

| Area | Tools I’ve worked with |
| --- | --- |
| Data engineering | Python, SQL, pandas, SQLite, MySQL, SQLAlchemy |
| Document processing | Docling, PyMuPDF, OpenDataLoader |
| Search and retrieval | BM25, vector search, LanceDB, ChromaDB, reranking |
| Models and agents | TensorFlow, TensorFlow.js, Ollama, LangGraph |
| APIs and interfaces | FastAPI, Gradio, React, Next.js, Node.js, React Flow |
| Other languages | JavaScript, TypeScript, C, C++ |

## Project archive

### Computer vision and deep learning

Some of my earliest ML projects put a model directly in the browser. The difference between classifying one picture and finding several objects in a live feed is easier to see when you can try both.

- [Browser image classification](https://github.com/charlesaurav13/Image_classification_using_TenserflowJS) and [real-time object detection](https://github.com/charlesaurav13/RealTimeObjectDetectionTFJSReact) explore both tasks with TensorFlow.js.
- [Handwritten digit recognition](https://github.com/charlesaurav13/Number_Recognisition_website) is a web app for recognizing handwritten digits.
- [Driver drowsiness detection](https://github.com/charlesaurav13/Driver_Drowsiness_Detection) explores visual signs of fatigue.
- [Animal classifier](https://github.com/charlesaurav13/animal_classifier) and [mango disease detection](https://github.com/charlesaurav13/Mango_Disease) apply image classification to two very different datasets.

### Web applications

| Project | What I worked on |
| --- | --- |
| Foodi · [Client](https://github.com/charlesaurav13/foodi-client) / [Server](https://github.com/charlesaurav13/foodi-server) | A food ordering app split into a web client and a separate backend. |
| [Blog](https://github.com/charlesaurav13/Blog_Website) | A React interface backed by Node.js and SQL. |
| [Image gallery](https://github.com/charlesaurav13/Image_gallery) | An image browsing interface using the Unsplash API. |
| [Music player](https://github.com/charlesaurav13/Music_Player) and [movie browser](https://github.com/charlesaurav13/MovieWebsite) | Experiments with playback controls and browsing media on the web. |

<details>
<summary><b>More experiments and learning notes</b></summary>

- [Data visualization](https://github.com/charlesaurav13/data_visulaization) — Python projects for exploring data visually.
- [Machine learning](https://github.com/charlesaurav13/MachineLearning) and [deep learning](https://github.com/charlesaurav13/DeepLearning) — earlier model experiments.
- [Passport authentication](https://github.com/charlesaurav13/PassportAuthentication) — a web authentication project.
- [AutoHedge](https://github.com/charlesaurav13/AutoHedge) — multi-agent market analysis with separate roles for research and risk assessment.

</details>

## GitHub snapshot

![38 public non-fork repositories. Python leads with 12, followed by JavaScript with 11.](./languages.svg)

<sub>December 2026 · Public repositories excluding forks, counted once by GitHub’s primary language. The three other languages are TypeScript, PHP and EJS. [Browse the live list](https://github.com/charlesaurav13?tab=repositories).</sub>

## Get in touch

If you’ve built a search system for messy PDFs, I’d love to hear how you check whether it found the right passage. You can [message me on LinkedIn](https://www.linkedin.com/in/saurav7109/) or open an issue in the relevant repository.

[Instagram](https://instagram.com/_charles_saurav) · [CodeChef](https://www.codechef.com/users/chsaurav_13)
