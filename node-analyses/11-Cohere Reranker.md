# Cohere Reranker

- Node ID: d83204e6-d066-4e65-8f55-4a5b02727592
- Type: @n8n/n8n-nodes-langchain.rerankerCohere (v1)
- Purpose: Rerank retrieved documents using Cohere to improve final relevance ordering.
- Key parameters: (none explicit)
- Credentials: Cohere account
- Connections (outgoing): ai_reranker -> Retrieve from Pinecone

Notes and recommendations:
- Validate reranker prompt/template so reranking aligns with QA intent.
- Monitor Cohere usage and latency; reranking adds an extra API hop.
- If reranking is costly, test without it and compare answer quality.
