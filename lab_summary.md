# Node JSON Analysis — Template & Example

This document captures how to inspect a node's input and output JSON in the n8n execution view, record transformations, and store screenshots for reference.

**How to capture:**
- **Execute Node:** Click "Execute Node" or run the workflow up to that node.
- **Execution view:** Open the node execution, view the **Input** and **Output** tabs.
- **Copy JSON:** Copy the raw JSON for both Input and Output (use the three-dot menu if needed).
- **Screenshots:** Capture screenshots of the node configuration, Input JSON, and Output JSON.

**Reference Table (Template)**

| Node Name | Node Type | Execution Timestamp | Input JSON (summary) | Output JSON (summary) | Transformations | Notes | Screenshots |
|---|---|---:|---|---|---|---|---|
| <node-name> | <node-type> | YYYY-MM-DD HH:MM:SS | Short description / top-level keys | Short description / top-level keys | Added / removed / modified fields; type conversions; structural changes | Any caveats | config.png, input.png, output.png |

Use the full JSON files or paste long snippets below each entry when needed.

**Detailed Entry Template**

- **Node Name:**
- **Node Type:**
- **Execution Timestamp:**
- **Input JSON (full):**
```
<paste input JSON here>
```
- **Output JSON (full):**
```
<paste output JSON here>
```
- **Transformations (compare input → output):**
	- **Added fields:** list fields added and example values
	- **Removed fields:** list fields removed
	- **Modified fields:** field name — before type/value → after type/value
	- **Structural changes:** e.g., flattened nested object, wrapped into array, renamed keys

- **Data type conversions:** specify conversions (e.g., string → number for `price`)
- **Notes / reasoning:** why transformation happened (e.g., mapping node, JS code), edge-cases
- **Screenshots:** attach filenames or embed images of node config, input JSON, output JSON

---

**Example Analysis (sample node)**

- **Node Name:** Normalize Product Data
- **Node Type:** Function
- **Execution Timestamp:** 2026-05-13 10:12:34
- **Input JSON (full):**
```
{
	"id": "abc123",
	"name": "Blue T-Shirt",
	"price": "19.99",
	"metadata": {
		"sku": "TSH-BL-01",
		"tempId": "tmp-789"
	},
	"tags": ["clothing","sale"]
}
```
- **Output JSON (full):**
```
{
	"productId": "abc123",
	"title": "Blue T-Shirt",
	"price": 19.99,
	"sku": "TSH-BL-01",
	"tags": ["clothing","sale"],
	"summary": "Blue T-Shirt — $19.99"
}
```
- **Transformations (compare input → output):**
	- **Added fields:** `productId` (renamed from `id`), `summary` (string built from `title` and `price`).
	- **Removed fields:** `metadata.tempId` removed entirely from output.
	- **Modified fields:** `price` converted from string `"19.99"` → number `19.99`; `id` renamed to `productId`; `name` renamed to `title`.
	- **Structural changes:** moved `metadata.sku` to top-level `sku` (flattening).

- **Data type conversions:** `price` string → number.
- **Notes / reasoning:** Transformation done in a Function node to normalize product schema before sending to external API.
- **Screenshots:** `normalize-config.png`, `normalize-input.png`, `normalize-output.png`

---

If you want, I can:
- Fill entries for specific nodes if you provide the node execution JSON or screenshots.
- Walk through an example with your actual workflow and produce the screenshots and full entries.

**Completed reference table**

- [node_reference.md](C:/Users/Saki/Desktop/Ironhack_labs/week_4/Lab 2_n8n/Lab_n8n_Study_Guide/node_reference.md)
- [node_reference_table.csv](C:/Users/Saki/Desktop/Ironhack_labs/week_4/Lab 2_n8n/Lab_n8n_Study_Guide/node_reference_table.csv)

