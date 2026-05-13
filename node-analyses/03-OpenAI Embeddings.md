# OpenAI Embeddings

- Node ID: b1e2dacd-0c1d-4653-a212-aabcf17c4d55
- Type: @n8n/n8n-nodes-langchain.embeddingsOpenAi (v1.2)
- Purpose: Produce embeddings for document text chunks.
- Key parameters: options.dimensions: 512
- Credentials: OpenAI account (OpenAI account 2)
- Connections (outgoing): ai_embedding -> Store in Pinecone

Notes and recommendations:
- Verify the embedding model used (not explicit in this node) and that 512 dimensions align with Pinecone index.
- Monitor token/usage costs on OpenAI account.
