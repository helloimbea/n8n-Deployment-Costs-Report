# Deployment Costs Report · n8n automation

An n8n workflow that turns two raw ERP exports into a monthly cost report and emails it to every cost owner, with a small admin page so the business team can maintain contacts and recipients themselves.

> This is a portfolio version of an automation I built and run in production for an HR team. The company (Northwind Energy), people, systems and data are fictional. The architecture and the logic are the real ones.

![n8n](https://img.shields.io/badge/n8n-workflow-EA4B71) ![nodes](https://img.shields.io/badge/nodes-106-informational) ![Outlook](https://img.shields.io/badge/Microsoft-Outlook-0078D4)

## The problem

Every month the People Operations team had to:

1. Download two reports from the ERP (engineers on deployment, and their cost lines).
2. Join them by hand in Excel.
3. Work out which cost owner is responsible for each business unit, including a business unit shared by two owners.
4. Send each owner a file with only their rows, plus a full report to Finance.

It took hours, was easy to get wrong, and depended on one person.

## The solution

```mermaid
flowchart LR
    subgraph Ingestion [Event-driven ingestion]
        A1[ERP email: Deployments] --> B1[Clean + dedupe] --> C1[(Deployments)]
        A2[ERP email: Cost Lines] --> B2[Clean + parse amounts] --> C2[(Cost Lines)]
    end
    S[Monthly schedule / manual run email] --> F{Both tables<br>loaded today?}
    C1 -.-> F
    C2 -.-> F
    F -- no --> X[Failure alert<br>naming the missing export]
    F -- yes --> J[Join by engineer<br>+ by business unit]
    K[(BU Contacts)] --> J
    J --> R[Contact rule<br>for shared BU] --> T[(Report table)]
    T --> G[Global report XLSX]
    T --> L[One XLSX per cost owner<br>queue-based loop]
    L --> D[Source data XLSX]
    P[Admin page<br>login + sessions] --> K
```

### 1. Ingestion
The ERP emails each export to a shared mailbox. An Outlook trigger with a server-side filter picks it up, keeps only the newest email, and replaces the matching Data Table. A cleaning step:
- maps ERP headers to columns, ignoring case, accents and punctuation;
- normalises dates (`31.12.2026`, `31/12/2026`, Excel serials) to `yyyy-MM-dd`;
- parses amounts in both `1.234,56-` and `1,234.56` styles, including negative signs;
- drops blank, repeated-header and subtotal lines.

### 2. Freshness check
On day 3 at 08:00, or when someone emails `n8n Run - Deployment Costs`, the workflow checks that both exports were loaded that same day. If one is missing, the support recipients get an email saying which one and how to re-run, instead of a report that mixes two months.

### 3. Report build
Cost lines are joined to deployments by `Engineer_ID`, then to the contact list by business unit. Business unit 4100 is shared by two owners (`First / Second`): rows from the RD division go to the first owner, all others to the second.

### 4. Distribution
- **Global report** with every row, to Finance.
- **One file per cost owner** with only their rows. Contacts are queued in a Data Table and removed after each email, so a failure mid-loop is easy to spot and resume.
- **Source data report** with the three tables used, for auditing.

### 5. Admin page
Served by n8n itself at `/webhook/deploy-cost-admin`:
- login with the password hashed in the browser (SHA-256) and 30-minute session tokens, with expired sessions cleaned up on each visit;
- inline editing of contacts and email recipients;
- full replacement of the contact list from an XLSX, validated (required columns, no duplicate business units) **before** anything is deleted.

![Admin page](docs/admin-page-preview.png)

## Design decisions

| Decision | Why |
|---|---|
| Email triggers with server-side filters | Executions are billed. A poll that finds nothing never starts an execution, and no extra schedules were added. |
| Full table replacement on each export | Re-running a job is always safe and never duplicates data. |
| Freshness check before building | The report is only built when both sources are from the same day. |
| Contacts and recipients in Data Tables | The business team updates them through the admin page; nobody has to open n8n. |
| Validation before destructive steps | An uploaded contact file is checked before the table is cleared. |

## Repository contents

```
workflow/deployment-costs-workflow.json   n8n workflow (import via "Import from file")
docs/admin-page-preview.png               admin page screenshot (sample data)
```

## Running it yourself

1. Import `workflow/deployment-costs-workflow.json` into n8n.
2. Create these Data Tables and replace each `REPLACE_WITH_<NAME>_TABLE_ID` placeholder with the table's ID. All columns are text except `Amount`, which is a number.

| Placeholder | Table | Columns |
|---|---|---|
| `DEPLOYMENTS` | Deployments (ERP export) | Engineer_ID, Full_Name, Worker_Subgroup, Job_Title, Sub_Area, Payroll_Area, Org_Unit, Status_Code, Status_Detail, Division_Code, Global_ID, Client_Site, Deployment_Start, Deployment_End, Deployment_Type, Site_Coordinator, Destination, Supervisor, Supervisor_Area |
| `COST_LINES` | Cost Lines (ERP export) | Engineer_ID, Cost_Code, Cost_Description, Full_Name, Amount, Quantity, Period_Start, Period_End, Cost_Center, Worker_Group, Payment_Date, Payroll_Area, Business_Unit, Worker_Subgroup, Description, Account_Code, Account_Description, Unit, Account_Type, GL_Account, GL_Account_2, Record_Status, Posting_Period, Company_Code, Reason |
| `BU_CONTACTS` | BU Contacts | BU_Code, Contact, BU_Label |
| `FINAL` | Deployment Cost Report | Contact, BU_Label, Global_ID, Destination, Site_Coordinator, Division_Code, Client_Site, Full_Name, Cost_Description, Amount, Deployment_Start, Deployment_End, Deployment_Type, Supervisor, Supervisor_Area, Cost_Center |
| `QUEUE` | Contact Queue | Contact |
| `RECIPIENTS` | Email Recipients | Email_Type, Recipients |
| `USERS` | Admin Users | Username, PasswordHash (SHA-256 hex), Active |
| `SESSIONS` | Admin Sessions | Token, Username, ExpiresAt |

3. In **Email Recipients**, add one row for each email type: `Global Report`, `Report per Contact`, `Source Data Report`, `Processing Failure`.
4. Select a Microsoft Outlook credential on the 3 triggers and the 5 send nodes.
5. Add an admin user. Its `PasswordHash` is the SHA-256 hex of the password, for example `echo -n 'your-password' | sha256sum`.

## Tech

n8n (Data Tables, Code nodes in JavaScript, Merge, Split in Batches, Webhooks), Microsoft Outlook via Microsoft Graph, and vanilla HTML/CSS/JS for the admin page.
