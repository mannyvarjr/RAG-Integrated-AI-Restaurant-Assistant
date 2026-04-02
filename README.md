#  RAG-Integrated AI Restaurant Assistant (n8n + Supabase + OpenAI)

###  Project Overview
This repository contains a high-performance Retrieval-Augmented Generation (RAG) system designed to power a website chatbot for the hospitality industry. The system allows a restaurant to provide instant, 24/7 customer support with human-like accuracy regarding menus, pricing, and specific business details.

###  Architecture & Logic
The project is split into two primary functional phases to ensure data efficiency and response accuracy:

1. **Automated Knowledge Ingestion (ETL):**
   * **Trigger**: A secure form submission node for document uploading.
   * **Processing**: Uses the **Default Data Loader** to parse menu files and restaurant documentation.
   * **Vectorization**: Converts text into high-dimensional vectors via **OpenAI Embeddings**.
   * **Storage**: Upserts data into a **Supabase Vector Store** for semantic search.

2. **The Intelligent Chat Agent:**
   * **Brain**: Powered by **GPT-4o-mini** for cost-effective yet highly capable natural language understanding.
   * **Context Retrieval**: Integrated as a tool, the agent queries the Supabase vector database to "read" the menu before answering.
   * **Memory Management**: Utilizes a **Window Buffer Memory** to maintain the flow of conversation without losing track of customer follow-up questions.

###  Technical Stack
* **Orchestration**: n8n
* **Vector Database**: Supabase (PostgreSQL with pgvector)
* **LLM & Embeddings**: OpenAI API
* **Logic Framework**: LangChain (via n8n nodes)

###  Privacy & Confidentiality Note
This repository contains the functional logic and workflow architecture only. To protect client confidentiality, the original vector database contents (menu items, pricing, and internal restaurant data) have been excluded. Users can replicate the system by connecting their own Supabase instance and uploading their specific business documentation via the ingestion workflow.

###  Key Capabilities
* **Dynamic Pricing Lookup**: Accurately retrieves real-time pricing from the vector store.
* **Semantic Search**: Understands natural language queries (e.g., "Do you have anything spicy?") even if the word isn't a direct keyword.
* **Scalability**: Designed to handle hundreds of menu items and frequent updates without manual reprogramming.
