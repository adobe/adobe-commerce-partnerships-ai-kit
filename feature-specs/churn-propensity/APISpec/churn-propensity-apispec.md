# Manage data exports using APIs

Data exports use the following three report service operations:

| Operation | Endpoint | Method |
|---|---|---|
| [Create report](#create-report) | `/v3/reports` | POST |
| [Get report status](#get-report-status) | `/v3/reports/{report-id}` | GET |
| [List reports](#list-reports) | `/v3/reports` | GET |

## Integration guide

1. Use [Create report](#create-report) to specify the scope, dataset, and optional filters. Save the `reportId` returned in the HTTP `202 Accepted` response. If the service returns `400` with code `4122`, use the existing report ID from `additionalDetails` instead.
2. Use [Get report status](#get-report-status) with the `reportId`. Continue polling while the report is `INITIATED` or `IN_PROGRESS`. Check the report state even when the status request returns HTTP `200`.
3. When the report is `COMPLETED`, [download the file](#download-the-file) using `downloadLink.url`. For `FAILED` or `ARCHIVED` reports, create a new report if another export is required.
4. Use [List reports](#list-reports) to retrieve previously created reports. Follow `links.next` when more results are available.

For request failures, see [HTTP status codes](#http-status-codes) and [Error codes for data exports](./error-codes.md).

## Create report

**Sample request URL:** `POST <env root url>/v3/reports`

Submit the scope, a single dataset selection, and optional filters. Report processing is asynchronous. A successful request returns an HTTP `202 Accepted` response with a `reportId` and an `INITIATED` status. The response does not contain the report file.

### Request body

The following example requests a reseller-scoped churn report:

```json
{
  "scope": {
    "level": "reseller",
    "ids": ["R123"]
  },
  "datasets": [
    {
      "dataset": "propensity",
      "type": "churn",
      "filters": {
        "probability": ["HIGH"]
      }
    }
  ],
  "format": "csv"
}
```

#### Request parameters

| Field | Required | Type | Description |
|---|---|---|---|
| `scope` | Yes | Object | Defines whose data to export. |
| `scope.level` | Yes | String (enum) | `partner` or `reseller`. |
| `scope.ids` | For reseller scope | String array | One or more reseller IDs. Duplicate IDs are removed. Blank IDs are invalid. Unrecognized reseller IDs are denied access. The service returns a reseller-recognition error for these IDs. Ignored for partner scope, where identity comes from the token. |
| `datasets` | Yes | Object array | Exactly one item is allowed. |
| `datasets[].dataset` | Yes | String (enum) | `propensity`. |
| `datasets[].type` | Yes | String (enum) | `churn` or `seat_expansion`. **Note:** Currently, only `churn` is supported.|
| `datasets[].filters` | No | Object | Allowed keys depend on the dataset and type. |
| `datasets[].filters.probability` | No | String array (enum values) | For the propensity dataset: `HIGH`, `MEDIUM`, or `LOW`. If omitted, allowed values are included. Duplicates are removed. \<br/\> **Note:** Currently, only `HIGH` is supported.|
| `format` | No | String (enum) | The supported value is `csv`, which is also the default. |

For partner scope, use `"scope": {"level": "partner"}`. The `source` field is read-only and must not be sent in the request. There is no force-refresh request field. Unknown fields and filters unsupported for the selected dataset and type return code `1121`.

### Response body

HTTP `202 Accepted`:

```json
{
  "reportId": "550e8400-e29b-41d4-a716-446655440000",
  "scope": {
    "level": "reseller",
    "ids": ["R123"]
  },
  "datasets": [
    {
      "dataset": "propensity",
      "type": "churn",
      "filters": {
        "probability": ["HIGH"]
      }
    }
  ],
  "format": "csv",
  "status": "INITIATED",
  "source": "API",
  "creationDate": "2026-10-22T10:15:30Z",
  "links": {
    "self": {
      "uri": "/v3/reports/550e8400-e29b-41d4-a716-446655440000",
      "method": "GET",
      "headers": []
    }
  }
}
```

**Note:** A blank probability or reasons column does not indicate LOW propensity or missing data. It indicates that the product did not match the requested probability filter.

#### Response parameters

| Field | Type | Description |
|---|---|---|
| `reportId` | String | Identifier of the accepted report. Keep this value for polling. |
| `scope` | Object | Request scope after defaults are applied and duplicates are removed. |
| `datasets` | Object array | Requested dataset selection after defaults are applied and duplicates are removed. |
| `format` | String (enum) | Output format after defaults are applied: `csv`. |
| `status` | String (enum) | `INITIATED` when a new report is accepted. |
| `source` | String (enum) | Read-only origin set from the caller: `API` for a partner integration or `Bridge` for the Bridge UI. |
| `creationDate` | String (UTC timestamp) | Time the report was created. |
| `links.self` | Object | Link to the report's status operation, with `uri`, `method`, and `headers`. |

### Duplicate request handling

If a matching report for the authenticated partner is already `INITIATED` or `IN_PROGRESS`, the service does not create another report. HTTP `400` returns code `4122` and the existing report identifier:

```json
{
  "code": "4122",
  "message": "This request is already being processed. Please wait a moment and try again.",
  "additionalDetails": ["reportId: 550e8400-e29b-41d4-a716-446655440000"]
}
```

Use [Get report status](#get-report-status) to poll the existing report using the identifier in `additionalDetails`.

The service determines whether requests match by comparing the authenticated partner and the normalized request body:

- JSON field order is ignored.
- Array values are deduplicated and sorted, so their order is ignored.
- Defaults are applied before comparison. Omitting `format` matches `"format": "csv"`.
- `scope.ids` is ignored for partner scope.

If the matching report is `COMPLETED`, `FAILED`, or `ARCHIVED`, or there is no match, the service creates a new report and returns HTTP `202`. Completed reports are not automatically reused.

## Get report status

**Sample request URL:** `GET <env root url>/v3/reports/{report-id}`

Check the report status using the `reportId` returned by [Create report](#create-report). The operation returns only reports owned by the authenticated partner.

### Path parameters

| Field | Required | Type | Description |
|---|---|---|---|
| `report-id` | Yes | String | The `reportId` returned when the report was accepted, or the existing report ID returned with code `4122`. |

### Response body

#### Completed response

HTTP `200`, with response header `Cache-Control: no-store`:

```json
{
  "reportId": "550e8400-e29b-41d4-a716-446655440000",
  "status": "COMPLETED",
  "source": "API",
  "updatedDate": "2026-10-22T10:20:10Z",
  "downloadLink": {
    "url": "https://s3.amazonaws.com/bucket/path/to/report?X-Amz-Signature=...",
    "expiresAt": "2026-10-22T11:20:10Z"
  },
  "links": {
    "self": {
      "uri": "/v3/reports/550e8400-e29b-41d4-a716-446655440000",
      "method": "GET",
      "headers": []
    }
  }
}
```

`updatedDate` indicates the UTC time of the most recent status change. `downloadLink` is included only for `COMPLETED` reports. Its `url` is a short-lived pre-signed link, and `expiresAt` specifies when the link expires in UTC. The `expiresAt` value does not indicate when the report retention period ends. Call [Get report status](#get-report-status) again to obtain a fresh link. Do not cache the completed status response.

#### Failed response

An HTTP `200` response indicates that the status request succeeded. It does not indicate that report generation succeeded:

```json
{
  "reportId": "550e8400-e29b-41d4-a716-446655440000",
  "status": "FAILED",
  "source": "Bridge",
  "updatedDate": "2026-10-22T10:20:10Z",
  "additionalDetails": ["Report generation failed. Create a new report to retry."],
  "links": {
    "self": {
      "uri": "/v3/reports/550e8400-e29b-41d4-a716-446655440000",
      "method": "GET",
      "headers": []
    }
  }
}
```

`additionalDetails` is included only for `FAILED` reports and contains partner-facing failure reasons. It does not include internal service names, stack traces, or storage errors. Use [Create report](#create-report) to submit a new report.

#### Response parameters

| Field | Type | Description |
|---|---|---|
| `reportId` | String | Identifier of the report. |
| `status` | String (enum) | `INITIATED`, `IN_PROGRESS`, `COMPLETED`, `FAILED`, or `ARCHIVED`. |
| `source` | String (enum) | Read-only origin: `API` or `Bridge`. |
| `updatedDate` | String (UTC timestamp) | Time of the last status change. |
| `downloadLink` | Object | Download information. Included only for `COMPLETED` reports. |
| `downloadLink.url` | String | Short-lived pre-signed file URL. Request status again to obtain a fresh link. |
| `downloadLink.expiresAt` | String (UTC timestamp) | Time the URL stops working. Separate from report retention. |
| `additionalDetails` | String array | Partner-facing failure reasons. Included only for `FAILED` reports. |
| `links.self` | Object | Link to this status operation, with `uri`, `method`, and `headers`. |

#### Status handling

| Report state or lookup result | Response |
|---|---|
| `COMPLETED` | HTTP `200` with `downloadLink`. |
| `INITIATED`, `IN_PROGRESS`, or `ARCHIVED` | HTTP `200` without `downloadLink`. |
| `FAILED` | HTTP `200` without `downloadLink`, with failure reasons in `additionalDetails`. |
| Unknown report ID | HTTP `404`, code `1181`, message `Invalid Report ID`. |

See the [report lifecycle](./index.md#report-lifecycle) and [Error codes for data exports](./error-codes.md) to distinguish report state from request errors.

## List reports

**Sample first-page request URL:** `GET <env root url>/v3/reports?limit=10&offset=0`

Use this operation to retrieve reports for the authenticated partner. Results are ordered by `creationDate`, with the newest reports first. Sorting is not configurable.

### Query parameters

| Field | Required | Type | Description |
|---|---|---|---|
| `limit` | No | Integer | Number of reports to return per page. The default is `10`, and the maximum is `50`. |
| `offset` | No | Integer | Number of reports to skip before the first result. The default is `0`. |

### Response body

HTTP `200`. The following example is for `GET <env root url>/v3/reports?limit=1&offset=0` and shows one result with another page available:

```json
{
  "totalCount": 2,
  "count": 1,
  "limit": 1,
  "offset": 0,
  "items": [
    {
      "reportId": "550e8400-e29b-41d4-a716-446655440000",
      "scope": { "level": "reseller", "ids": ["R123"] },
      "datasets": [
        {
          "dataset": "propensity",
          "type": "churn",
          "filters": { "probability": ["HIGH"] }
        }
      ],
      "format": "csv",
      "status": "COMPLETED",
      "source": "API",
      "creationDate": "2026-10-22T10:15:30Z",
      "links": {
        "self": {
          "uri": "/v3/reports/550e8400-e29b-41d4-a716-446655440000",
          "method": "GET",
          "headers": []
        }
      }
    }
  ],
  "links": {
    "self": { "uri": "/v3/reports?limit=1&offset=0", "method": "GET", "headers": [] },
    "next": {
      "uri": "/v3/reports?limit=1&offset=1",
      "method": "GET",
      "headers": []
    }
  }
}
```

#### Response parameters

| Field | Type | Description |
|---|---|---|
| `totalCount` | Integer | Total number of reports for the authenticated partner. |
| `count` | Integer | Number of reports returned on this page. |
| `limit` | Integer | Page size for the request. |
| `offset` | Integer | Offset applied to the response. |
| `items` | Object array | Reports on this page, ordered by `creationDate` descending. |
| `items[].reportId` | String | Identifier to use with the status operation. |
| `items[].scope` | Object | Scope of the report. |
| `items[].datasets` | Object array | Dataset selection and filters for the report. |
| `items[].format` | String (enum) | Report format: `csv`. |
| `items[].status` | String (enum) | `INITIATED`, `IN_PROGRESS`, `COMPLETED`, or `FAILED`. |
| `items[].source` | String (enum) | Read-only origin: `API` for a partner integration or `Bridge` for the Bridge UI. |
| `items[].creationDate` | String (UTC timestamp) | Time the report was created. |
| `items[].links.self` | Object | Link to the report's status operation. |
| `links.self` | Object | Link to the current list page. |
| `links.next` | Object | Link to the next page. Omitted on the last page. |
| `links.prev` | Object | Link to the previous page. Omitted on the first page. |

Link objects contain `uri`, `method`, and `headers`. Use [Get report status](#get-report-status) for a selected report to obtain its download link.

### Pagination

Pagination uses `limit` and `offset`. Follow `links.next` to retrieve the next page and `links.prev` to retrieve the previous page. These links are omitted when there is no corresponding page.

## Download the file

After [Get report status](#get-report-status) returns a `COMPLETED` status with `downloadLink`, download the CSV separately using `downloadLink.url`:

```http
GET <downloadLink.url>
```

Use the returned pre-signed URL as provided. Do not construct or modify the hostname, filename, signature, or expiration information. Treat the pre-signed URL as a credential and protect it accordingly. If the URL reaches `downloadLink.expiresAt` while the report remains `COMPLETED`, call [Get report status](#get-report-status) again with the same `reportId` to obtain a fresh link to the same retained file. Download link expiry does not affect report retention or cause the report to become `ARCHIVED`.

### Report retention

Retention begins when a report becomes `COMPLETED`:

| Report type | Retention |
|---|---|
| `churn` | 21 days |

When retention ends, the report becomes `ARCHIVED` and its file is no longer available. Use [Create report](#create-report) to request a new report. Download link expiry and report retention are independent. `downloadLink.expiresAt` indicates only when the download link expires.

## Report file format

Reports are UTF-8 CSV files with a header row and one row per customer. Columns depend on `datasets[].type`. Dates use `YYYY-MM-DD` in UTC. Each reasons field contains `reasonCode=value` pairs separated by semicolons and is enclosed in double quotation marks.

**Note:** If a report successfully runs but matches no customers, the generated CSV file contains only the column headers and no data rows.

A sample report file is available [here](../../assets/propensity_churn_1000526372_2026-11-18T04-02-16Z.csv).

### Churn report

For `type: "churn"`:

| Column | Type | Description |
|---|---|---|
| `Reseller Name` | String | Reseller name. |
| `Reseller ID` | String | Reseller ID. |
| `Customer Name` | String | Customer name. |
| `Customer ID` | String | Customer ID. |
| `Creative Cloud Churn Probability` | Enum | `HIGH`, `MEDIUM`, or `LOW`. |
| `Creative Cloud Reason Codes` | String | Creative Cloud churn reasons. |
| `Document Cloud Churn Probability` | Enum | `HIGH`, `MEDIUM`, or `LOW`. |
| `Document Cloud Reason Codes` | String | Document Cloud churn reasons. |
| `Anniversary Date` | Date | Customer anniversary date. |
| `Probability Refresh Date` | Date | Date the churn score was last refreshed. |

When a probability filter is supplied, a customer row is included if the Creative Cloud or Document Cloud probability matches the specified filter. Columns for a product that does not match the filter are left empty.

## HTTP status codes

The following HTTP status codes apply to the report service APIs, not to the separate file download:

| HTTP status | Meaning | Applicable operations |
|---|---|---|
| `202 Accepted` | A new report was accepted for asynchronous processing. | Create report |
| `200 OK` | The request succeeded. For the status operation, inspect `status` to determine the report outcome, including `FAILED` or `ARCHIVED`. | Get report status, List reports |
| `400 Bad Request` | Validation failure, missing correlation ID, or matching report in progress. Inspect the error code and `additionalDetails`. | Create report, List reports, depending on the error |
| `404 Not Found` | Report ID not found; code `1181`, `Invalid Report ID`. | Get report status |
| `401 Unauthorized` and `403 Forbidden` | Authentication or authorization failure. | All |
| `500 Internal Server Error` | An unexpected server error occurred. | All |
| `503 Service Unavailable` | The report service is unavailable or the request timed out. | All |

See [Error codes for data exports](./error-codes.md) for the application codes, operation-specific mappings, and error response examples.

## Fetch Churn Propensity through Recommendations API

Use the `Fetch Recommendations` API call with appropriate query parameters to retrieve the relevant recommendations:

|**Endpoint** | **Method**|
|--- | ---|
|/v3/recommendations | POST|

### Request Header

See [Headers section](../references/api-headers.md).

### Request Body

The following is a sample request body:

```json
{
  "recommendationContext": "RENEWAL_ORDER_PREVIEW | GENERIC | ORDERS_VIEW",
  "customerId": "1005513019",
  "offers": [
    {
      "offerId": "30005897CA01A12",
      "quantity": 10
    },
    {
      "offerId": "30006566CA14A12",
      "quantity": 5
    }
  ],
  "country": "JP",
  "language": "MULT",
  "includeDealRegistrations": false,
  "includePropensity": ["churn"]
}
```

#### Request parameters

The following table lists the request parameters and their corresponding descriptions:

| Parameter             | Type   | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | Is mandatory?                                      |
|-----------------------|--------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------|
| recommendationContext | String | The context in which recommendations are being requested. \<br /\> Values: \<br /\> - **GENERIC**: Fetches recommendations without any primary context, using all available information about a customer.\<br /\> - **ORDER_PREVIEW**: Fetches recommendations based on the products in the cart.\<br /\> - **RENEWAL_ORDER_PREVIEW**:  For AutoRenewal, it fetches recommendations based on Subscription Renewal preference. For ManualRenewal, it fetches the same recommendations as the **ORDER_PREVIEW** context. \<br /\> \<br /\> | No \<br /\> \<br /\> The default value is **GENERIC**. |
| customerId            | String | Unique identifier for the customer for whom recommendations are being requested. This is a mandatory parameter.                                                                                                                                                                                                                                                                                                                                                                                                              | Yes                                                |
| offers                | Object | List of offers for which recommendations are requested.                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | No                                                 |
| country               | String | The requested country for which recommendations should be fetched. If not provided, the customer's country will be used. See [available country codes](../references/supported-locales.md).                                                                                                                                                                                                                                                                                                                                      | No                                                 |
| language              | String |The requested language for which recommendations should be fetched. Possible values are: \<br /\> - `EN` \<br /\> - `MULT`  \<br /\>**Note:** Use `EN` for Western Europe customers or global customers deploying in Europe. `MULT` is available for all other regions.                                                                                                                                                                                                                                                                | No                                                 |
| includeDealRegistrations    | Boolean | Set to `true` to include Adobe Instant Deal Registration opportunities in the response. The default is `false`. For `GENERIC`, opportunities associated with offers currently held by the customer are returned. For `ORDER_PREVIEW` and `RENEWAL_ORDER_PREVIEW`, offers in the request are evaluated. Opportunities associated with products already owned by the customer are returned first. | No |
| includePropensity              | Array of Strings |Set propensity types to include propensity data in the response. Possible values are: `[]`,  `["churn"]`. Omitting the field or sending an empty array excludes the propensity data from the response. | No                                                 |

#### Offers object

| Parameter | Type    | Description                                    | Is mandatory? |
|-----------|---------|------------------------------------------------|---------------|
| offerId   | String  | Unique identifier for the offer (Part Number). | No            |
| quantity  | Integer | Number of units of products in the cart.       | No            |

## Response

### Response Header

The following response header, added to all responses, provides data to help understand how recommendations are working: `x-recommendation-tracker-id: <Some String identifier>`. For more information, see [Provide recommendation tracking data to Adobe to improve future recommendations](#provide-tracking-data-to-adobe-to-get-improved-recommendations).

### Response Body

```json
{
  "productRecommendations": {
    "upsells": [
      {
        "rank": 0,
        "product": { 
          "baseOfferId": "30006208CA01A12" 
          },
        "source": { 
          "sourceType": "OFFER", 
          "offerIds": ["30005702CA01A12"] 
          }
      },
      {
        "rank": 1,
        "product": { 
          "baseOfferId": "65304921CA01A12" 
          },
        "source": { 
          "sourceType": "OFFER", 
          "offerIds": ["30005702CA01A12"] 
          }
      }
    ],
    "crossSells": [
      {
        "rank": 0,
        "product": { 
          "baseOfferId": "30006208CA01A12" 
          },
        "source": { 
          "sourceType": "OFFER", 
          "offerIds": ["30005702CA01A12"] 
          }
      }
    ],
    "addOns": [
      {
        "rank": 0,
        "product": { 
          "baseOfferId": "65304921CA01A12" 
          },
        "source": { 
          "sourceType": "OFFER", 
          "offerIds": ["30005702CA01A12"] 
          }
      }
    ]
  },
  "propensity": {
    "churn": [
      {
        "category": "creativeCloud",
        "probability": "HIGH",
        "refreshDate": "2026-06-02T00:00:00Z",
        "reasons": [
          {
            "reasonCode": "units_yoy_growth",
            "description": "Year-over-year growth in CC seat units",
            "value": "3.0"
            },
        
          {
            "reasonCode": "engagement_rate",
            "description": "<Description>",
            "value": "High"
          },
        ],
        "additionalDetails": {}
      },
      {
        "category": "documentCloud",
        "probability": "LOW",
        "refreshDate": "2026-06-02T00:00:00Z",
        "reasons": [
          { 
            "reasonCode": "units_yoy_growth", 
            "description": "Year-over-year growth in DC seat units", 
            "value": "12.0" },
        ],
        "additionalDetails": {}
      }
    ],
  }
}
```

**Response parameters**

| **Parameter**          | **Type**                 | **Description**                                                                                                                                                                                          |
|------------------------|--------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| productRecommendations | Object                   | Contains different categories of recommended products.                                                                                                                                                   |
| upsells                | Array of Recommendations | List of recommended products that offer more value by providing a higher-tier, premium, or enhanced version of the selected product or offer. Example: Adobe Photoshop to Adobe Creative Cloud All Apps  |
| crossSells             | Array of Recommendations | List of recommended products that complement the selected product by offering additional functionality or benefits. Example: Adobe Stock to Adobe Photoshop                                              |
| addOns                 | Array of Recommendations | List of recommended products to extend or enhance the functionality of a base product. These products are not standalone and must be used with the base product. Example: AI Assistant for Adobe Acrobat |
| rank                   | Integer                  | The ranking position of the recommended product within its category. For more information, see [Recommendation ranking and ordering](./index.md#recommendation-ranking-and-ordering).                                                                                                                                     |
| product                | Object                   | Details about the recommended product.                                                                                                                                                                   |
| baseOfferId            | String                   | The base offer ID associated with the product.                                                                                                                                                           |
| source                 | Object                   | Indicates the source of the recommendation. For `PREVIEW` and `PREVIEW_RENEWAL` API calls, this object is returned only when the original request explicitly includes one or more line items with an `offerId`. When the request does not include any line items, product recommendations may still be returned with `fetch-recommendations=true`, but the `source` object will not be populated. |
| sourceType             | String                   | Specifies the type of the source entity. Currently only `OFFER` is supported.                                                                                                                              |
| offerIds               | String Array             | List of offer IDs that contributed to this recommendation.                                                                                                                                               |
| overlayRecommendations | Object                   | Contains overlay recommendation opportunities created by Adobe agents during overlay interactions. Present only when opportunities exist for the customer. For more information, see [Overlay recommendations](./index.md#overlay-recommendations).                                                               |
| new                    | Array of opportunities           | List of opportunities representing new purchase intent identified during overlay interactions.                                                                                                                    |
| renew                  | Array of opportunities           | List of opportunities representing renewal intent identified during overlay interactions.                                                                                                                         |
| createdAt              | String (ISO-8601)        | Timestamp when the opportunity was created.                                                                                                                                                                     |
| expiresAt              | String (ISO-8601)        | Timestamp when the opportunity expires if not acted upon.                                                                                                                                                        |
| status                 | String                   | Opportunity lifecycle state. Possible values: `OPEN` and `EXPIRED`.                                                                                                                                                                     |
| items                  | Array of Items           | List of products and quantities in the opportunity.                                                                                                                                                             |
| offerId                | String                   | Offer identifier (Part Number) for the opportunity item.                                                                                                                                                        |
| quantity               | Integer                  | Number of units of the product in the opportunity.                                                                                                                                                              |
| propensity | Object | Container for the AI model-driven behavioral propensity signals. Each signal type is exposed as an array of predictions.|