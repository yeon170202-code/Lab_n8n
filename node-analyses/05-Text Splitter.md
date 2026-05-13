# Text Splitter

- Node ID: 12deecf0-e79b-419f-b5c6-cbae68cdda50
- Type: @n8n/n8n-nodes-langchain.textSplitterRecursiveCharacterTextSplitter (v1)
- Purpose: Split loaded document text into smaller chunks suitable for embedding.
- Key parameters: default options (none explicitly set in JSON)
- Connections (outgoing): ai_textSplitter -> Document Loader (this indicates the splitter output is routed into the loader's ai_textSplitter input)

Notes and recommendations:
- Verify chunk size, overlap, and separators to balance context vs. vector granularity.
- Recursive character splitter is good for preserving sentence boundaries; tune overlap for QA accuracy.
