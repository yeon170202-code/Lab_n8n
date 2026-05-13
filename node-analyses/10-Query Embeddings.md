# Query Embeddings

- Node ID: 0db36712-9a8f-4849-97bd-7d4c442a906c
- Type: @n8n/n8n-nodes-langchain.embeddingsOpenAi (v1.2)
- Purpose: Produce embeddings for the user's query before retrieval.
- Key parameters: options.dimensions: 512
- Credentials: OpenAI account (OpenAI account 2)
- Connections (outgoing): ai_embedding -> Retrieve from Pinecone

Notes and recommendations:
- Use the same embedding model/config as document embeddings to ensure vector compatibility.
- Keep query pre-processing consistent (lowercasing, punctuation) between query and doc embeddings.
