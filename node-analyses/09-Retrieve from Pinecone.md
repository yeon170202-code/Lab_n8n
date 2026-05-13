# Retrieve from Pinecone

- Node ID: e8ef9b5e-9ab6-4847-9bb6-04087e808d07
- Type: @n8n/n8n-nodes-langchain.vectorStorePinecone (v1.3)
- Purpose: Retrieve top-K relevant documents from Pinecone for the user's query; acts as a tool for the RAG Agent.
- Key parameters: mode: retrieve-as-tool, pineconeIndex: n8n, topK: 5, useReranker: true
- Credentials: Pinecone account
- Connections (incoming): ai_embedding from Query Embeddings; ai_reranker from Cohere Reranker
- Connections (outgoing): ai_tool -> RAG Agent

Notes and recommendations:
- `useReranker: true` means secondary ranking (Cohere) will refine results — ensure reranker inputs match expected format.
- Tune `topK` based on chunk size and retrieval precision.
- Confirm the retrieval index name `n8n` is correct and consistent with store-time index.
