# Experience Card: Churn Propensity

- Churn Insights (Insights Panel and High Churn Customer Drilldown)
- Customer Level Propensity
- Request Export and Reports Tray

figma-url:

---

## Overview

Adobe provides churn propensity data for a partner's customers. Partners can get this data in two ways. **Data exports** create an asynchronous, downloadable CSV report of churn propensity for all of a partner's resellers or for selected resellers. The **Recommendations API** returns churn propensity for one customer, for each product category (Creative Cloud and Document Cloud).

This experience uses the [Data exports](https://developer.adobe.com/vipmp/docs/data-exports/) report APIs (`/v3/reports`) and the Recommendations API (`POST /v3/recommendations` with `includePropensity: ["churn"]`). It covers three areas where partners use churn propensity:

1. **Churn Insights**: a summary card on the Resellers and Customers pages. It shows how many customers have `HIGH` churn propensity, grouped by how soon they renew. Selecting a count opens the list of those customers. The list can be filtered by renewal window, and each customer opens their Customer Details page.
2. **Customer Level Propensity**: a **Customer Propensity** tab on the Customer Details page. It shows that customer's churn propensity for each product category.
3. **Request Export and Reports Tray**: partners can request a churn report for all resellers or for one reseller, follow its status, and download it when it is ready.

---

## Goals

- Partners can see how many customers have `HIGH` churn probability across all resellers or for one reseller.
- Partners can see those customers grouped by days until their Anniversary Date.
- Partners can move from a count to the customer list, then to one customer's details, with filters and context kept.
- Partners can see a customer's churn propensity for each category, with the reasons and refresh date.
- Partners can create a churn report for partner or reseller scope without creating duplicates while a matching report is in progress.
- Partners can view previous reports and their statuses, and download completed reports. Each download uses a new link.

---

## Surface 1 — Churn Insights

Churn Insights has two parts: the **Insights Panel**, which shows the counts, and the **High Churn Customer Drilldown**, which lists the customers behind those counts. Both use the same partner-level churn report and the same renewal-window rules.

### Insights Panel

#### Entry points

| Page | Scope shown | Caption |
|---|---|---|
| **Resellers** page (partner landing page) | Partner level: all customers across all resellers | *"Customers across all resellers"* |
| **Customers** page for a reseller (opened from a reseller row, with a reseller ID in context) | One reseller: only that reseller's customers | *"Customers for this reseller"* |

The panel is a side card next to the main list. It does not appear on the Customers page when no reseller is selected.

#### Preparing the insights

Both pages use **one partner-level churn report**. The reseller view uses that reseller's part of the same report. It does not request a separate reseller-level report.

When the partner opens an eligible page, the app prepares the insights once per session. Moving between eligible pages does not start the work again.

1. **Create a report.** Call [Create report](../APISpec/churn-propensity-apispec.md#create-report) (`POST /v3/reports`) with:
   ```json
   {
     "scope": { "level": "partner" },
     "datasets": [{ "dataset": "propensity", "type": "churn", "filters": { "probability": ["HIGH"] } }],
     "format": "csv"
   }
   ```
   - `202 Accepted`: save the returned `reportId`.
   - `400` with code `4122` (a matching report is already `INITIATED` or `IN_PROGRESS`): read the existing `reportId` from `additionalDetails` (`"reportId: <id>"`) and poll that report. Do not show an error.
2. **Poll the report status.** Call [Get report status](../APISpec/churn-propensity-apispec.md#get-report-status) (`GET /v3/reports/{reportId}`).
   - Repeat about every **5 seconds** for up to **5 minutes**.
   - If the status is `COMPLETED`, continue to step 3.
   - If the status is `FAILED` or `ARCHIVED`, show the error state. A retry creates a new report.
   - If the status is still `INITIATED` or `IN_PROGRESS` after the polling time limit, show the timeout error state.
3. **Build the summary.** Download the CSV from the report's `downloadLink.url` (see [Report file format](../APISpec/churn-propensity-apispec.md#churn-report)) and count the customers. A customer counts as high churn if **either** the Creative Cloud **or** Document Cloud probability is `HIGH`.

#### Screen layout

- **Caption**: changes by page scope. See the table above.
- **Heading**: a large high-churn total followed by a title.
- **Renewal buckets**: three rows. Each row has a label and a count.

| Bucket label | Rule (days from today, UTC, to the customer's AD) |
|---|---|
| Renewing within 30 days | 0–30 days |
| Renewing in 31-60 days | 31–60 days |
| Renewing after 60 days | More than 60 days |

#### States

| State | Title | Content |
|---|---|---|
| Creating or polling the report | *"Gathering churn insights"* | Spinner with *"Waiting for the report to finish generating..."* |
| Report completed; building the summary | *"Gathering churn insights"* | Spinner with *"Report available. Assembling churn insights..."* |
| Ready, with high-churn customers in scope | **{total}** *"High churn propensity"* | The total and each bucket count are links to the Drilldown |
| Ready, with zero high-churn customers in scope | *"No High Churn propensity"* | No total and no buckets |
| Polling timed out | — | *"Your report is taking longer than expected. Please try again shortly."* |
| Any other failure: create, status, `FAILED` or `ARCHIVED` report, or CSV processing | — | *"Churn insights are temporarily unavailable. Please try again shortly."* |

On the reseller-scoped page, if the reseller has no rows in the report, the panel shows the zero state. It does not show an error.

#### Navigation to Drilldown

Selecting a count opens the High Churn Customer Drilldown for the same report:

- **Total**: opens with the **All** renewal filter.
- **Bucket count**: opens with that bucket's renewal filter.
- **From a reseller's Customers page**: the drilldown shows only that reseller's customers.

### High Churn Customer Drilldown

#### Entry point

Partners open this page from a count link in the Insights Panel. Partners can bookmark or share the page, and it opens with the same scope and filter.

#### Loading the page

Load the high-churn customers from the same report as the Insights Panel. Get a new download link with `GET /v3/reports/{reportId}` first. When the drilldown was opened for one reseller, show only that reseller's customers. Renewal windows use the same rules as the Insights Panel.

**Loading state:** skeleton cards.

#### Screen layout

- **Breadcrumb**:
  - Partner scope: Resellers > High churn propensity customers
  - Reseller scope: Resellers > Customers > High churn propensity customers
  - **Customers** returns to that reseller's Customers page.
- **Page title**: *"High churn propensity customers"*
- **Filter by** picker: **All**, **Renewing within 30 days**, **Renewing in 31-60 days**, and **Renewing after 60 days**. Changing the filter updates the list.
- **Customer grid**, with **100 customers per page**. Each card shows:
  - Customer name
  - *"Reseller: {resellerName}"*
  - A renewal badge:

| Days to AD | Badge text | Badge style |
|---|---|---|
| 0 | *"Renews today"* | Negative/red |
| 1–30 | *"Renews in {n} day(s)"* | Negative/red |
| 31–60 | *"Renews in {n} days"* | Notice/orange |
| More than 60 | *"Renews in {n} days"* | Neutral |

- Each card links to that customer's **Customer Details** page. That page includes the Customer Propensity Tab (Surface 2).

---

## Surface 2 — Customer Propensity Tab (Customer Details Page)

### Entry point

The Customer Details page always shows a **Customer Propensity** tab after Products, Account Details, Purchase History, and Available Discounts.

### Loading

When the Customer Details page opens, request propensity data for that customer:

`POST /v3/recommendations`
```json
{ "customerId": "<customerId>", "recommendationContext": "GENERIC", "includePropensity": ["churn"] }
```

Use `propensity.churn[]` from the response: one prediction per category, with `probability`, `refreshDate`, and `reasons[]`.

**Alert indicator:** when **any** category has `probability: "HIGH"`, the tab label shows a warning icon before *"Customer Propensity"*. Partners can see the risk without opening the tab.

### Screen layout

- **Section heading**: *"Propensity signals"*
- **Signal selector**: one tile per supported signal. Currently, the only tile is **Overall churn propensity**. The tile shows the **highest** probability across all categories (`HIGH` > `MEDIUM` > `LOW`) as *"High"*, *"Medium"*, or *"Low"*. Use red, orange, and green respectively.
- **Recommended action** callout, shown only when the overall probability is **High**. It has a lightbulb icon, the heading *"Recommended action"*, and this text: *"Engage customer early to understand renewal needs, address potential concerns, and identify opportunities to improve retention."*
- **Category cards**: one card for each prediction, in the API's order. Each card shows:
  - Category icon and name: **Creative Cloud**, **Document Cloud**, or **All offerings**.
  - Probability badge: *"{High|Medium|Low} Churn Propensity"*, using the colors above. On hover, show this tooltip: *"Assessed from many contributing factors and customer activity — those shown are among the top ones, not the full set. Worth a conversation with the customer to determine the best course of action."*
  - *"Updated {MMM d, yyyy}"* from `refreshDate`, formatted in UTC
  - **Key factors**: one row per reason. The row shows the reason's `description` and its formatted `value`:
    - `units_yoy_growth`: the API value is a fractional growth rate. Multiply the numeric value by **100** before displaying it as a percentage with the word *growth* or *decline*: `0.025` → *"2.5% growth"*, `0.12` → *"12% growth"*, and `-0.05` → *"5% decline"*. Show `0` as *"0% change"*. Apply this conversion only to `units_yoy_growth`, not to other reason codes.
    - `contract_tenure`: show whole numbers without changes.
    - Any other reason: show `value` exactly as returned.

### States inside the panel

| State | Display |
|---|---|
| Loading | Spinner with *"Loading propensity signals..."* |
| Error | Inline alert, *"Unable to load propensity signals"*, with the error message |
| No predictions | *"No propensity data available for this customer."* |

---

## Surface 3 — Request Export (Download Reports)

### Entry points

The **Download Reports** button appears in the page toolbar next to search:

| Page | Request scope | "Download for" label |
|---|---|---|
| Resellers page | `{ "level": "partner" }` | *"Your complete customer base"* |
| Customers page for a reseller | `{ "level": "reseller", "ids": ["<resellerId>"] }` | Reseller company name. If it is not available, show *"Reseller {resellerId}"*. |

### Screen layout (popover)

- *"Download for **{label}**"*
- **Report type** radio group, with one option per supported report. Currently, the only option is **Churn Propensity** (`dataset: propensity`, `type: churn`). The structure supports adding Seat Expansion Propensity later.
- **Filters** for the selected report type, with default values. **Probability** currently supports only `HIGH`. Because there is only one option, the app uses `HIGH` automatically and does **not** show the filter.
- **Export** button. It is disabled while a request is in progress. While submitting, it says *"Requesting..."*.

### Submitting

Call `POST /v3/reports`:
```json
{
  "scope": { "level" : "partner" },
  "datasets": [{ "dataset": "propensity", "type": "churn", "filters": { "probability": ["HIGH"] } }],
  "format": "csv"
}
```

The popover cannot be closed while the request is in progress. Repeated presses send only one request.

| Outcome | Behaviour |
|---|---|
| `202 Accepted` | Close the popover. Show a success message: *"Export requested. Track its progress in Reports."* |
| `400` with code `4122` and `reportId: …` in `additionalDetails` (a matching export is already in progress) | Close the popover. Show a warning message: *"This export is already in progress. Track it in Reports."* |
| Any other error | Keep the popover open. Show an error message with the API `message` and all `additionalDetails`, separated by `; `. |

> **Note:** The app does not show a progress indicator for exports that the partner requests here. Partners check progress in the Reports Tray (Surface 4).

---

## Surface 4 — Reports Tray (Global Header)

### Entry point

A **Reports** action, with a document icon, appears in the global header on every page.

### Loading

When the tray opens, call `GET /v3/reports?limit=20&offset={offset}`.

**Loading state:** three skeleton rows.

### Screen layout (popover)

- **Heading**: *"Reports ({totalCount})"*
- **One row per report**, newest first:
  - **Title**: the report type label, such as *"Churn Propensity"*
  - **Status badge**:

| `status` | Label | Style |
|---|---|---|
| `INITIATED` | Initiated | Informative/blue |
| `IN_PROGRESS` | In progress | Informative/blue |
| `COMPLETED` | Completed | Positive/green |
| `FAILED` | Failed | Negative/red |
| `ARCHIVED` | Archived | Neutral |

  - **Scope**: *"Your complete customer base"* for partner scope, *"Reseller {id}"* for one reseller, or *"{n} resellers"* for multiple resellers
  - *"Requested by {source} · {MMM d, yyyy, h:mm a} UTC"* from `source` and `creationDate`
  - A **Download** button, shown only for `COMPLETED` reports
- **Pagination**: **Previous** and **Next**, with *"Page {x} of {y}"*. **Previous** is disabled on the first page. **Next** is disabled when `links.next` is missing.

### Downloading a report

When the partner presses **Download**:

1. Call `GET /v3/reports/{reportId}` for a **new** `downloadLink`. Do not store or reuse an earlier link. The link expires separately from the report retention period.
2. If `downloadLink.url` is present, start the browser download.
3. While downloading, the button says *"Downloading..."* and is disabled for that row. Other rows still work.
4. If there is no link because the report is now `FAILED` or `ARCHIVED`, or if the call fails, show an error message. Use `additionalDetails` when available, or *"No download link is available for this report. Please retry."* Then refresh the list so the row shows its current status.

### States

| State | Display |
|---|---|
| No reports | *"No reports found."* |
| List call failed | *"Unable to load reports. {message}"* |

---

## Error Handling

Report service errors are described in the [API spec](../APISpec/churn-propensity-apispec.md#http-status-codes).

| Code / condition | Surface | Behaviour |
|---|---|---|
| `4122`: matching report already in progress | Insights Panel, Request Export | Insights Panel: poll the existing `reportId` from `additionalDetails` without showing an error. Request Export: show a warning: *"This export is already in progress. Track it in Reports."* Do not show an error. |
| `1181`: invalid report ID (`404`) | Reports Tray download | Show an error message. Refresh the list. |
| Report `FAILED` (HTTP `200`) | Insights Panel, Reports Tray | Panel: show the generic unavailable message. Tray: show the Failed badge and no Download button. |
| Report `ARCHIVED` (after 21-day retention) | Insights Panel, Reports Tray | Panel: show the generic unavailable message. The next retry creates a new report. Tray: show the Archived badge and no Download button. |
| `401` / `403` | All | Show the error message. For Surface 2, show the error state in the tab. If the session cannot be identified, show *"Unable to identify your session. Please sign in again."* |
| `500` / `503` | All | Report services: show the error message. Recommendations: retry up to twice, then show the error state in the Customer Propensity tab. |

---

## Acceptance Criteria

1. On the Resellers page, the panel creates a partner HIGH churn CSV report. If Adobe returns `4122`, the panel polls the existing report. It polls until the report is `COMPLETED` and then shows the partner total and three renewal-window counts.
2. On a reseller's Customers page, the panel uses the same report but shows only that reseller's counts. If there is no data for that reseller, it shows the zero state.
3. Every count opens the Drilldown with the matching scope and renewal filter already applied. Changing the filter updates the list.
4. Drilldown cards show customer name, reseller name, and the correct renewal badge, and link to Customer Details.
5. The Customer Propensity Tab is always visible. When there are no churn predictions, it shows *"No propensity data available for this customer."* It shows the alert icon when any category is HIGH. It shows category cards with probability, refresh date, and formatted key factors. The recommended action appears only for overall HIGH.
6. Download Reports sends a correctly scoped churn export request. A `202` shows a success message. `4122` shows the in-progress warning. Other errors show the API message.
7. The Reports Tray lists exports with status, scope, source, and UTC creation time, using pagination of 20 per page. Download always requests a new link before downloading.
8. Panel timeout and failure, and Reports Tray error states show the messages defined above. They do not show stack traces or internal details.
