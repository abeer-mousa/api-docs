# Products

The **Products API** allows Coretava clients to store and manage product information that is used across loyalty programs and advertising campaigns.

This API supports management of:

* Product attributes
* Pricing and availability
* Brand associations and hierarchy

Accurate product data enables:

* Precise audience targeting
* More efficient cross-channel ad delivery
* Deeper purchase behavior pattern analysis
* Advanced segmentation and personalization

***

## Endpoints

| Method   | Endpoint         | Description        |
| -------- | ---------------- | ------------------ |
| `GET`    | `/products/{id}` | Get Products By ID |
| `GET`    | `/products`      | List Products      |
| `PATCH`  | `/products/{id}` | Update Product     |
| `POST`   | `/products`      | Create Product     |
| `DELETE` | `/products/{id}` | Delete Product     |

***

## Authentication Headers

| Parameter                 | Description                                                                    | Type                  |
| ------------------------- | ------------------------------------------------------------------------------ | --------------------- |
| `gamix-app-id`            | Unique identifier of the APP.                                                  | Authentication header |
| `x-coretava-access-token` | Coretava service account token. **Must be used together with `gamix-app-id`**. | Authentication header |

> **Note**: Both headers are required for all requests.

<br />
