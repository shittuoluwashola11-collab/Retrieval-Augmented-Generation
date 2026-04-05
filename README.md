# Retrieval-Augmented-Generation
A full-stack RAG (Retrieval-Augmented Generation) application built with Streamlit and OpenAI to provide personalized Stoic wisdom  based on local document embeddings.
## StoicMind AI: Personalized Wisdom

StoicMind AI is a dual-purpose educational platform that combines **Retrieval-Augmented Generation (RAG)** with personalized user history. It allows users to query ancient Stoic texts while maintaining a tailored experience based on their specific interests.

## 🌟 Features
* **Stoic Q&A Engine**: A RAG-based system that parses `daily_stoic.pdf` to provide authentic answers based on classical philosophy.
* **Personalized Experience**: Integrates with `user_history.json` to recognize the user and adapt responses to their known interests (e.g., Marcus Aurelius).
* **Interactive Web UI**: A clean, functional interface built with Streamlit for real-time interaction.
* **Vector Database**: Utilizes ChromaDB for efficient document indexing and similarity search.

## 🛠️ Technical Architecture
* **Frontend:** Streamlit 
* **LLM:** OpenAI `gpt-4o-mini`
* **Embeddings & Vector Store:** OpenAI Embeddings + ChromaDB 
* **Document Processing:** `pypdf` for PDF text extraction 
* **State Management:** JSON-based user history tracking 
