**Welcome to the Evaluate-Ragas_GenAI wiki!**
<img width="1312" height="706" alt="image" src="https://github.com/user-attachments/assets/76926516-28aa-453c-9f7e-b4976dbbb2f8" />

RAGAS (Retrieval Augmented Generation Assessment)
RAGAS is a framework for evaluating RAG (Retrieval-Augmented Generation) pipelines — it provides metrics to measure how well your RAG system retrieves and generates answers.

**Why RAGAS?**
Traditional NLP metrics (BLEU, ROUGE) don't capture RAG-specific quality. RAGAS fills this gap by evaluating three components of a RAG system independently:
**User Query → [Retriever] → Context → [Generator] → Answer**
                ↑               ↑            ↑
           Evaluated       Evaluated    Evaluated
