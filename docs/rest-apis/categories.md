# Categories

The Categories API enables product categorization management and provides automated semantic mapping to standardized global category taxonomies using AI embeddings and vector similarity search.

**Key Features:**

* **Category CRUD Operations**: Create, read, update, and delete product categories
* **Global Category Mapping**: Automatic mapping to standardized global categories using AI embeddings and vector search
* **External Store Integration**: Synchronization with external e-commerce stores (Shopify, VTEX, etc.)

**Category Data Model:**

Each Category object includes the following fields:

| Field            | Description                                                                   |
| ---------------- | ----------------------------------------------------------------------------- |
| `app`            | Unique application identifier                                                 |
| `externalId`     | Category identifier from the connected external store (e.g. VTEX category ID) |
| `name`           | Display name of the category                                                  |
| `url`            | URL pointing to the category page on the store                                |
| `globalCategory` | Standardized global category value assigned through AI semantic matching      |

<br />

## Endpoints

| Method   | Endpoint                    | Description                   |
| -------- | --------------------------- | ----------------------------- |
| `GET`    | `/v2/categories/:id`        | Get Products By ID            |
| `GET`    | `/v2/categories/persistent` | List category (Admin only)    |
| `PATCH`  | `/v2/categories/:id`        | Update category (Admin only)  |
| `POST`   | `/v2/categories`            | Create category  (Admin only) |
| `DELETE` | `/v2/categories/:id`        | Delete category  (Admin only) |

***

## Authentication Headers

| Parameter                 | Description                                                                    | Type                  |
| ------------------------- | ------------------------------------------------------------------------------ | --------------------- |
| `gamix-app-id`            | Unique identifier of the APP.                                                  | Authentication header |
| `x-coretava-access-token` | Coretava service account token. **Must be used together with `gamix-app-id`**. | Authentication header |

> **Note**: `gamix-app-id` is required for all requests.
