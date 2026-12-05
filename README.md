# cert-mcp-server

An MCP (Model Context Protocol) server that lets Claude Desktop look up Claude certification details by ID.

**New to MCP?** Try the [hands-on lab](LAB.md) to build this server from scratch in about 45 minutes.

## What it does

This server exposes a single tool, `get_certification`, that Claude can call during a conversation. When you ask Claude about a certification (e.g. "What does CCAR-P cover?"), Claude calls this tool, which reads `certifications.json` and returns the matching record.

Currently tracked certifications:

| ID | Name | Level | Cost | Access |
|----|------|-------|------|--------|
| CCAO-F | Claude Certified Associate Foundations | Foundations | $99 | Partner Network only |
| CCDV-F | Claude Certified Developer Foundations | Foundations | $125 | Partner Network only |
| CCAR-F | Claude Certified Architect Foundations | Foundations | $125 | Partner Network only |
| CCAR-P | Claude Certified Architect Professional | Professional | $175 | Partner Network only |

## How `get_certification` works

```python
get_certification(cert_id: str) -> dict
```

- Pass a specific ID (`"CCAO-F"`, `"CCDV-F"`, `"CCAR-F"`, `"CCAR-P"`) to get that certification's details.
- Pass `"all"` to get every certification at once.
- If the ID isn't found, the tool returns an error message and the list of valid IDs (rather than crashing).

The server reads `certifications.json` on every call, so you can update that file without restarting anything.

**Communication model:** Claude Desktop launches `server.py` as a subprocess and exchanges JSON-RPC messages with it over stdin/stdout. The MCP SDK handles that plumbing. `server.py` just defines the tool as a plain Python function.

## API reference: `get_certification`

**Purpose:** Returns details for one Claude certification, or for all of them. Claude calls this tool when you ask about a certification.

**Signature**

```python
get_certification(cert_id: str) -> dict
```

**Parameters**

| Name | Type | Required | Example | Description |
|------|------|----------|---------|-------------|
| `cert_id` | string | Yes | `"CCAR-P"` | A certification ID from the table above, or `"all"` |

**Example request** (what Claude sends when you ask "Tell me about the CCAR-P certification")

```json
{
  "name": "get_certification",
  "arguments": { "cert_id": "CCAR-P" }
}
```

**Example response**

```json
{
  "id": "CCAR-P",
  "name": "Claude Certified Architect Professional",
  "level": "Professional",
  "cost": "$175",
  "questions": null,
  "time_limit_minutes": 120,
  "passing_score": 720,
  "url": "https://www.pearsonvue.com/anthropic",
  "description": "Professional-level certification for architects who design production Claude systems.",
  "access": "Partner Network only"
}
```

**Fields**

| Field | Meaning |
|-------|---------|
| `id` | Certification ID used for lookups |
| `name` | Full certification name |
| `level` | Foundations or Professional |
| `cost` | Exam cost in USD, before any partner discount |
| `questions` | Number of exam questions, or `null` if not published |
| `time_limit_minutes` | Exam time limit |
| `passing_score` | Minimum passing score |
| `url` | Official certification page, or `null` if not listed |
| `description` | One-sentence summary of who the certification is for |
| `access` | Who can take the exam, such as `"Partner Network only"` |

**Passing `"all"`** returns a wrapper object with one record per certification:

```json
{
  "certifications": [
    {
      "id": "CCAO-F",
      "name": "Claude Certified Associate Foundations",
      "level": "Foundations",
      "cost": "$99",
      "questions": null,
      "time_limit_minutes": 120,
      "passing_score": 720,
      "url": null,
      "description": "Foundations-level certification for associates new to Claude.",
      "access": "Partner Network only"
    }
  ]
}
```

The list is shortened here. The real response includes all four certifications.

**Errors**

- **Unknown ID:** the tool returns an error message and the list of valid IDs, instead of failing. For example:

```json
{
  "error": "Certification 'XYZ' not found.",
  "valid_ids": ["CCAO-F", "CCDV-F", "CCAR-F", "CCAR-P"]
}
```

## Installation

**Requirements:** Python 3.10+

1. Clone the repo:
   ```bash
   git clone https://github.com/elizabeth-shin/cert-mcp-server.git
   cd cert-mcp-server
   ```

2. Create and activate a virtual environment (recommended):
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate   # macOS / Linux
   # .venv\Scripts\activate    # Windows
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Verify it starts up:
   ```bash
   python server.py
   ```
   You should see the server waiting for input (press Ctrl-C to stop).

## Connect to Claude Desktop

1. Open Claude Desktop → **Settings → Developer → Edit Config** (or open `claude_desktop_config.json` directly).

2. Add an entry under `mcpServers`:
   ```json
   {
     "mcpServers": {
       "cert-lookup": {
         "command": "/path/to/cert-mcp-server/.venv/bin/python",
         "args": ["/path/to/cert-mcp-server/server.py"]
       }
     }
   }
   ```
   Replace `/path/to/cert-mcp-server` with the absolute path to the cloned directory.

   > **Tip:** To find the absolute path, run `pwd` inside the repo directory.

3. Save the file and **restart Claude Desktop**.

4. In a new conversation, look for **"Cert Lookup"** in the connected-servers list (the plug icon). You can now ask Claude things like:
   - *"What are all the available Claude certifications?"*
   - *"Tell me about the CCAR-P certification."*

## Adding or updating certifications

Edit `certifications.json` directly. No code changes needed. Each entry follows this shape:

```json
{
  "id": "CERT-ID",
  "name": "Full Certification Name",
  "level": "Foundations | Professional",
  "cost": "$XX",
  "questions": null,
  "time_limit_minutes": 120,
  "passing_score": 720,
  "url": null,
  "description": "One sentence on who this certification is for.",
  "access": "Partner Network only"
}
```

`questions`, `url`, and `access` can be `null` when they aren't published. The server picks up changes on the next tool call without a restart.

## Data sources

- [Claude Partner Network certifications FAQ](https://anthropic-partners.skilljar.com/page/faq-certifications): access, cost, time limit, passing score
- [Four role-based Claude certifications](https://claude.com/blog/four-role-based-claude-certifications): official certification names

## Project structure

```
cert-mcp-server/
├── server.py            # MCP server + tool definition
├── certifications.json  # Certification data
├── requirements.txt     # Python dependencies
└── README.md
```
