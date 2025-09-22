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
```
---

## How It Works  
1. **Upload RFP file** (Excel or PDF).  
2. **Parse document** → structure into columns: Category | Question | Answer | Details.  
3. **Embed questions** and search against vector database of historical answers.  
4. **Generate draft responses** using Azure OpenAI, enriched with retrieved context.  
5. **Output structured file** ready for review and submission.  

---

## What I Learned  
- Hands-on with **Azure AI services** (OpenAI + Document Intelligence).  
- Designing a **scalable pipeline** for unstructured → structured data transformation.  
- Implementing **vector search** for knowledge reuse.  
- Balancing **automation vs. human validation** in business-critical workflows.  

---

## Next Steps  
- ✅ Enhance classification accuracy with fine-tuned embeddings.  
- ✅ Integrate KPI monitoring (processing time, accuracy rate).  
- 🚧 Explore CI/CD deployment with GitHub Actions.  
- 🚀 Extend pipeline to other RFP domains (finance, HR, compliance).  

---

##Author  
**[Ton Nom]** – Young graduate passionate about **AI, Data, and Cloud solutions**.  
Open to new opportunities from **January 2026** 🚀  

👉 [LinkedIn : Carmen Goerrian](https://www.linkedin.com/)  

