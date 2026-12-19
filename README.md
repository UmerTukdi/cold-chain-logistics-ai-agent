\# Cold Chain Logistics AI Agent

\### Enterprise AI Assistant for Cold-Chain Logistics Operations



An AI-powered logistics operations assistant that connects enterprise fleet telemetry, weather information and operational Standard Operating Procedures (SOPs) through a multi-tool AI agent.



\## Business Problem



Cold-chain logistics teams need to monitor cargo temperatures, investigate shipment risks, understand weather disruptions and follow operational compliance procedures.



These activities often require switching between databases, external services and documentation.



This project aims to consolidate these workflows into a natural-language AI assistant.



\## Solution



A LangGraph-powered AI agent that connects multiple enterprise data sources and operational tools to support logistics investigation and decision-making.



\## Key Features



\- \*\*Multi-tool AI Agent:\*\* LangGraph-based reasoning and tool execution.

\- \*\*Enterprise SQL Integration:\*\* Retrieves fleet telemetry through a semantic SQL Server view.

\- \*\*RAG Knowledge Retrieval:\*\* Searches operational SOP documents using Pinecone vector search.

\- \*\*Weather Integration:\*\* Retrieves weather information through Open-Meteo.

\- \*\*Dispatcher Interface:\*\* Streamlit-based conversational operations console.

\- \*\*Audit Logging:\*\* Records agent execution events and tool interactions.

\- \*\*Document Ingestion:\*\* Supports PDF, TXT, Markdown, CSV and XLSX sources in the SOP ingestion pipeline.



\## Architecture



```text

&#x20;             Dispatcher

&#x20;                  |

&#x20;                  v

&#x20;             Streamlit UI

&#x20;                  |

&#x20;                  v

&#x20;            LangGraph Agent

&#x20;                  |

&#x20;         +--------+--------+

&#x20;         |        |        |

&#x20;         v        v        v

&#x20;      SQL Tool  Weather   SOP RAG

&#x20;         |       API        |

&#x20;         v        |         v

&#x20;      SQL Server  |      Pinecone

&#x20;         |        |         |

&#x20;         +--------+---------+

&#x20;                  |

&#x20;                  v

&#x20;         Operational Response

```



\## Technology Stack



| Category | Technologies |

|---|---|

| Language | Python |

| Agent Framework | LangChain, LangGraph |

| LLM Integration | OpenAI, DeepSeek, Ollama |

| RAG | Pinecone |

| Embeddings | HuggingFace, OpenAI |

| Database | Microsoft SQL Server |

| Data Processing | Pandas |

| External API | Open-Meteo |

| Frontend | Streamlit |

| Deployment | AWS EC2, GitHub Actions, systemd |



\## Project Structure



```text

cold-chain-logistics-ai/

├── src/

│   ├── agent\_tools.py

│   ├── orchestrator.py

│   ├── ui.py

│   └── prompts/

├── scripts/

├── data/

│   ├── policy/

│   └── raw/

├── docs/

├── .github/

├── requirements.txt

├── .env.example

└── README.md

```



\## Setup



\### 1. Clone the repository



```bash

git clone YOUR\_REPOSITORY\_URL

cd cold-chain-logistics-ai

```



\### 2. Create a virtual environment



```bash

python -m venv .venv

```



Activate it on Windows:



```powershell

.venv\\Scripts\\Activate.ps1

```



\### 3. Install dependencies



```bash

pip install -r requirements.txt

```



\### 4. Configure environment variables



Create a local `.env` file using `.env.example` as a template.



Configure the required LLM provider, Pinecone credentials and SQL Server connection details.



Never commit real credentials.



\### 5. Configure SQL Server



Set up Microsoft SQL Server, ingest the fleet dataset and execute the database security and semantic-view setup script.



Use appropriately restricted database permissions.



\### 6. Configure Pinecone



Create the required Pinecone index and configure the embedding provider.



Run:



```bash

python scripts/ingest\_sop\_pinecone.py

```



\### 7. Launch the application



```bash

streamlit run src/ui.py

```



The application requires its external services and database to be configured before full functionality is available.



\## Evaluation



The following metrics are planned for systematic evaluation:



\- Agent tool execution success rate

\- SOP retrieval Precision@K

\- Incident classification accuracy

\- Answer groundedness

\- P50/P95 response latency

\- Cost per investigation



No unverified performance improvements are claimed.



\## Current Limitations



\- Operational telemetry uses a historical dataset.

\- Weather information is not equivalent to live traffic intelligence.

\- Production-grade security hardening is ongoing.

\- Durable conversation persistence and comprehensive agent evaluation require further work.



\## Future Improvements



\- Deterministic incident decision engine

\- Human approval for operational escalations

\- Improved RAG evaluation and retrieval quality

\- Persistent agent checkpointing

\- Production monitoring and observability

\- Automated testing and deployment health checks



\## Disclaimer



This is an engineering portfolio project and demonstration of enterprise AI integration patterns. It is not a certified logistics safety or compliance system.



\## Attribution



Original implementation, third-party components, datasets and documentation should be credited according to their respective ownership and licensing terms.



