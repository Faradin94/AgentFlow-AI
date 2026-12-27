# <img src="AgentFlow-icon.svg" width="38" alt=""> AgentFlow AI
**Intelligent Automation. Human Control.**  
Fardin Awati · AI-assisted engineering portfolio · Private implementation

AgentFlow AI helps operations teams check orders, validate invoices, analyze sales and prepare email drafts. Reviewers can inspect the evidence and approve a proposed action before it changes a sandbox record.

![Python](https://img.shields.io/badge/Python-3.12-35659a) ![FastAPI](https://img.shields.io/badge/API-FastAPI-00836b) ![React](https://img.shields.io/badge/UI-React%20%2B%20TypeScript-5146dc) ![LangGraph](https://img.shields.io/badge/Agents-LangGraph-23324c) ![MCP](https://img.shields.io/badge/Tools-MCP-434966)

![AgentFlow operations overview](Dashboard.png)

## When a customer reports damage, who decides?

Support teams need to match an order, locate the right policy and explain a resolution. Asteron Commerce Private Limited is a fictional Indian retailer used to demonstrate that process. AgentFlow captures the order, policy, proposed reply and human decision together. The sandbox updates a local ticket after approval. No refunds or emails are issued.

| Business request | Technical approach | Result |
|---|---|---|
| Damaged order | Customer match, MCP lookup and eligibility rule | Reviewed ticket resolution |
| Vendor invoice | PDF or OCR, decimal math and duplicate check | Approved record or exception |
| Monthly sales | CSV or Excel, row validation and integer paise | Monthly chart and downloadable report |
| Inbox triage | Intent rules and contextual draft | Approved local draft |

## Architecture

```mermaid
flowchart TD
 UI[React workspace] --> A[FastAPI permission checks]
 A --> S[(SQL job and review state)]
 S --> W[Checkpoint worker]
 W --> G[LangGraph task steps]
 G --> T[Policy tool and local calculations]
 G --> M[Optional model advisory]
 W --> R[Human decision]
 R --> C[Approved sandbox record]
```

The offline path uses fixed templates, nine role profiles and deterministic functions. A separate model adapter can request advisory tool calls. Live performance has not been verified. Human authorization stays in the server. The builder accepts bounded linear paths with mandatory controls.

## Inspect a supervised demonstration

1. Ask for a private walkthrough. Start at **Try sample workflow** and inspect order AF-1001 and the damage policy.
2. Review the draft, approve the action, then open the ticket and audit history.
3. Run a deliberately inconsistent invoice to see a blocked write. Compare it with the automatic Sales report.

![Approval evidence](Monitor.png)

## Offline evaluation

| Domain | Expected results matched | Completed | Expected failures | Rejected |
|---|---:|---:|---:|---:|
| Support | 15/15 | 8 | 6 | 1 |
| Invoice | 15/15 | 3 | 11 | 1 |
| Sales | 15/15 | 8 | 7 | 0 |
| Email | 15/15 | 11 | 3 | 1 |

All 60 scripted expectations matched. The local SQLite harness measured 121.62 ms mean and 702.35 ms nearest-rank P95 including scripted decisions. Human waiting, browser round trips and hosted inference were excluded. These figures describe one synthetic test run. Production reliability, AI quality and business savings remain unmeasured.

[Builder](Builder.png) · [Analytics](Analytics.png) · [Mobile workspace](Mobile.png) · [Dark theme](Dark.png)

## Interface gallery

Explore the [launch page](Landing.png), [workspace](Workspace.png), [agent profiles](Agents.png), [workflow library](Templates.png), [review queue](Approvals.png) and [impact calculator](Impact.png). The calculator shows hypothetical inputs. The dashboard shows actual sandbox activity. These views use the same underlying application.

## Availability

© 2026 Fardin Awati. All rights reserved for original materials. This showcase contains documentation and screenshots only. Application source, deployment files, data and configuration remain private. No open-source license is granted. Private demonstrations are available by arrangement.

