# UC1 – Invoice Approval Request (Action Center)

Human-in-the-loop invoice approval built with a UiPath **long-running workflow** and **Action Center**. Invoices over $5,000 go to a manager for approval, and the robot is not tied up while it waits.

---

## Business problem

Accounts Payable must not pay high-value vendor invoices without a manager's approval. Done manually, the AP team chases approvals by email, decisions get lost, and nobody can see which invoices are still waiting. A normal bot doesn't help either, because it would sit idle (and hold a license) for hours or days while the manager decides.

**Analogy:** a leave request. You apply, the system waits, your manager approves, and the system carries on.

## Solution overview

- The robot reads the invoice list from Excel.
- **$5,000 or less** → auto-approved by the business rule.
- **Over $5,000** → the robot creates an approval form in **Action Center**, assigns it to the approver, and the job **suspends**.
- The manager opens the task, reads the invoice details (read-only), adds a comment and clicks **Approve** or **Reject**.
- Orchestrator **resumes** the job automatically, and the robot writes Status, ApprovedBy and Comments to an output Excel file.

## UiPath features used

| Feature | Where it is used |
|---|---|
| Long-running workflow (Supports Persistence) | Job suspends while waiting for a human, and resumes after the decision |
| Create Form Task + Form Designer | Approval form with read-only invoice fields, a comments box and Approve / Reject buttons |
| Assign Tasks | Assigns each task to the approver (read from an Orchestrator Asset) |
| Wait for Form Task and Resume | Suspends the job; returns the button clicked (`approve` / `reject`) and the comments |
| Action Catalog | Groups all UC1 tasks under `UC1_InvoiceApproval` in Action Center |
| Orchestrator Assets | Input file path, sheet name and approver email kept out of the code |
| Workbook activities (Excel) | Read and write Excel without opening the Excel application |
| Background process + Run as Myself | Published job started from Orchestrator and run in the background |

## How it works

1. **Get Orchestrator Asset** ×3: input file path, sheet name and approver email.
2. **Create Folder + Copy File**: make an output copy, so the input file is never changed.
3. **Read Range Workbook**: load invoices into a DataTable.
4. **While loop** over the rows, using a row number (not For Each Row, because a DataRow can't be saved when the job suspends):
   - Amount **> $5,000** → Create Form Task → Assign Tasks → check for failed assignments (log + throw) → **Wait for Form Task and Resume** → Status = Approved / Rejected.
   - Amount **≤ $5,000** → Status = Auto-Approved.
   - **Write Cell Workbook** ×3: Status, ApprovedBy, Comments in the output file.

**Job states seen in Orchestrator:** Pending → Running → **Suspended** (waiting for the manager) → Running → Suspended → Running → **Successful**.

### Design decisions

- **Assets instead of hard-coded values:** the repo is public, and the settings can change without a code change.
- **Output copy instead of editing the input:** the demo can be re-run, and personal data stays out of the repo (the `Output/` folder is git-ignored).
- **Fail loudly on assignment errors:** Assign Tasks returns failures in a list instead of always throwing. The workflow checks that list and throws, so the job goes **Faulted** instead of waiting forever on a task nobody can see.
- **Background process:** the workflow needs no desktop (no Excel window, no UI), so it is published as a background process.
- **Boundary rule:** exactly $5,000 is auto-approved ("over $5,000" needs approval).

## Screenshots

| Step | Screenshot |
|---|---|
| Approval form (Form Designer) | ![Form Designer](screenshots/01-form-designer.png) |
| Task in Action Center (read-only fields) | ![Action Center task](screenshots/02-action-center-task.png) |
| Job suspended in Orchestrator | ![Job suspended](screenshots/03-orchestrator-job-suspended.png) |
| Job logs: suspend → resume → decision | ![Job logs](screenshots/04-orchestrator-job-logs.png) |
| Job successful | ![Job successful](screenshots/05-orchestrator-job-successful.png) |
| Output Excel (approver email hidden) | ![Output Excel](screenshots/06-output-excel.png) |

## How to run

**Prerequisites:** UiPath Automation Cloud (Community plan is enough), Studio, and an Orchestrator folder (this demo uses **Shared**) that has a connected machine with an unattended runtime.

1. **Assets** (Text, in the folder):
   - `UC1_InvoiceFilePath` = full path to `sample-data/Invoices.xlsx`
   - `UC1_InvoiceSheetName` = `Invoices` (the sheet to read and update)
   - `UC1_ApproverEmail` = the Action Center user who approves
2. **Action Catalog:** `UC1_InvoiceApproval`.
3. Open `src/UC1_InvoiceApproval` in Studio and **Publish** to the Orchestrator tenant feed.
4. In the folder, **add the process** from the published package.
5. **Start the job.** On the Community plan this demo used **Run as Myself (Personal automation)** with the user's workspace machine template added to the folder.
6. In **Action Center → Inbox → Pending**, open each task, add a comment, then **Approve** or **Reject** → **Complete**.
7. When the job is **Successful**, open `sample-data/Output/Invoices_Processed.xlsx`.

**Test from Studio:** Run File → the run pauses at the first approval → complete the task in Action Center → click **Resume** in Studio.

### Production setup (what I would use in a real company)

- A **robot account** on a **machine template** connected with **client credentials** (machine key), on a **service-mode** robot, so the robot can log on and resume jobs without anyone signed in.
- A **least-privilege role** for the robot: Assets View, Actions View/Edit/Create, **Action Assignment** View/Create/Edit, Action catalogs View.

## Sample data

`sample-data/Invoices.xlsx` contains 4 dummy invoices:

| InvoiceID | Amount | Expected result |
|---|---|---|
| INV-1001 | 3,200 | Auto-approved |
| INV-1002 | 7,850 | Sent for approval |
| INV-1003 | 12,400 | Sent for approval |
| INV-1004 | 4,999 | Auto-approved (edge case just under the limit) |

## What I learned

- How long-running workflows **suspend and resume**, and why every variable in scope must be serializable (no DataRow).
- **Starting vs resuming** a job: Studio needs a manual Resume, an attended start from Assistant can't auto-resume, and automatic resumption needs a connected unattended host in the folder.
- **Licensing:** having an unattended runtime is not enough. A machine must be connected to the template that holds it, and the folder must include that template.
- Assign Tasks can **fail silently**, so the failure list must be checked.
- Practical gotchas in Studio 2027: no "Orchestration Process" template (set Supports Persistence manually), the Excel File field's Local file vs File resource mode, and Form Designer Columns size `xs` so buttons stay side by side.
