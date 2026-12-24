# Thintava

**A canteen ordering app: order ahead, pay in the app, and collect food with a QR code.**

Thintava replaces paper tokens and counter queues. Customers order from their phones, the kitchen sees each order as it arrives, and managers control menus, stock and staff. One app supports multiple stores, each with its own canteens.

Built with Flutter, Firebase and Razorpay by a team of three.

> The source code is private. This page explains what the app does and how it works. I'm happy to walk through the code in an interview.

## Screenshots

| Browse the menu | Review and pay | Track and collect |
|:---:|:---:|:---:|
| <img src="screenshots/menu.jpeg" width="240" alt="Canteen menu with category filters, prices and Add buttons"> | <img src="screenshots/cart.jpeg" width="240" alt="Cart showing an item, the total and the payment button"> | <img src="screenshots/order-tracking.jpeg" width="240" alt="Order progress for one item, with a QR code for pickup"> |

## Awards
- 🥇 **1st Prize**, Ignite Business Hackathon, VIT Chennai (200+ teams)
- 🥈 **2nd Prize**, Bud to Business Competition
- 🥉 **3rd Prize**, State-Level Project Expo

## What each person can do

| Role | Main features |
|---|---|
| **Customer** | Browse menus, order for dine-in or takeaway, pay, track each item live, and collect with a QR code |
| **Kitchen staff** | Work through incoming orders, update each item's status, scan pickup codes, and manage the menu and discounts |
| **Canteen manager** | Manage menu items, stock and kitchen staff, and view analytics |
| **Store admin** | Add canteens, assign managers and configure payments |
| **Super admin** | Add stores, assign store admins and view analytics across stores |

## How an order works

```mermaid
sequenceDiagram
    actor C as Customer app
    participant F as Cloud Functions
    participant R as Razorpay
    participant D as Firestore
    actor K as Kitchen app

    C->>D: Hold stock for 10 minutes
    C->>F: Request payment order
    F->>F: Recalculate prices and discounts
    F->>R: Create payment order
    C->>R: Pay
    R->>F: Signed payment webhook
    F->>F: Verify signature, ignore duplicates
    F->>D: Create order
    D-->>K: Show new order
    K->>D: Mark items ready
    D-->>C: Update status and pickup QR
    K->>D: Scan QR and complete pickup
```

## Engineering highlights

**The server decides the price.** The app's total is never trusted. A Cloud Function recalculates it from menu prices and active discounts, and rejects the order if the totals don't match.

**Orders come from verified payments.** The server creates orders from Razorpay webhooks after checking their signature. If the same webhook arrives again, it's recognised and ignored.

**Items move independently.** Each item has its own status, so a drink can be collected while a meal is still cooking. The pickup QR code updates as more items become ready.

**Uncollected food doesn't block the queue.** A scheduled function cancels items left uncollected for two hours, and another clears expired stock holds.

## Tech stack

| Area | Technology |
|---|---|
| App | Flutter, Dart, Provider, GoRouter |
| Backend | Firebase Cloud Functions, TypeScript, Node.js |
| Data and sign-in | Cloud Firestore, Firebase Authentication, Firebase Storage |
| Payments | Razorpay |
| Notifications | Firebase Cloud Messaging |

## Contact
[LinkedIn](https://www.linkedin.com/in/mohith2212) · [GitHub](https://github.com/Mohith221205)
