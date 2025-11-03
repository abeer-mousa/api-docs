# Carts

The Cart Module manages the complete shopping cart lifecycle, providing visibility into user shopping behavior and enabling features like abandoned cart tracking, checkout completion workflows, and engagement analytics.

## Key Features

* **Cart Lifecycle Management**: Create, update, complete, and delete shopping carts in real time.
* **Cart Status Tracking**: Supports Active, Abandoned, and Completed cart states.
* **Abandoned Cart Detection**: Automatically flags carts as abandoned after 24 hours of inactivity.
* **Product Enrichment**: Automatically enhances cart items with standardized global product and brand information for analytics and campaign targeting.

## Cart Data Model

The Cart object contains the following fields:

| Field                   | Type            | Description                                        | Required |
| ----------------------- | --------------- | -------------------------------------------------- | -------- |
| `app`                   | String          | Application identifier                             | Yes      |
| `id`                    | String          | Cart identifier (external ID)                      | Yes      |
| `customer`              | String          | Customer identifier                                | Yes      |
| `user`                  | String          | Optional user identifier (for authenticated users) | No       |
| `items`                 | Array           | Array of cart items                                | Yes      |
| `items[].externalId`    | String          | Product external ID                                | Yes      |
| `items[].quantity`      | Number          | Item quantity                                      | Yes      |
| `items[].price`         | Number          | Item price                                         | Yes      |
| `items[].category`      | String          | Product category                                   | No       |
| `items[].description`   | String          | Product description                                | No       |
| `items[].globalProduct` | String          | Standardized global product name                   | No       |
| `items[].globalBrand`   | String          | Standardized global brand name                     | No       |
| `total`                 | Number          | Total cart value                                   | No       |
| `status`                | String          | Cart status enum: Active, Abandoned, Completed     | Yes      |
| `firstAbandonedAt`      | Date/ISO String | Timestamp of first abandonment detection           | No       |
| `lastAbandonedAt`       | Date/ISO String | Timestamp of most recent abandonment detection     | No       |

## Cart Statuses

| Status        | Description                                           |
| ------------- | ----------------------------------------------------- |
| **Active**    | Cart is currently being used by customer              |
| **Abandoned** | Cart has been inactive for more than 24 hours         |
| **Completed** | Cart checkout has been completed (cannot be modified) |

***

## Endpoints

| Method   | Endpoint                 | Description                    |
| -------- | ------------------------ | ------------------------------ |
| `GET`    | `/v2/ecommerce/cart`     | List carts with filters        |
| `PATCH`  | `/v2/ecommerce/cart/:id` | Update cart by ID (Admin only) |
| `POST`   | `/v2/ecommerce/cart`     | Create or update cart          |
| `DELETE` | `/v2/ecommerce/cart/:id` | Delete cart                    |

***

## Authentication Headers

| Parameter                 | Description                                                                    | Type                  |
| ------------------------- | ------------------------------------------------------------------------------ | --------------------- |
| `gamix-app-id`            | Unique identifier of the APP.                                                  | Authentication header |
| `x-coretava-access-token` | Coretava service account token. **Must be used together with `gamix-app-id`**. | Authentication header |

> **Note**: `gamix-app-id` is required for all requests.
