# Store in Pinecone

- Node ID: a1b73286-6673-4fba-9f1a-5a4639d5343b
- Type: @n8n/n8n-nodes-langchain.vectorStorePinecone (v1.3)
- Purpose: Inserts document embeddings and metadata into a Pinecone vector index.
- Key parameters: mode: insert, pineconeIndex: test-n8n
- Credentials: Pinecone API configured (Pinecone account)
- Connections (incoming): main from Upload Documents Form; ai_embedding from OpenAI Embeddings; ai_document from Document Loader

Notes and recommendations:
- Confirm index name and dimensions match embeddings (dimensions set elsewhere: 512).
- Review metadata schema stored with vectors (source, doc id, chunk id) to support later citation.
- Use upsert semantics as needed to avoid duplicates.
