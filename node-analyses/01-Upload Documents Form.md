# Upload Documents Form

- Node ID: 660cb8bb-4af5-4ad1-8e0c-fca05027c3c5
- Type: n8n-nodes-base.formTrigger (v2.5)
- Purpose: Public form to accept file uploads (.pdf, .csv, .json) to add documents to the RAG knowledge base.
- Key parameters: formTitle, formDescription, formFields (documents file input), options.appendAttribution: false
- WebhookId: bfbb6e09-60da-4049-ab39-fab14e27684e
- Connections (outgoing): main -> Store in Pinecone

Notes and recommendations:
- Ensure the webhook is reachable (public URL) when deployed.
- Validate file size and types server-side; the form already restricts file types client-side.
- Consider enabling appendAttribution if you want the source metadata attached to stored chunks.
