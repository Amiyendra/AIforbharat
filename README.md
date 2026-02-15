# MediGraph Agent: AI-Powered Clinical Decision Support System 🏥

> **A Hybrid GraphRAG Architecture on AWS to transform unstructured patient data into life-saving clinical insights.**

---

## 🚀 Overview

**MediGraph** is an autonomous AI agent designed to act as a "Second Brain" for healthcare professionals. 

In the high-pressure environment of a hospital, doctors often lack the time to manually correlate information across hundreds of pages of fragmented data—PDF lab reports, handwritten notes, and disconnected EHRs. This leads to missed critical insights, such as hidden drug interactions or conflicting diagnoses.

**MediGraph solves this by transforming "Unstructured Chaos" into "Structured Knowledge."** Unlike standard RAG chatbots that only perform keyword searches, MediGraph utilizes a **Hybrid GraphRAG** approach. It combines the semantic understanding of Vector Databases with the logical reasoning of Graph Databases to provide 100% evidence-based, hallucination-free answers.

---

## ⚡ Key Features

- **📄 Multi-Modal Ingestion:** Seamlessly processes PDF medical reports, handwritten doctor notes, and raw text using **Amazon Textract**.
- **🧠 Hybrid Knowledge Graph:**
  - **Vector Search (Amazon OpenSearch):** Retrieves context and similar case studies.
  - **Graph Reasoning (Amazon Neptune):** Maps explicit relationships (e.g., *Drug A* → *contraindicated with* → *Condition B*).
- **🩺 Clinical Entity Extraction:** Automatically identifies Medications, Dosages, Diagnoses, and Procedures using **Amazon Comprehend Medical**.
- **🤖 Agentic Orchestration:** An intelligent **AWS Bedrock Agent** dynamically routes queries to the right tool (Vector vs. Graph) based on clinical intent.
- **🛡️ Hallucination-Free Safety:** Every answer is grounded in the Knowledge Graph with direct citations to the source document.

---

## 🏗️ Architecture

The system is built entirely on **AWS Serverless Architecture** for scalability and security.

### High-Level Flow
1.  **Ingest:** Raw files are uploaded to S3 → Trigger Lambda → OCR & Entity Extraction.
2.  **Structure:** Data is split:
    - Unstructured text chunks → Embeddings → **OpenSearch Service**.
    - Structured Entities & Links → Nodes/Edges → **Neptune Graph DB**.
3.  **Retrieve:** Doctor asks a question → **Orchestrator Agent** plans the query → Fetches data from both DBs.
4.  **Answer:** Validator Agent checks facts → **Claude 3.5 Sonnet** generates the response.

*(See `design.md` for the detailed architecture diagram)*

---

## 🛠️ Tech Stack

| Component | Technology |
| :--- | :--- |
| **LLM & Reasoning** | Amazon Bedrock (Claude 3.5 Sonnet) |
| **Orchestration** | AWS Bedrock Agents, AWS Lambda |
| **Graph Database** | Amazon Neptune (Serverless) |
| **Vector Database** | Amazon OpenSearch Service |
| **OCR & NLP** | Amazon Textract, Amazon Comprehend Medical |
| **Storage** | Amazon S3 |
| **Frontend** | Streamlit (hosted on AWS Amplify) |

---

## 📂 Repository Structure

```bash
MediGraph-Agent/
├── requirements.md        # Detailed functional & non-functional requirements
├── design.md             # System architecture, data models, and API design
├── src/                  # Source code for Lambda functions & Agents
│   ├── ingestion/        # Textract & Comprehend logic
│   ├── graph_builder/    # Neptune loading scripts
│   └── retrieval_agent/  # Bedrock Agent definitions
├── architecture/         # Diagrams and flowcharts
└── README.md             # Project overview
