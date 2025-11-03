# Authentication

Coretava APIs require authentication using service account credentials. This section explains how to obtain and use your authentication credentials.

## Required Credentials

To access Coretava APIs, you need two pieces of information:

1. [**Service Account Key**](/reference/service-account-key#/) (`x-coretava-access-token`) - A secure token that provides privileged access to your Coretava account APIs
2. [**App Account ID**](/reference/app-account-id#/) (`gamix-app-id`) - A unique identifier for your Coretava application

Both credentials must be included in the headers of every API request.

| Header Name               | Description                                                | Required | Type   |
| ------------------------- | ---------------------------------------------------------- | -------- | ------ |
| `x-coretava-access-token` | Service account key providing authenticated access to APIs | Yes      | String |
| `gamix-app-id`            | Unique identifier for your Coretava application            | Yes      | String |

> **Important**: Both headers are required for all authenticated API requests. Requests missing either header will be rejected with a `401 Unauthorized` response.

## Example Request

```http
GET /v2/products HTTP/1.1
Host: api.coretava.com
x-coretava-access-token: sk_live_abc123xyz789...
gamix-app-id: 507f1f77bcf86cd799439011
Content-Type: application/json
```
