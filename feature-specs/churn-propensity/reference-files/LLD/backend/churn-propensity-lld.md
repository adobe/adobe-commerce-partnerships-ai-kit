# Churn Propensity — Backend LLD

## 1. Scope

The ref app backend proxies Adobe reports/recommendations and processes churn CSVs into summaries and customer pages. **No processing cache:** each data request fetches fresh status and downloads/parses the CSV again. No DB, local files, background jobs, or retained rows/URLs. UI polling and presentation are covered by the [UI LLD](../ui/churn-propensity-lld.md); user-facing requirements remain in the [experience card](../../../experience-card/churn-propensity.md).

## 2. Data Flow

```text
Report preparation:
  UI → POST /api/reports → Adobe POST /v3/reports
     ← 202 + reportId, or 400/4122 + existing ID in additionalDetails
  UI → GET /api/reports/{reportId} → Adobe GET /v3/reports/{reportId}
     ← status; UI polls until completed or terminal

Insights / drilldown:
  UI → GET /api/reports/{reportId}/churn-summary or /churn-customers
     → configured-partner auth → fresh Adobe status → trusted storage CSV GET
     → validate/deduplicate HIGH rows → UTC renewal math → scope/filter/page
     ← JSON counts or one customer page; discard request-local CSV/rows

Reports tray:
  UI → GET /api/reports?limit=20&offset=… → Adobe report list
  Download → fresh GET /api/reports/{reportId} → browser navigates to signed URL

Customer Details:
  UI → GET /api/recommendation?customerId=…&recommendationContext=GENERIC&includePropensity=churn
     → Adobe POST /v3/recommendations with string ID and includePropensity:["churn"]
     ← existing product data + optional propensity.churn[]
```

## 3. Change Summary

The table lists all files to create or modify for a fresh churn propensity integration. Follow the ref app's service-card/source conventions.

| File | Action | Layer | Change |
|---|---|---|---|
| `models/Report.ts` | CREATE | Model | Report request/status/list schemas |
| `controllers/reportController.ts` | CREATE | Controller | Three Adobe report operations |
| `pages/api/reports.ts` | CREATE | Route | Create/list reports |
| `pages/api/reports/[reportId].ts` | CREATE | Route | Fresh status/download-link lookup |
| `models/recommendation.ts` | MODIFY | Model | Preserve product data; add churn contracts |
| `controllers/recommendationController.ts` | MODIFY | Controller | String IDs, propensity forwarding, bounded retries |
| `pages/api/recommendation.ts` | MODIFY | Route | Accept churn selection and forward tracing/errors |
| `utils/apiError.ts` | MODIFY | Util | Preserve public upstream code/details |
| `models/ChurnReport.ts` | CREATE | Model | Summary/customer-page contracts |
| `utils/churnReportUtils.ts` | CREATE | Util | CSV parsing, deduplication, UTC math, pagination |
| `controllers/churnReportController.ts` | CREATE | Controller | Request-local CSV download/processing |
| `pages/api/reports/[reportId]/churn-summary.ts` | CREATE | Route | Scoped counts |
| `pages/api/reports/[reportId]/churn-customers.ts` | CREATE | Route | Filtered 100-customer pages |

### Shared implementation rules

- Use existing function-based controllers, native fetch, Zod 3/inferred types, `BackendResult`, `ApiError`, Pino, UUID tracing, and `HTTP_METHOD`; no new global HTTP abstraction.
- Routes use `handlePrerequisites(req)`. This is the existing **single-configured-partner** boundary, not per-user/multi-partner authentication. Check methods before token acquisition; unsupported methods return 405 with `Allow`.
- Report/processing routes and outbound fetches use `Cache-Control: no-store` / `cache: 'no-store'`, including errors. Forward `X-Request-Id`; preserve validated DTOs and Adobe ordering.
- Validate scalar nonblank opaque IDs without trimming or UUID restrictions. Numeric queries require scalar `/^\d+$/`, `Number.isSafeInteger`, and range checks; reject repeated/blank/signed/fractional/trailing-junk values.
- Serialize safe errors as `{error: message, message, code?, additionalDetails?}`. Preserve upstream status/public strings, including 400/4122 and 404/1181 (`Invalid Report ID`). Local validation → 400; malformed success → 502; unknown internal failure → generic 500.
- Token-acquisition failures retain status but use `Unable to authenticate with Adobe services`; never expose IMS text. Log operation/status/IDs only, not tokens, signed URLs, CSV, rows, factors, full results, or raw error bodies. Treat 4122 as informational.

### 3.1 `models/Report.ts` — CREATE

Export schemas and matching inferred types: `CreateReport`, `ReportCreated`, `ReportStatus`, `ReportList`, `ReportListQuery`. Requests are strict; response objects/nested objects preserve additive fields with `.passthrough()`.

| Schema | Contract |
|---|---|
| `ReportScopeSchema` | `level: partner \| reseller`, optional nonblank string `ids[]`; reseller requires at least one ID |
| `ReportDatasetSchema` | Exactly `dataset: propensity`, `type: churn`, optional strict `filters:{probability?: HIGH[]}` |
| `CreateReportSchema` | `scope`, exactly one dataset, optional `format: csv` defaulting to csv |
| `ReportListQuerySchema` | Integer `limit:1–50` default 10; `offset>=0` default 0 |
| `ReportStateSchema` | INITIATED, IN_PROGRESS, COMPLETED, FAILED, ARCHIVED |
| `ReportSourceSchema` | API or Bridge |
| `ReportItemSchema` | Nonempty `reportId`, scope, datasets, csv format, status, source, UTC `creationDate`, links |
| `ReportCreatedSchema` | ReportItem restricted to status INITIATED |
| `ReportStatusSchema` | `reportId,status,source,updatedDate,links`; optional `downloadLink:{url,expiresAt}` and string `additionalDetails[]` |
| `ReportListSchema` | Nonnegative integer totalCount/count/offset, integer limit 1–50, `items:ReportItem[]`, links |
| `ReportApiErrorSchema` | Required string message; optional string code and string additionalDetails[] |

- Links contain required `self`, optional `next/prev`; each has `uri:string, method:string, headers:unknown[]`. Timestamps use UTC datetime validation; download URL uses URL validation.
- Read datasets tolerate other type strings and HIGH/MEDIUM/LOW filters; writes remain churn/HIGH only. Preserve an explicitly empty probability array for Adobe validation.
- Remove partner `scope.ids` from the validated outbound body; preserve reseller IDs exactly. No client `source`, force-refresh, future signal, or unsupported probability writes.
- FAILED/ARCHIVED and absent links/details are valid status DTOs, not schema errors.

### 3.2 `controllers/reportController.ts` — CREATE

Exports return `Promise<BackendResult<T>>`:

| Function | Adobe call | Required success |
|---|---|---|
| `createReport(body:unknown, accessToken:string)` | POST `/v3/reports`; validated body | 202, ReportCreated |
| `getReportStatus(reportId:string, accessToken:string, signal?:AbortSignal)` | GET `/v3/reports/{encoded ID}` | 200, ReportStatus |
| `listReports(query:ReportListQuery, accessToken:string)` | GET `/v3/reports?limit=…&offset=…` | 200, ReportList |

- Require `PARTNER_API_BASE_URL`, `PARTNER_CLIENT_ID`, and token; missing configuration → generic 500 with server-only diagnostics.
- Send Bearer authorization, x-api-key, JSON Accept, POST Content-Type, and server-generated request/correlation UUIDs. No org header or client source.
- `REPORT_REQUEST_TIMEOUT_MS=30_000` covers fetch/body reading; compose the optional status cancellation signal and clear timers in finally. No automatic report retries or local deduplication.
- Parse JSON as unknown and validate success; malformed/unexpected success → 502 `Invalid response from report service`. Malformed error bodies retain HTTP status with a generic message.
- Preserve validated public error fields and upstream request ID. Network/timeout → 503 `Report service unavailable. Please retry.` Return `{data,requestId}`.

### 3.3 `pages/api/reports.ts` — CREATE

- POST delegates validated request body to `createReport`; return accepted DTO at 202.
- GET validates limit/offset using §3.1 defaults, then calls `listReports`; return unchanged list at 200.
- Apply shared route/error rules; `Allow: GET, POST`. Local failures use `Invalid report request` / `Invalid report query`.

### 3.4 `pages/api/reports/[reportId].ts` — CREATE

- GET-only; validate path ID, authenticate, call `getReportStatus`, return unchanged DTO at 200.
- Preserve FAILED/ARCHIVED as HTTP-200 states and missing downloadLink as optional. Do not redirect, persist links, or accept storage URLs.
- Coexists with `pages/api/reports.ts` and nested processing routes; no Next configuration change.

### 3.5 `models/recommendation.ts` — MODIFY

- Request: nonblank string `customerId`; optional string recommendationContext/country; language EN/MULT; `offers:[{offerId?:string,quantity?:integer}]`; includeDealRegistrations boolean; `includePropensity: churn[]`.
- Keep context as string for compatibility, not a new enum. Product recommendations remain required, with existing upsells/crossSells/addOns empty-array defaults.
- Add `ChurnReasonSchema:{reasonCode,description,value}` (strings); `ChurnPredictionSchema:{category:string,probability:HIGH|MEDIUM|LOW,refreshDate:UTC datetime,reasons:ChurnReason[],additionalDetails?:Record<string,unknown>}`.
- Add `PropensitySchema:{churn?:ChurnPrediction[]}` and optional response propensity. Passthrough top-level, propensity, prediction/reason, and existing product/item/group objects; export inferred types.
- Missing propensity/churn or empty churn is valid; malformed present predictions fail. Preserve category order and all reason strings unchanged. Percentage ×100 formatting belongs to the UI.

### 3.6 `controllers/recommendationController.ts` — MODIFY

- `getRecommendations(params:unknown,accessToken:string)` guards object input, validates the request, forwards all parsed fields to POST `/v3/recommendations`, and omits undefined fields. Preserve string IDs; legacy nonnegative safe-integer IDs normalize with `String`, never parseInt.
- Use the same configured Adobe credentials/headers as §3.2. Omitted/empty includePropensity does not request churn.
- Churn only: fresh 30-second fetch/body deadline per attempt; retry actual HTTP 500/503 twice with 1s/2s delays (three attempts, ~93s maximum). No retries for transport, validation, malformed success, or other statuses. Product-only calls remain single-attempt.
- Churn malformed JSON/schema success → 502 `Invalid response from recommendations service`; transport/timeout → 503 `Recommendations service unavailable. Please retry.`
- Preserve product-only legacy schema-failure raw fallback as unknown (`validated:false`); non-JSON remains an error. Valid data returns `validated:true`.
- Result union: `BackendResult<RecommendationResponse> & {validated:true;trackerId?:string}` or `BackendResult<unknown> & {validated:false;trackerId?:string}`. Keep final-attempt X-Request-Id and x-recommendation-tracker-id.
- Upstream public message priority: string message, legacy string error, generic fallback; preserve code/details/status. Never log full predictions.

### 3.7 `pages/api/recommendation.ts` — MODIFY

- Keep GET-only. Required scalar customerId; optional scalar recommendationContext/country/language/includePropensity. Only `includePropensity=churn` maps to `["churn"]`; reject arrays/invalid selection.
- Authenticate, delegate, return complete controller data at 200 without its internal validated discriminator. Forward request/tracker headers.
- Churn-selected calls/errors are no-store. Apply shared safe serialization/auth handling while retaining the existing error field.

### 3.8 `utils/apiError.ts` — MODIFY

- Extend constructor compatibly: `(message,status=500,requestId?,details?:{code?:string;additionalDetails?:string[]})`.
- Expose code/details, preserving every detail in order. Keep existing three-argument callers and `processSettledResults` unchanged; never attach raw upstream bodies.

### 3.9 `models/ChurnReport.ts` — CREATE

Browser-safe Zod schemas/inferred types; no server imports. Export shared `RenewalWindow = all | within-30 | 31-60 | after-60`, `ChurnProbability = HIGH | MEDIUM | LOW`, `RENEWAL_WINDOWS`, and `CHURN_CUSTOMERS_PAGE_SIZE=100`.

| Type/schema | Fields |
|---|---|
| Internal `ChurnCsvRow` | resellerName/resellerId/customerName/customerId; creativeCloudProbability/documentCloudProbability (probability or empty); creativeCloudReasons/documentCloudReasons; anniversaryDate/probabilityRefreshDate |
| `RenewalSummary` | total, within30, days31To60, after60 |
| `ChurnSummaryQuerySchema` / ChurnSummaryQuery | Optional nonblank resellerId |
| `ChurnCustomersQuerySchema` / ChurnCustomersQuery | Optional resellerId; renewalWindow default all; safe page>=1 default 1; literal pageSize=100 default 100 |
| `ChurnSummarySchema` / ChurnSummary | reportId, optional resellerId, server todayUtc, summary:RenewalSummary |
| `ChurnCustomerItem` | customerId, customerName, resellerId, resellerName, anniversaryDate, daysUntilRenewal |
| `ChurnCustomersPageSchema` / ChurnCustomersPage | reportId, optional resellerId, todayUtc, renewalWindow, effective page, pageSize:100, totalCount, totalPages, items:ChurnCustomerItem[] |

Queries are strict. IDs are nonblank; dates calendar-valid YYYY-MM-DD; counts/days nonnegative safe integers; page/totalPages positive safe integers. Enforce bucket sum, page/count consistency, and <=100 items. JSON contains no factors, raw CSV, full dataset, or signed link.

### 3.10 `utils/churnReportUtils.ts` — CREATE

Implement server-side CSV/renewal processing. Export `parseChurnCsv`, `utcToday`, `daysUntilRenewal`, `matchesRenewalWindow`, `summarizeChurnRows(rows,resellerId,todayUtc)`, and `paginateChurnCustomers(rows,query,todayUtc)`; use §3.9 types/constants.

**CSV validation**

- Require ten exact headers, in any order: Reseller Name, Reseller ID, Customer Name, Customer ID, Creative Cloud Churn Probability, Creative Cloud Reason Codes, Document Cloud Churn Probability, Document Cloud Reason Codes, Anniversary Date, Probability Refresh Date. Ignore additive columns; reject missing/duplicate required headers.
- Strict state machine: quoted commas/newlines, escaped double quotes, BOM, CRLF/LF, optional final newline. Reject malformed quoting/field counts; skip physically blank records only. Header-only → []; empty file → error.
- Validate all rows before filtering: nonblank IDs, exact probability enums or empty, calendar-valid AD/refresh dates. Preserve raw reasons internally.
- Deduplicate `(resellerId,customerId)`: exact duplicate collapses; conflicting duplicate fails. Keep customers with either category HIGH; count each once.

**Renewal and pagination**

- Capture one server UTC date per request. Validate dates by calendar round-trip; compare UTC midnights. Past AD rolls annually to the next occurrence; today=0; future AD stays unchanged. February 29 clamps to February's last day in non-leap years (**review assumption**).
- Counts: scoped HIGH total; buckets 0–30, 31–60, >60 sum to total. Missing reseller rows → zero summary; invalid dates/rows → error, never silently excluded.
- Customer page: apply reseller/window filters before counting; preserve CSV order; slice 100/page. `totalPages=max(1,ceil(totalCount/100))`; clamp excessive page to last (empty → page=1,totalPages=1). Return §3.9 item fields with integer days, not CSV rows.

### 3.11 `controllers/churnReportController.ts` — CREATE

Exports: `getChurnSummary(reportId,query:ChurnSummaryQuery,accessToken,signal?)` and `getChurnCustomers(reportId,query:ChurnCustomersQuery,accessToken,signal?)`, returning `BackendResult<ChurnSummary>` / `BackendResult<ChurnCustomersPage>`.

- Independently validate input; obtain fresh `getReportStatus` on every request. Require COMPLETED plus link; otherwise 409 with safe additionalDetails or `No download link is available for this report. Please retry.` Preserve Adobe ownership/auth/404 errors; no invented Adobe code.
- Fetch only the exact status-provided HTTPS URL. Require HTTPS, default port, no embedded credentials/IP literals/localhost. Use no-store, credentials omit, no Adobe auth/API-key/cookie headers, and `redirect:'manual'`; reject redirects/disallowed URLs as generic 502.
- No host allowlist or extra env configuration; the URL comes only from the Adobe status response, never browser input. **Rollout check:** verify storage connectivity and report entitlements/headers.
- Limits: `CHURN_PROCESSING_TIMEOUT_MS=60_000`, `CHURN_CSV_READ_TIMEOUT_MS=30_000`, `CHURN_CSV_MAX_BYTES=25*1024*1024`. Compose status/client cancellation; stream strict UTF-8 and enforce actual bytes, not just Content-Length. Clear timers/listeners/cancel readers in finally; no temp files. CPU parsing is size-bounded, not interruptible by AbortController.
- Null/unreadable/invalid UTF-8/oversize/malformed CSV → 502 `Unable to process churn report.` Other storage failures → safe 502; network/timeout → 503 `Churn report processing unavailable. Please retry.`
- Only explicit file 401/403 permits one fresh-status/file attempt within the same overall deadline; revalidate the new URL. No retry for network, parser, redirect, or resource-limit failures.
- Compute/validate the requested DTO with §3.10 and return `{data,requestId}`. No retained data, shared-flight rows, memoization, files, DB, or processing cache between requests.
- **Rollout check:** hosting must support 60-second processing and ~93-second recommendation calls; validate the 25-MiB limit with real reports. Pagination reduces response bytes, not repeated full-file processing cost.

### 3.12 `pages/api/reports/[reportId]/churn-summary.ts` — CREATE

- GET-only: path reportId plus optional resellerId; reject unknown/repeated/blank params. No client date, URL, source, or scope object.
- Apply shared auth/no-store/tracing/error rules; call `getChurnSummary`, return ChurnSummary at 200.
- Propagate cancellation on abandoned requests/responses, checking response completion so a normal close does not abort success. Processing state/link failure → 409, storage/parse → 502, transport/timeout → 503.

### 3.13 `pages/api/reports/[reportId]/churn-customers.ts` — CREATE

- GET-only: path reportId; optional resellerId, renewalWindow (all), page (1), pageSize (100). Validate with §3.9; reject unknown fields, dates, URLs, offset, sort, or alternate page size.
- Apply §3.12 route handling; call `getChurnCustomers`, return ChurnCustomersPage at 200, including valid empty/clamped pages.
- Every call processes the full CSV anew, including identical requests and filter/page changes; never create a report here.
