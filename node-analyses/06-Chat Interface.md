# Chat Interface

- Node ID: c9b13ed0-1749-41dd-9bcf-0f3ac66ca366
- Type: @n8n/n8n-nodes-langchain.chatTrigger (v1.4)
- Purpose: Public chat endpoint to receive user queries and start the RAG flow.
- Key parameters: public: true, initialMessages: "Hello! I can answer questions about your uploaded documents. What would you like to know?"
- WebhookId: 85f5fc89-a7a7-479b-8297-d0d902ea5c93
- Connections (outgoing): main -> RAG Agent

Notes and recommendations:
- Ensure chat webhook is secured appropriately if exposed publicly.
- Consider message rate-limiting and session handling for multi-turn chats.
