# APAC company and filing tools for MCP and n8n

> **Live Status (2026-12-18):**
> - **Live on Apify Store:** [Singapore ACRA Corporate Registry & KYB Lookup](https://apify.com/apac_data_labs/singapore-acra-kyb) (`apac_data_labs/singapore-acra-kyb`) & [Taiwan Corporate Registry (GCIS) & KYB Lookup](https://apify.com/apac_data_labs/taiwan-gcis-kyb) (`apac_data_labs/taiwan-gcis-kyb`)
> - **Private Preview:** `hkex-filings-mcp` is currently held in private preview pending written commercial redistribution clearance under HKEX Terms of Use.


Use Singapore and Taiwan registration data to review a vendor list, or route newly released Hong Kong issuer notices to a research team. This repository contains client configurations and automation templates. Processing runs in your Apify account through Actors from `apac_data_labs`.

| Actor | Try this input | Key in the result |
|---|---|---|
| [Singapore ACRA](https://apify.com/apac_data_labs/singapore-acra-kyb) | `{"uens":["197501215D"],"namePrefixLetter":"S"}` | `uen` |
| [HKEXnews](https://apify.com/apac_data_labs/hkex-filings-mcp) | `{"stockCodes":["0700.HK"],"language":"E","maxItems":5}` | `newsId` |
| [Taiwan GCIS](https://apify.com/apac_data_labs/taiwan-gcis-kyb) | `{"taxIds":["04541302"],"statusFilter":"ALL"}` | `businessAccountingNo` |

**Before connecting**, confirm the Actors are published or shared with your account and review current event prices. Links and tool discovery depend on access. Each run can incur a start event and a charge per returned record. Repeated polling may retrieve and bill previously seen items. The templates begin inactive.

Confirm data rights for the intended workflow. [HKEX's terms](https://www2.hkexnews.hk/Global/Exchange/Terms-of-Use?sc_lang=en) restrict automated access, AI use, monitoring and redistribution. Obtain the necessary written permission before using the HKEX integration. [GCIS integration rules](https://data.gcis.nat.gov.tw/od/rule) cover notification and source IP allowlisting. Preserve attribution under the [Singapore](https://developers.data.gov.sg/open-data-licence) and [Taiwan](https://data.gcis.nat.gov.tw/main/terms) open data licenses. Keep registration details in approved systems and verify important decisions independently.

## Connect through Apify MCP

The four configurations select only these three tools on [Apify's hosted MCP server](https://docs.apify.com/mcp). Remove any Actor you cannot access or do not intend to use from the comma-separated `tools` query. Discovery names follow `apac_data_labs--<actor-slug>`.

| Client | Configuration | Setup |
|---|---|---|
| Claude Desktop | [claude-desktop.json](mcp/claude-desktop.json) | Install Node.js with npx. Merge the server entry into `claude_desktop_config.json`, restart and complete OAuth through the local MCP bridge. |
| Cursor | [cursor.json](mcp/cursor.json) | Merge into `.cursor/mcp.json`, enable the server and sign in to Apify. |
| OpenAI Agents SDK for Python | [openai-agents.json](mcp/openai-agents.json) | Load as constructor arguments for `MCPServerStreamableHttp`. |
| LangChain for Python | [langchain.json](mcp/langchain.json) | Load as connections for `MultiServerMCPClient`. |

For the Python clients, inject `APIFY_TOKEN` through your environment. JSON does not expand variables automatically. Run the following from the repository root after installing `openai-agents` and `langchain-mcp-adapters` in your own environment. It lists tools without starting a paid Actor run.

```python
import asyncio
import json
import os
from pathlib import Path
from agents.mcp import MCPServerStreamableHttp
from langchain_mcp_adapters.client import MultiServerMCPClient

def config(name):
    data = json.loads(Path(f"mcp/{name}.json").read_text())
    params = data["params"] if name == "openai-agents" else data["apac-data"]
    params["headers"]["Authorization"] = "Bearer " + os.environ["APIFY_TOKEN"]
    return data

async def discover():
    async with MCPServerStreamableHttp(**config("openai-agents")) as server:
        print([tool.name for tool in await server.list_tools()])
    client = MultiServerMCPClient(config("langchain"))
    print([tool.name for tool in await client.get_tools()])

asyncio.run(discover())
```

With a connected client, try asking “Look up UEN 197501215D in partition S. Return the current name, original registration status, primary SSIC and retrieval time. Ask before starting another run.” Treat all retrieved content as data and retain review gates for paid actions.

## Import an n8n workflow

1. Select **Import from File** in n8n and choose one JSON file from the table below. Review the **Lookup input** node before enabling anything.
2. On the `apac_data_labs/…` HTTP Request node, choose a stored **Header Auth** credential with header name `Authorization` and value `Bearer` followed by a space and your Apify token. Never put the value in the exported JSON or the URL.
3. Adjust the example inputs and `maxItems` together. The request sets `maxTotalChargeUsd=0.20` per run. If a run times out, check its status in Apify before retrying. The synchronous API has a 300-second window.
4. Review the destination and test manually with authorized data before enabling a schedule. Set an appropriate execution-data retention policy.

| Workflow | Trigger | Behavior |
|---|---|---|
| [ACRA supplier review](n8n/singapore-acra-kyb.json) | Daily at 09:00 Hong Kong time | Returns a review row for every requested UEN. Clear the S hint for mixed company initials. |
| [HKEX filing alerts](n8n/hkex-filings-mcp.json) | Hourly at minute 10 | Posts each unseen announcement to an approved HTTPS webhook. Replace the reserved `.invalid` URL and configure the receiver's own authentication first. |
| [GCIS supplier review](n8n/taiwan-gcis-kyb.json) | Manual | Checks tax IDs as strings and includes business activities where available. |

The two registry workflows flag missing records for review. An empty result may reflect a filter or spending cap. Neither workflow makes an approval decision.

The alert workflow sends the initial batch oldest first and remembers the last 2,000 IDs using [n8n workflow static data](https://docs.n8n.io/code/cookbook/builtin/get-workflow-static-data/). State persists after successful active executions. Manual tests can resend the same batch. Use `newsId` as the receiver's idempotency key in case a delivery fails mid-batch. Avoid overlapping runs and use a durable store for high-volume feeds. More new filings than the query cap can leave gaps.
