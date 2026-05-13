# n8n Node Reference Table
 
| Node | Parameters | Settings | What It Does | JSON Input | JSON Output | Key Transformations |
|------|------------|----------|--------------|------------|-------------|---------------------|
| Webhook | Method, Path, Response Mode | Auth, Response Code | Receives HTTP requests | HTTP request | n8n data format | HTTP → n8n format |
| HTTP Request | Method, URL, Auth | Response Format, Headers | Makes API calls | n8n data | API response | n8n → API → n8n |
| Set | Keep Fields, Values | Assignments | Transforms fields | Any JSON | Modified JSON | Field manipulation |
| Function | Function Code | Mode | Executes JavaScript | Any JSON | Any JSON | Custom transformation |
| IF | Condition, Value1, Operation, Value2 | Combine Conditions | Routes based on condition | Any JSON | Same JSON (routed) | Conditional routing |
| OpenAI | Operation, Model, Messages | Resource, Options | Calls OpenAI API | Prompt data | AI response | Text generation |
| Switch | Rules | Mode | Multi-way routing | Any JSON | Same JSON (routed) | Multi-route |
| Merge | Mode | Options | Combines data streams | Multiple items | Merged items | Data combination |
| Split In Batches | Batch Size | Options | Splits into batches | Array | Batches | Array splitting |
| Wait | Amount, Unit | Resume | Pauses workflow | Any JSON | Same JSON (delayed) | Time delay |
| Code | Code | Language | Executes code | Any JSON | Any JSON | Code execution |
| Notion | Operation, Resource | Database, Page | Notion API calls | n8n data | Notion response | Database operations |