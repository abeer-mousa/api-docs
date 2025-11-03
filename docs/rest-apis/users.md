# Users

The Users Module forms the backbone of Coretava’s Loyalty and Gamification Platform, handling everything from user account management and authentication to tier progression and engagement tracking.

## Key Features

* **User Lifecycle Management**: Complete CRUD operations for user profiles.
* **Authentication & Authorization**: Secure Login, registration, password management, and JWT token generation.
* **User Types**: Supports multiple user states, including Member, Draft, and Prospect.
* **Points Management**: Tracks Gems (points) and Experience (EXP), with full transaction history via the Core Loyalty – Pointing System.
* **Tier System**: Automatic tier evaluation and progression based on accumulated points/exp (Core Loyalty - Pointing System)
* **Referral System**: Manages referral links, user relationships, and reward tracking through the Core Loyalty Engine.

## User Types

1. **Member**: Fully registered users with verified email/phone, eligible to participate in all loyalty and gamification activities.
2. **Draft**: Temporary user profiles created during registration, which can later be upgraded to Member.
3. **Prospect**: Potential users who have started but not completed registration or verification.

## Endpoints

| Method   | Endpoint                 | Description                                                  |
| -------- | ------------------------ | ------------------------------------------------------------ |
| `POST`   | `/users/register`        | Register a new user.                                         |
| `GET`    | `/users`                 | Retrieve a list of users with filters (Admin authenticated). |
| `GET`    | `/users/:id`             | Get user by ID (App authenticated)                           |
| `GET`    | `/users/external-id/:id` | Get user by external ID (App authenticated)                  |
| `GET`    | `/users/phone/:phone`    | Get user by phone (Admin authenticated)                      |
| `PATCH`  | `/users/:id`             | Update user by ID (Admin authenticated)                      |
| `DELETE` | `/users/:id`             | Delete user by ID (Admin authenticated)                      |

## Authentication Headers

| Parameter                 | Description                                                                    | Type                  |
| ------------------------- | ------------------------------------------------------------------------------ | --------------------- |
| `gamix-app-id`            | Unique identifier of the APP.                                                  | Authentication header |
| `x-coretava-access-token` | Coretava service account token. **Must be used together with `gamix-app-id`**. | Authentication header |

> **Note**: `gamix-app-id` is required for all requests.
