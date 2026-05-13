# RAG Agent

- Node ID: 442930d5-c517-41d8-848a-33011db32d3d
- Type: @n8n/n8n-nodes-langchain.agent (v3.1)
- Purpose: Orchestrates retrieval + LM to answer questions using only retrieved context.
- Key parameters: options.systemMessage instructs the assistant to answer only from retrieved documents and to cite documents; explicit refusal text provided.
- Connections (incoming): main from Chat Interface; ai_tool from Retrieve from Pinecone
- Connections (outgoing): uses ai_languageModel to call OpenAI Chat Model (configured elsewhere)

Notes and recommendations:
- System prompt enforces source-based answers — ensure the RAG retrieve results include document identifiers for citation.
- Validate fallback behavior if no relevant documents are found.
- Log queries and retrieved contexts for debugging and iteration while protecting sensitive data.
