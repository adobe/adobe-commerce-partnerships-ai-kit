# Churn Propensity — UI LLD

## 1. Scope

Add insights, customer drilldown/propensity, scoped export, and a global Reports tray. The [backend LLD](../backend/churn-propensity-lld.md) owns CSV processing, UTC renewal math, filtering, and pagination; the UI creates/polls reports and renders JSON. Exact user-facing requirements remain in the [experience card](../../../experience-card/churn-propensity.md).

## 2. Data Flow

```text
Eligible page (Resellers or one reseller's Customers):
  panel mount → root provider creates one partner HIGH report per tab session
  202 or 400/4122 with valid existing ID → poll /api/reports/{reportId}
  COMPLETED → scoped /churn-summary request → render returned counts
  Page/scope navigation reuses report ID, but requests a new backend summary.

Count link / bookmark:
  /high-churn-customers?reportId=…&resellerId=…&renewalWindow=…&page=1
  → /api/reports/{reportId}/churn-customers with filters + pageSize=100
  → render server page/day values → /customerdetails?customerId=…&resellerId=…
  Filter/page changes update URL and fetch again; no report create/poll restart.

Customer Details mount (regardless of selected tab):
  /api/recommendation?customerId=…&recommendationContext=GENERIC&includePropensity=churn
  → warning tab icon for any HIGH → propensity panel in API order

Explicit export:
  scoped POST /api/reports → success/duplicate warning/error; no export polling

Reports tray:
  open/page → /api/reports?limit=20&offset=…
  Download → fresh /api/reports/{reportId} → browser anchor to returned HTTPS URL
```

## 3. Change Summary

The table lists all files to create or modify for a fresh churn propensity integration. Follow the ref app's service-card/source conventions.

| File | Action | Layer | Change |
|---|---|---|---|
| `types/churn.ts` | CREATE | Util | Shared DTO exports and UI lifecycle types |
| `utils/churnApi.ts` | CREATE | Data Fetch | Typed same-origin calls; tray download initiation |
| `utils/churnUtils.ts` | CREATE | Util | Format display values and navigation URLs |
| `contexts/ChurnInsightsContext.tsx` | CREATE | State | One report lifecycle across eligible pages |
| `hooks/useChurnSummary.ts` | CREATE | Data Fetch | Scoped backend counts |
| `hooks/useReports.ts` | CREATE | Data Fetch | Export/list/independent row downloads |
| `hooks/useChurnReportRows.ts` | CREATE | Data Fetch | Fetch a backend customer page |
| `hooks/useCustomerPropensity.ts` | CREATE | Data Fetch | Page-load predictions and highest risk |
| `components/churn/ChurnInsightsPanel.tsx` | CREATE | Component | Summary states and linked counts |
| `components/churn/ChurnCustomerCard.tsx` | CREATE | Component | Customer link and server-day badge |
| `components/churn/DownloadReports.tsx` | CREATE | Component | Scoped export popover |
| `components/churn/ReportsTray.tsx` | CREATE | Component | Report rows, paging, downloads |
| `components/customerdetails/CustomerPropensityPanel.tsx` | CREATE | Component | Signals, categories, factors |
| `pages/high-churn-customers.tsx` | CREATE | Route | Bookmarkable drilldown |
| `styles/Churn.module.css` | CREATE | Style | Feature-only responsive styling |
| `pages/_app.tsx` | MODIFY | State | Mount shared provider |
| `pages/resellers.tsx` | MODIFY | Route | Partner panel/export |
| `pages/customers.tsx` | MODIFY | Route | Reseller-scoped panel/export |
| `pages/customerdetails.tsx` | MODIFY | Route | Start predictions; append tab |
| `components/Layout/Header.tsx` | MODIFY | Component | Global Reports trigger |
| `pages/orderConfirmation.tsx` | MODIFY | Route | Reuse shared Header |
| `pages/index.tsx` | MODIFY | Route | Header on transient redirect page |

### Shared implementation rules

- Reuse installed S2 controls/icons, Layout, NavigationPanel where accessible, LoadingSkeleton, existing toast utilities, and CSS Modules. No Figma URL: dimensions/artwork are approximate, not pixel-exact.
- Same-origin requests use credentials same-origin, no-store, AbortSignal, shared runtime schemas, and safe public errors. No browser tokens/API keys/org IDs/source or CSV/storage fetches; tray anchor download is the exception.
- Summary/customer/report-list queries: staleTime=0, gcTime=0, retry=false, refetchOnWindowFocus=false. Summary/customer queries also refetchOnMount='always'; no prefetch, merged pages, previous-scope placeholders, or cached signed URLs.
- Each mount/scope/filter/page/day-change data request causes a fresh backend CSV download/parse. Keep only the rendered JSON in memory; no persistence of customer data/counts/URLs.
- Resolve configured partner context before requests. While resolving show loading; identification failure shows `Unable to identify your session. Please sign in again.` No invented login redirect or multi-partner authentication.
- Accessible labels, keyboard links/actions, focus return on overlay close, live status/errors, and text alongside semantic colors. Never render raw HTML/errors or log customer data, factors, CSV, or signed URLs.

### 3.1 `types/churn.ts` — CREATE

- Type-only re-export report/recommendation DTOs and backend `RenewalWindow`, `ChurnProbability`, `RenewalSummary`, `ChurnSummary`, `ChurnCustomerItem`, `ChurnCustomersPage`.
- `ReportScope = {level:'partner'} | {level:'reseller';ids:[string]}`.
- `InsightsState`: idle; creating; polling with reportId/startedAt; ready with reportId only; timeout/error with optional reportId.
- `InsightsSessionMetadata`: version=1, optional reportId/startedAt, phase=creating/polling/ready/timeout/error. Keep customer rows and summaries out of provider state and persisted metadata.

### 3.2 `utils/churnApi.ts` — CREATE

Export the following calls; encode IDs/queries with encodeURIComponent/URLSearchParams. Require 200 except create (202); validate shared response schemas.

| Function | Request | Result |
|---|---|---|
| `createChurnReport(scope,signal?)` | POST `/api/reports`; `{scope,datasets:[{dataset:"propensity",type:"churn",filters:{probability:["HIGH"]}}],format:"csv"}` | ReportCreated |
| `getReportStatus(reportId,signal?)` | GET `/api/reports/{reportId}` | ReportStatus |
| `listReports(offset,signal?)` | GET `/api/reports?limit=20&offset={offset}` | ReportList |
| `fetchCustomerPropensity(customerId,signal?)` | GET `/api/recommendation` with customerId, recommendationContext=GENERIC, includePropensity=churn | Validated response propensity.churn, or [] only when absent |
| `fetchChurnSummary(reportId,resellerId?,signal?)` | GET `/api/reports/{reportId}/churn-summary`, optional resellerId | ChurnSummary |
| `fetchChurnCustomers(reportId,query,signal?)` | GET `/api/reports/{reportId}/churn-customers`; query={resellerId?,renewalWindow,page,pageSize:100} | ChurnCustomersPage |

- `ChurnRequestError` extends Error with status, optional code/requestId, string additionalDetails[]. Preserve validated message (or legacy error) and all safe details; generic fallback for network/non-JSON/invalid response, never raw bodies.
- Do not add a UI timeout shorter than backend processing (60s) or recommendation retries (~93s). Cleanup aborts are cancellation, not toasts.
- Processing 409/404/auth/502/503 are explicit failures, not empty data or automatic report recreation. UI retry=false; explicit user actions are handled below.
- CSV download/parsing and signed-link expiry retries run only in the backend; do not implement browser CSV-fetch helpers.
- `initiateReportDownload(url)` validates HTTPS, creates/clicks/removes a temporary anchor with rel=noopener noreferrer and referrerPolicy=no-referrer. Preserve signed URL; storage controls filename/disposition. Busy state covers initiation, not measurable file-transfer completion.

### 3.3 `utils/churnUtils.ts` — CREATE

- Re-export backend `CHURN_CUSTOMERS_PAGE_SIZE=100` / `RENEWAL_WINDOWS`; define UI polling interval=5_000ms, timeout=300_000ms, report page size=20.
- `extractExistingReportId(details)` accepts anchored `reportId: <nonblank ID>` with optional whitespace, not arbitrary prose or UUID-only IDs.
- `utcToday(now)` supplies a client-day refetch trigger only; never send it as backend calculation input.
- `formatRenewalBadge(days)` uses server days: 0 `Renews today`; otherwise `Renews in {n} day(s)`. 0–30 negative, 31–60 notice, >60 neutral. No client AD/renewal calculation.
- `formatReasonValue(code,value)`: **units_yoy_growth ×100**; 0.025 → `2.5% growth`, -0.05 → `5% decline`, 0 → `0% change`. Keep meaningful precision without floating artifacts/trailing zeros; nonnumeric/nonfinite scaling returns original string. Whole contract_tenure removes decimal suffix; all other values unchanged.
- `formatUtcRefreshDate` → `MMM d, yyyy`; `formatUtcReportDate` → `MMM d, yyyy, h:mm a UTC`, using en-US/UTC.
- `buildChurnDrilldownUrl(reportId,resellerId,renewalWindow,page=1)` → `/high-churn-customers` with encoded context. `formatPublicError` joins public message/details with `; `, never dumps objects/stacks.
- Parsing, deduplication, counts, filters, and renewal arithmetic belong exclusively to backend churnReportUtils.

### 3.4 `contexts/ChurnInsightsContext.tsx` — CREATE

Expose `{sessionKey,state,todayUtc,ensureInsights():Promise<void>,retryInsights():Promise<void>}`.

- Mount beneath PartnerProvider and QueryClientProvider, above route components. Wait for successful nonempty partner context.
- Key: `bridge.churnInsights.v1:{appEnvironment}:{partnerLabel}`. Suitable only for current single-configured-partner deployment; partner label is not stable auth identity. Clear old metadata/state and abort work on observable identity change.
- A synchronous flight ref plus cancelled-microtask panel effect prevents duplicate creates under concurrent mounts/Strict Mode. ensureInsights returns active work or no-ops for ready/error/timeout; always partner scope.
- Recover 400/4122 only with a valid ID in details. Start the absolute 5-minute deadline when ID is obtained; sequential status requests ~5s apart, never overlapping; bound pending requests by remaining time.
- Pending at deadline → timeout; create/status/network failure or FAILED/ARCHIVED → error. COMPLETED → ready(reportId), discard status/link. No CSV/summary processing or query-cached status.
- Persist validated metadata only after client mount. Reload: pending resumes original ID/deadline; ready rechecks status without creating; error/timeout stays terminal until Retry. Interrupted creating-without-ID retries create once; 4122 recovers pending work, but an already-completed unknown-ID create cannot be guaranteed deduplicated.
- Storage denial/corruption: sanitized diagnostic, discard invalid metadata, in-memory fallback. No SSR storage access. Generation checks prevent stale updates; dispose timers/listeners/controllers on unmount/reset. Route navigation preserves root work.
- Explicit panel Retry clears ready/terminal metadata and requests a new partner report; 4122 may recover the same ID. UTC-midnight timer/visibility refresh updates todayUtc only when day changes, refetching mounted data without recreating/re-polling reports.

### 3.4a `hooks/useChurnSummary.ts` — CREATE

- Signature: `(reportId,resellerId,sessionKey,todayUtc,enabled)`. Key `['churnSummary',sessionKey,reportId,resellerId ?? null,todayUtc]`.
- Enable for valid IDs/resolved session/day and provider ready; call fetchChurnSummary with signal, no client date or dispatch field.
- Expose validated data/loading/error/refetch. Do not turn failures into zeros or change shared report state.
- Disable while report preparation is active; refetch on ready even if Retry recovers the same ID. Panel Retry uses provider retryInsights, not silent same-report retries.

### 3.5 `hooks/useReports.ts` — CREATE

- `useCreateChurnReport(sessionKey)`: mutation retry=false, exact scoped create body, no polling. Accepted or valid 400/4122 duplicate invalidates `['churnReports',sessionKey]`.
- `useReportsList(sessionKey,offset,isOpen)`: key `['churnReports',sessionKey,20,offset]`; enable only open/session/valid nonnegative safe offset; always fetch on reopening. Preserve server order/counts; do not merge or resort.
- Parse next/prev links against fixed application-origin base; require `/v3/reports`, GET, limit=20, safe offset. Invalid links disable controls and surface safe pagination error. Send only params to fixed `/api/reports`; never execute link headers/arbitrary hosts.
- `useDownloadReport(sessionKey,onFailureRefresh)`: synchronous Set ref + immutable busy-ID state; same ID is single-flight, different IDs independent. Expose download/isDownloading/safe error.
- Each download obtains fresh status, requires COMPLETED + HTTPS link, then initiates anchor download. Missing link/terminal state uses additionalDetails or `No download link is available for this report. Please retry.`
- On failure refresh current list; retain original visible error if refresh also fails. Clear only that ID in finally; never store the link in query/mutation data or browser storage.

### 3.6 `hooks/useChurnReportRows.ts` — CREATE

- Signature: `(reportId,resellerId,renewalWindow,page,sessionKey,todayUtc,enabled)`. Fetch one server-paginated customer result.
- Key `['churnCustomers',sessionKey,reportId,resellerId ?? null,renewalWindow,100,page,todayUtc]`; call fetchChurnCustomers with all filters/pageSize=100 and signal.
- Guard router-ready scalar IDs, valid window/safe page, session/day. Return one validated server page/items/counts/effective page/date plus loading/error/refetch; no local filter/slice/day math.
- Any lookup/processing failure shows unavailable/Retry for the **same report**; never create a replacement. Backend-clamped URL normalization may cause another request/download under no-cache semantics.

### 3.7 `hooks/useCustomerPropensity.ts` — CREATE

- Signature `(customerId,sessionKey,enabled)`; key `['customerChurnPropensity',sessionKey,customerId,'GENERIC','churn']`. Guard router readiness/nonblank scalar ID/session; mount at page level, not tab activation.
- Fetch all three request params from §3.2. staleTime=60_000, gcTime=120_000, retry=false, refetchOnMount='always', refetchOnWindowFocus=false.
- Expose predictions/loading/error/refetch, anyHigh, and highest risk HIGH>MEDIUM>LOW; empty has undefined risk, not LOW. Preserve API order; errors do not affect other tabs. Keep existing product recommendation query separate.

### 3.8 `components/churn/ChurnInsightsPanel.tsx` — CREATE

Props `{resellerId?:string}`. Consume provider and useChurnSummary; schedule ensureInsights in a cancelled-microtask mount effect. Desktop aside: caption, large linked total/title, three bucket rows.

| State | Display |
|---|---|
| idle/creating/polling | `Gathering churn insights`; spinner; `Waiting for the report to finish generating...` |
| ready, summary loading | Same heading/spinner; `Report available. Assembling churn insights...` |
| summary total>0 | Linked total + `High churn propensity`; linked bucket counts |
| summary total=0 | `No High Churn propensity`; no total/buckets |
| timeout | `Your report is taking longer than expected. Please try again shortly.` + Retry |
| provider/summary failure | `Churn insights are temporarily unavailable. Please try again shortly.` + Retry |

- Partner caption `Customers across all resellers`; reseller caption `Customers for this reseller`. Identification failure uses the shared session message.
- Bucket labels/windows: Renewing within 30 days/within-30, Renewing in 31-60 days/31-60, Renewing after 60 days/after-60. Total uses all; links preserve report/scope and page=1. Zero buckets remain links when total>0.
- Labelled aside/live state and descriptive link names. All failure Retry calls provider retryInsights; disable repeated active Retry and hide stale counts while preparing.

### 3.9 `components/churn/ChurnCustomerCard.tsx` — CREATE

- Props `{customer:ChurnCustomerItem}`. One keyboard-focusable Next link to `/customerdetails` with item customerId **and item resellerId**, even in partner scope.
- Order: customer name, `Reseller: {resellerName}`, S2 badge from server days. Wrap long names; no nested controls/custom click interception or overdue calculation.

### 3.10 `components/churn/DownloadReports.tsx` — CREATE

- Props `{scope:ReportScope,resellerName?:string}`. S2 DialogTrigger/Button/Popover (no nested modal Dialog); toasts outside overlay.
- Order: `Download for {label}`, Report type RadioGroup with only Churn Propensity, Export. Partner label `Your complete customer base`; reseller name or `Reseller {id}`. HIGH is automatic/hidden; no unsupported selection.
- Synchronous submit lock before mutation; disable Export as `Requesting...`. Controlled onOpenChange blocks **every** close path while locked/pending, including Escape/outside/trigger.
- 202 closes + success `Export requested. Track its progress in Reports.`
- 400/4122 **with valid detail ID** closes + warning `This export is already in progress. Track it in Reports.` Both outcomes invalidate report lists.
- Other/malformed duplicate errors keep open and show message + all details joined by `; `. Release lock in finally; no export polling/progress or navigation.

### 3.11 `components/churn/ReportsTray.tsx` — CREATE

- No props; owns document-icon `Reports` trigger and S2 popover. Open resets offset=0; heading `Reports ({totalCount})`, report rows, Previous/Page/Next.
- Each row: type label (churn → Churn Propensity; unknown type preserved), status badge, scope, `Requested by {source} · {UTC date}`, Download only for COMPLETED.
- Status label/variant: INITIATED=Initiated/informative; IN_PROGRESS=In progress/informative; COMPLETED=Completed/positive; FAILED=Failed/negative; ARCHIVED=Archived/neutral.
- Scope: partner=`Your complete customer base`; one reseller=`Reseller {id}`; multiple=`{n} resellers`. Do not substitute partner for malformed scope.
- Exactly three loading skeletons; empty `No reports found.`; error `Unable to load reports. {message}` + Retry. Page=floor(offset/20)+1; pages=max(1,ceil(totalCount/20)); controls disabled during fetch/invalid links, Previous on first, Next without next link.
- Row-specific `Downloading...` while acquiring/initiating link; others stay usable. Show download errors and refresh current page; if offset exceeds refreshed total, fetch last valid page. No tray polling or transfer-progress claim.

### 3.12 `components/customerdetails/CustomerPropensityPanel.tsx` — CREATE

Props `{predictions:readonly ChurnPrediction[],isLoading:boolean,error:string|null,overallProbability?:ChurnProbability,onRetry:()=>void}`.

- Order: `Propensity signals`, selected `Overall churn propensity` tile with highest risk, optional Recommended action, category cards in API order. High/Medium/Low use negative/notice/positive colors; undefined is not Low.
- Overall HIGH only: lightbulb + `Recommended action` + `Engage customer early to understand renewal needs, address potential concerns, and identify opportunities to improve retention.`
- Card: installed semantic icon + category name, `{High|Medium|Low} Churn Propensity` badge, `Updated {UTC date}`, Key factors rows (description/formatted value).
- Map creativeCloud→Creative Cloud, documentCloud→Document Cloud. **Open mapping:** All offerings identifier/artwork is unspecified; unknown category shows raw label/generic icon, not guessed All offerings.
- Badge information tooltip (hover **and keyboard**): `Assessed from many contributing factors and customer activity — those shown are among the top ones, not the full set. Worth a conversation with the customer to determine the best course of action.`
- Loading spinner: `Loading propensity signals...`; error InlineAlert `Unable to load propensity signals` + safe message/Retry; empty `No propensity data available for this customer.` Error precedes empty.

### 3.13 `pages/high-churn-customers.tsx` — CREATE

- URL: required scalar nonblank reportId; optional scalar nonblank resellerId; renewalWindow default all; safe digit-string page>=1 default 1. Reject invalid/repeated params after router.isReady.
- Use Layout and useChurnReportRows; **do not** call ensureInsights on bookmark load. Render returned items/counts/day values. Picker changes URL via router.replace and resets page=1; page buttons preserve context. Normalize backend-clamped page in URL.
- Heading `High churn propensity customers`; Filter by: All / Renewing within 30 days / Renewing in 31-60 days / Renewing after 60 days.
- Accessible breadcrumb: Resellers > [Customers >] High churn propensity customers; Customers links to encoded reseller context. Sidebar resellers for partner scope, customers for reseller scope.
- Skeleton cards while loading; safe unavailable/Retry on error; `No high churn propensity customers found.` when empty. Keep filter usable; 100/page, responsive grid and Previous/Page/Next. No nested main landmark.

### 3.14 `styles/Churn.module.css` — CREATE

- Feature classes: toolbarActions, contentWithInsights, listColumn, insightsCard, caption, total, bucketRow, state, customerGrid/customerCard, popoverContent, reportList/reportRow, pagination, propensityPanel, signalTile, recommendedAction, categoryCards/categoryCard, factorRow, tabLabel.
- Approximate layout: desktop list + 300px side card, 34px gap; card padding 20px; large total 40px; card radius 12px. Customer cards 16px padding/gaps, 240px minimum grid column; category cards 260px minimum.
- Export/tray popovers ~336px/~416px, 16px padding, responsive max width; report list max-height 60vh/scroll. At <=900px stack list/insights and wrap toolbar/pagination.
- Preserve semantic S2 badge colors, visible keyboard focus/forced-colors support, readable wrapping, min-width:0, optional visually-hidden text. Use supported S2 class props/native wrappers, no casts or global/Spectrum overrides.

### 3.15 `pages/_app.tsx` — MODIFY

- Nest PartnerProvider → ChurnInsightsProvider → existing CartProvider/page beneath existing QueryClient/S2 providers. Keep fonts/Head/devtools; no second query client, automatic report create, or global Header duplication.

### 3.16 `pages/resellers.tsx` — MODIFY

- Partner DownloadReports immediately beside search. List/pagination in listColumn with ChurnInsightsPanel as sibling side card; preserve existing 50-row list/search/navigation/loading/error behavior.
- Panel uses root report without resellerId; search/page changes affect reseller list only. List failure must not hide insights and vice versa.

### 3.17 `pages/customers.tsx` — MODIFY

- Only after router ready + one nonblank scalar resellerId: DownloadReports scope `{level:'reseller',ids:[id]}`, existing company name/fallback; panel receives same id but uses shared **partner report**.
- Keep missing-ID redirect, current queries/breadcrumb/search/50-row pagination/customer navigation. No feature calls from repeated IDs or unscoped views; reseller-name loading must not block valid-ID export.

### 3.18 `pages/customerdetails.tsx` — MODIFY

- Call useCustomerPropensity at page level before conditional returns, guarded by scalar customerId/router/session. Always append Tab/TabPanel id `customer-propensity`, regardless of predictions/customer-query/subscription success.
- Order: Products → Account Details → Purchase History → Customer Propensity. Available Discounts is absent and explicitly excluded, not added by this feature.
- HIGH warning icon precedes tab text; decorative icon plus accessible `High churn propensity` description. Wire panel props/refetch; switching tabs does not refetch/reset predictions.
- Preserve subscription effects, cart guards/modal, 3YC, pricing, and existing product query; failures stay inside propensity panel.

### 3.19 `components/Layout/Header.tsx` — MODIFY

- Render ReportsTray before existing avatar; retain logo/profile handlers/optional props and existing banner layout. Reports is available on every Layout-backed page, independently of insights.

### 3.20 `pages/orderConfirmation.tsx` — MODIFY

- Replace copied logo-only header with shared Header, not full Layout/sidebar. Keep confirmation content/parsing/products/Continue navigation unchanged; reuse app providers.

### 3.21 `pages/index.tsx` — MODIFY

- Add shared Header above redirect message; flex remaining viewport instead of adding another 100vh. Retain immediate router.replace('/resellers'); do not create reports or delay redirect.
