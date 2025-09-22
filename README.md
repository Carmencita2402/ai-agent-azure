# Smart RFP on Azure  

## Project Overview  
This project demonstrates how to **automate the processing of security questionnaires (RFPs)** using **Azure AI services**.  
The goal: **reduce manual effort** and **accelerate proposal responses** by building an intelligent assistant capable of parsing documents, classifying questions, and suggesting relevant answers from a knowledge base.  

---

## Tech Stack  
- **Cloud Platform**: Microsoft Azure  
- **AI Services**:  
  - Azure OpenAI (LLM for Q&A and text generation)  
  - Azure Document Intelligence (document parsing & OCR)  
- **Data Processing**: Python, PySpark  
- **Vector Search**: Embeddings + similarity search  
- **Orchestration**: Azure Synapse  

---

## Key Features  
- **Document Parsing**: Extracts structured content (questions, answers, comments) from Excel/PDF files.  
- **AI-powered Classification**: Automatically categorizes questions (e.g., Security, Compliance, Technical).  
- **Vector Database Search**: Retrieves similar Q&A from historical repositories.  
- **Answer Generation**: Suggests draft responses with context, powered by Azure OpenAI.  
- **Pipeline Automation**: Fully scalable process with monitoring in Azure Synapse.  

---

## Project Structure  
```bash
smart-rfp-azure/
│
├── notebooks/              # Demo notebooks (data parsing, embeddings, Q&A)
├── src/                    # Core Python scripts
│   ├── parsing/            # Document parsing logic
│   ├── embeddings/         # Embedding & similarity search
│   └── generation/         # AI answer generation
├── data/                   # Sample (anonymized) input files
├── docs/                   # Project documentation
└── README.md               # You are here 🚀
