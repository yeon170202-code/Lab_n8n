# Document Loader

- Node ID: 025c58aa-49b6-43d8-b0cd-4c13e68f5965
- Type: @n8n/n8n-nodes-langchain.documentDefaultDataLoader (v1.1)
- Purpose: Load uploaded binary documents (PDF/CSV/JSON) and prepare text for splitting/embedding.
- Key parameters: dataType: binary, textSplittingMode: custom
- Connections (outgoing): ai_document -> Store in Pinecone

Notes and recommendations:
- Confirm parser support for PDF/CSV/JSON and handle edge cases (tables, embedded images).
- If textSplittingMode is custom, double-check splitter options to preserve context.
- Consider extracting source metadata (filename, upload timestamp) for provenance.
