# OpenAI Chat Model

- Node ID: 745b90e1-36a1-40ab-8b16-d6e9edc98684
- Type: @n8n/n8n-nodes-langchain.lmChatOpenAi (v1.3)
- Purpose: Language model used by the RAG Agent to generate responses.
- Key parameters: model: gpt-4.1-mini
- Credentials: OpenAI account (OpenAI account 2)
- Connections (outgoing): ai_languageModel -> RAG Agent

Notes and recommendations:
- Model `gpt-4.1-mini` is selected; confirm cost and performance expectations.
- Keep system and assistant messages minimal to enforce reliance on retrieved context.
- Consider response length limits and temperature tuning for factuality.
