# Reference guides

Self-contained study guides for building production AI systems. Each guide is a single HTML file that opens in any
browser, with no install and no server. They are organised as a short path through the material, primers before each
step, quizzes after, a glossary and sources.

| Guide | What it covers |
| --- | --- |
| [LangGraph Study Hub](langgraph-study-hub.html) | Building AI, RAG and agent solutions with LangGraph: a system map of 25 components, from event intake (Kafka, validation, a durable inbox, admission control, workers) through workflow orchestration and state, business rules, enterprise connectors and the knowledge/RAG platform, in phases with quizzes and a session plan |
| [Production agentic AI](production-agentic-ai.html) | Taking agents to production in six steps: a thin agent path end to end, multi-agent design, agent evaluation, security and identity, a capstone on a fortnight in production, then closing the gaps and load testing |
| [Production RAG](production-rag.html) | Production retrieval-augmented generation in six steps: a thin RAG path end to end, retrieval quality, RAG evaluation, security and governance, freshness, scale and cost, and a capstone in production |
| [Production AI on Azure](production-ai-on-azure.html) | The same 25-component system built on Azure services, such as Event Hubs for Kafka, Azure PostgreSQL for the durable inbox and Container Apps for workers, from a thin end-to-end path to orchestration, rules, connectors, retrieval and the model gateway |

Each guide also has a "Run it yourself" or "short path" section for working through it hands-on.

## How to open a guide

GitHub shows an `.html` file as source code, not as a page. To read a guide:

- **Download it:** open the file above, click **Download raw file**, then open the downloaded file in your browser.
- **Clone the repository:** `git clone https://github.com/anirudhyadav-ai-a/referenceguides.git`, then open any
  `.html` file in a browser.
- **GitHub Pages (to share links):** in the repository's **Settings → Pages**, publish from the `main` branch, root
  folder. Each guide is then a web page at `https://anirudhyadav-ai-a.github.io/referenceguides/<file>.html`, for
  example
  [langgraph-study-hub.html](https://anirudhyadav-ai-a.github.io/referenceguides/langgraph-study-hub.html), and the
  links in the table above open the pages directly.
