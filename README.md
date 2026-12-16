# UiPath Agentic Invoice Automation – Portfolio

Hands-on UiPath portfolio built around one business story: **Vendor Invoice Processing (Accounts Payable)**.
Each use case shows a different UiPath capability, and they all come together in one end-to-end Maestro process.

## How the pieces fit
- **Robot (RPA):** types data into systems
- **Document Understanding / IXP:** reads documents and extracts data
- **Agent:** makes judgment calls (e.g., "Is this invoice suspicious?")
- **Action Center:** a human approves or corrects
- **Maestro:** runs the whole process end to end (agents + robots + people)

## Use cases

| # | Use case | Main feature | Status |
|---|---|---|---|
| 1 | [Invoice Approval Request](UC1-ActionCenter-InvoiceApproval) | Action Center | ✅ Completed |
| 2 | [Standard Invoice Data Extraction](UC2-DocumentUnderstanding-InvoiceExtraction) | Document Understanding | Planned |
| 3 | [Vendor Contract Key-Terms Extraction](UC3-IXP-ContractTermsExtraction) | IXP (Generative Extraction) | Planned |
| 4 | [Invoice Exception Agent](UC4-AgentBuilder-InvoiceExceptionAgent) | Agent Builder | Planned |
| 5 | [End-to-End Invoice-to-Pay](UC5-Maestro-InvoiceToPay) | Maestro (BPMN) | Planned |
| 6 | [AI Center Concepts](UC6-AICenter-Concepts) | AI Center (concepts) | Planned |

## Notes
- All data in this repo is dummy/sample data.
- No credentials, API keys or tenant URLs are stored here; Orchestrator Credential Assets are used instead.

## Author
Jeganath Prabu – Senior RPA Developer (UiPath)