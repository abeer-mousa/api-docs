# Order Hub

The **Order Hub API** enables Coretava clients to track, process, and analyze customer orders in real time — powering loyalty transactions, reward eligibility, and campaign performance measurement.
Seamlessly integrated with leading e-commerce platforms like VTEX, Shopify, and PrestaShop, as well as CRM systems such as Salesforce, the Order Hub API ensures synchronized order data, streamlined fulfillment, and insightful analytics that drive smarter marketing decisions.

## Order Process Flow

<br />

```mermaid
flowchart LR
    A["Order Request"] --> B{"Order Exists?"}
    B -- Yes --> G["End with error<br>order exists"]
    B -- No --> C{"User Exists?"}
    C -- Yes --> F["Create Order"]
    C -- No --> D{"autoEnroll?"}
    D -- True --> E["Create User"]
    D -- False --> H["End with error<br>user not exists"]
    E --> F
    F --> I["End (Success)"]

    G@{ shape: rect}
    H@{ shape: rect}
     A:::start
     A:::start
     B:::decision
     B:::decision
     G:::error
     G:::error
     C:::decision
     C:::decision
     F:::action
     F:::action
     D:::decision
     D:::decision
     E:::action
     E:::action
     H:::error
     H:::error
     I:::endpoint
     I:::endpoint
    classDef start    fill:#d5f5e3,stroke:#27ae60,stroke-width:2px,color:#1e6b3e,font-weight:bold
    classDef decision fill:#fef9e7,stroke:#f39c12,stroke-width:2px,color:#8a5a00,font-weight:bold
    classDef action   fill:#fef3cd,stroke:#f1c40f,stroke-width:2px,color:#7f5a00,font-weight:bold
    classDef error    fill:#fad4d4,stroke:#e74c3c,stroke-width:2px,color:#a01d1d,font-weight:bold
    classDef endpoint fill:#d5f5e3,stroke:#27ae60,stroke-width:2px,color:#1e6b3e,font-weight:bold



```

<br />

### 1. Order Creation

* The user submits an order through the API, providing essential details such as **order items**, **total amount**, and **customer email**.
* Each order must contain at least one item, and the order source must be set to `offline ` to differentiate it from `online ` orders.

### 2. User Enrollment (`autoEnroll`)

<Table>
  <thead>
    <tr>
      <th>
        `autoEnroll`
      </th>

      <th>
        Behavior
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        **`true`**
      </td>

      <td>
        * If the user **does not exist** in the Coretava database, the system **automatically creates a new user record**- Points are then assigned based on the **order amount** and  the configured**purchase threshold**.
      </td>
    </tr>

    <tr>
      <td>
        **`false`**
      </td>

      <td>
        * If the user **does not exist**, the API returns an **error**: `User does not exist.
      </td>
    </tr>
  </tbody>
</Table>

### 3. Order Validation

* Each order request must include a **unique `externalId`** to ensure proper tracking and deduplication.
* If the **same `externalId`** is submitted more than once, the system rejects the duplicate request and returns the following error:

> **Error**: `Order with this externalId already exists.`

## Endpoints

| Method                                                                                               | Endpoint                     | Description                           |
| ---------------------------------------------------------------------------------------------------- | ---------------------------- | ------------------------------------- |
| [`GET`](https://coretava-documentation.readme.io/update/reference/genericorderscontroller_get#/)     | `/ecommerce/orders-hub/{id}` | Retrieve an order by its unique ID.   |
| [`GET`](https://coretava-documentation.readme.io/update/reference/orderscontroller_list#/)           | `/order`                     | Retrieve a list of all orders.        |
| [`POST`](https://coretava-documentation.readme.io/update/reference/genericorderscontroller_create#/) | `/ecommerce/orders-hub/`     | Create a new order record.            |
| [`DELETE`](https://coretava-documentation.readme.io/update/reference/orderscontroller_delete#/)      | `/order/{id}`                | Delete an existing order record by ID |

## Authentication Headers

| Parameter                 | Description                                                                    | Type                  |
| ------------------------- | ------------------------------------------------------------------------------ | --------------------- |
| `gamix-app-id`            | Unique identifier of the application making the request.                       | Authentication header |
| `x-coretava-access-token` | Coretava service account token. **Must be used together with `gamix-app-id`**. | Authentication header |

> **Note**: Both headers are required for all Order Hub API requests.
