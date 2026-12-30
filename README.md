[![AgentFlow AI — Review the evidence before a workflow acts. 60 scripted scenarios, 30 completions, 27 expected failures and 3 reviewer rejections.](overview-card.svg)](#offline-evaluation)

![Python](badge-python.svg) ![FastAPI](badge-fastapi.svg) ![React and TypeScript](badge-react.svg) ![LangGraph](badge-langgraph.svg) ![MCP](badge-mcp.svg)

**AgentFlow AI helps an operations team decide when software can act on its behalf.** It checks orders, validates invoices, analyzes sales and drafts replies. For a damaged order, a reviewer can inspect the proposed resolution and its evidence before the server updates a sandbox ticket.

[Walkthrough](#inspect-a-supervised-demonstration) · [Architecture](#architecture) · [60 test cases](#offline-evaluation) · [Interface gallery](#interface-gallery) · [Access](#availability)

[![AgentFlow operations dashboard showing three completed runs and three awaiting review](Dashboard.png)](Dashboard.png)

*The dashboard shows six demonstration runs at a fictional retailer. The [offline evaluation](#offline-evaluation) covers a separate set of 60 scripted cases.*

## When a customer reports damage, who decides?

A support agent has to match the customer to the order, check the damage policy and offer an eligible remedy. If the draft looks plausible but references the wrong order, an automated update could make a bad situation worse.

AgentFlow keeps the order, policy, proposed reply and human decision together. In this demonstration for **Asteron Commerce Private Limited**, the software can update a local record after approval. It cannot issue a refund or send an email.

| Team | What AgentFlow checks | What the team receives |
|---|---|---|
| Customer support | Customer match, policy lookup and eligibility | Ticket resolution for review |
| Accounts payable | PDF or OCR input, decimal arithmetic and duplicate invoices | Record to approve or an exception to investigate |
| Sales operations | CSV or Excel rows and totals in integer paise | Monthly chart and downloadable report |
| Inbox triage | Message intent and context | Local draft for approval |

## Inspect a supervised demonstration

1. Open **Try sample workflow**. Customer `C001` reports that the travel case in order `AF-1001` arrived damaged.
2. Inspect the policy and proposed offer of a replacement or store credit. The run below has reached **Review**. The **Commit** step is still pending.
3. Approve the proposal and inspect the ticket and audit history. In a second run, reject it and check that the change was withheld.
4. Try an inconsistent invoice to see a blocked write. Compare that with the sales workflow, which can generate a report automatically.

[![Support run paused at Review with a proposed replacement, reviewer controls, evidence and execution timeline](Monitor.png)](Monitor.png)

## Architecture

The diagram follows the support workflow. A checkpoint lets work pause while the reviewer considers the evidence.

```mermaid
flowchart TD
  UI["React workspace"] --> API["FastAPI permission check"]
  API --> SQL[("Job and review state")]
  SQL --> W["Checkpoint worker"]
  W --> G["LangGraph support steps"]
  G --> T["Order and MCP policy lookup"]
  T --> V["Verify proposed reply"]
  V --> R{"Reviewer decision"}
  R -->|Reject| B["Withhold ticket update"]
  R -->|Approve| A["Server checks approved proposal"]
  A -->|Match| C["Update sandbox ticket"]
  A -->|Mismatch| B
```

| Engineering decision | Implementation | Reason |
|---|---|---|
| Keep evidence visible | React and TypeScript show the draft, task progress and review controls together | A reviewer can investigate the recommendation before acting |
| Enforce approval on the server | Python and FastAPI check permissions and match the pending action to its approval | Changing a draft changes what the user would be authorizing |
| Bound the workflow | LangGraph steps, nine role profiles and fixed templates | The builder supports linear paths with mandatory checks |
| Preserve work between decisions | SQL stores job and review state, with SQLite in the local test harness | An approval can arrive after the initial processing step |
| Separate policy retrieval from calculation | Model Context Protocol (MCP) for policy lookup, deterministic functions for amounts and eligibility | A reviewer can trace a decision to a rule or a calculation |

The offline demonstration uses deterministic functions and templates. A separate, optional model adapter can propose tool calls. The server retains authorization. Live model behavior has yet to be evaluated.

## Offline evaluation

**All 60 scripted cases produced their expected outcomes.** Completion was correct for 30 cases. In the other 30, the expected behavior was a validation failure or a reviewer rejection. Counting every completed action as a success would miss whether the system stopped when it should.

| Workflow | Matched | Completed | Expected failures | Reviewer rejections |
|---|---:|---:|---:|---:|
| Support | 15/15 | 8 | 6 | 1 |
| Invoice | 15/15 | 3 | 11 | 1 |
| Sales | 15/15 | 8 | 7 | 0 |
| Email | 15/15 | 11 | 3 | 1 |
| **Total** | **60/60** | **30** | **27** | **3** |

The local SQLite harness recorded **121.62 ms mean** and **702.35 ms P95** using the nearest-rank method. Timings include scripted decisions and exclude human waiting, browser round trips and hosted inference.

This table summarizes one development run on synthetic records. The public showcase contains the aggregate results and interface captures. The test harness stays private. Production reliability, model accuracy and business savings remain unmeasured.

## Interface gallery

All screens use synthetic records. Select any image to inspect it at full size.

[![Workflow builder showing the path from order lookup through verification, review and commit](Builder.png)](Builder.png)

*The support template puts review before commit. Compare the same sequence with the [paused support run](Monitor.png).*

<details>
<summary>Approvals and execution analytics</summary>

Check which tasks still need a decision, then inspect the aggregate view of workflow activity.

[![Approval queue with tasks waiting for review](Approvals.png)](Approvals.png)

[![Workflow analytics dashboard](Analytics.png)](Analytics.png)

</details>

<details>
<summary>Mobile workspace and dark theme</summary>

Compare the compact workspace with the desktop interface in dark mode.

<a href="Mobile.png"><img src="Mobile.png" width="26%" alt="AgentFlow mobile workspace"></a>
<a href="Dark.png"><img src="Dark.png" width="70%" alt="AgentFlow desktop in dark mode"></a>

</details>

<details>
<summary>Launch page, task workspace, agents and templates</summary>

Follow the setup path from a new task to the roles and reusable workflows available to the operator.

[![AgentFlow launch page](Landing.png)](Landing.png)

[![Task workspace for starting a new request](Workspace.png)](Workspace.png)

[![Agent role profiles](Agents.png)](Agents.png)

[![Workflow template selection](Templates.png)](Templates.png)

</details>

<details>
<summary>Impact calculator</summary>

Explore hypothetical time and cost assumptions. Actual savings would need a customer pilot.

[![Impact calculator with illustrative inputs](Impact.png)](Impact.png)

</details>

## What to validate next

- **Workflow coverage.** Test more cases where an order or policy changes while a reviewer is deciding.
- **Model advice.** Compare proposed tool calls with the deterministic path on the same held-out requests.
- **Operational impact.** Measure human review time, corrections and incorrect actions in a supervised pilot before estimating savings.

## Availability

This AI-assisted project is a public showcase of a private application. Ask for a supervised walkthrough to compare a successful resolution, an invalid invoice and a rejected proposal.

Application source, deployment files, data and configuration remain private. No open-source license is granted for the original materials.

---

[Fardin Awati](https://github.com/Faradin94) · Applied AI engineering · India · [LinkedIn](https://www.linkedin.com/in/mr-fardin-a-47b167175) · [Discuss AgentFlow AI](mailto:fardinawati82@gmail.com?subject=AgentFlow%20AI%20walkthrough)

<sub>© 2026 Fardin Awati. Third-party materials retain their original licenses.</sub>
