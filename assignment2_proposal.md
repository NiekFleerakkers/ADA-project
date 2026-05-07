# ADA Assignment 2 — Implementation Proposal
**Bakkerij De Groot · GCP-native Architecture**
Domains: Order Management · Procurement · Delivery Assurance

---

## Architecture Overview

```mermaid
flowchart TB
    subgraph OM["🔵 ORDER MANAGEMENT  (Supporting)"]
        direction TB
        OS["**Order Service**
        Cloud Run · REST
        createOrder · getOrder
        cancelOrder · updateOrderStatus"]
        CW["**Cloud Workflows**
        Orchestration
        validate → checkStock
        → confirm → dispatch"]
    end

    subgraph PROC["🟣 PROCUREMENT  (Supporting)"]
        INV["**Inventory Function**
        Cloud Function · FaaS
        checkInventory · updateInventory
        createPurchaseOrder"]
    end

    PS(["☁️ **Cloud Pub/Sub**
    Choreography bus"])

    subgraph DA["🟢 DELIVERY ASSURANCE  (Core · MAS)"]
        direction TB
        PA["**Planning Agent**
        Cloud Run · Agent
        planDelivery
        logDeliveryEvent"]
        MA["**Monitor Agent**
        Cloud Function · FaaS
        monitorDelivery
        detectBreach"]
        BF["**Breach Function**
        Cloud Function · FaaS
        notifyCustomer"]
        MCP["🔴 **Telemetry MCP**
        Cloud Run · custom MCP server
        logEvent · queryEvents"]
    end

    FS[("🗄️ **Firestore**
    orders · inventory
    delivery-telemetry")]

    %% Orchestration (internal OM)
    CW <-->|calls| OS

    %% Order dispatched → Pub/Sub
    OS -->|"order.dispatched"| PS

    %% Cloud Workflows → Inventory (pre-confirm stock check)
    CW <-->|"checkInventory()"| INV

    %% Pub/Sub → Procurement
    PS -->|subscribe| INV

    %% Pub/Sub → Delivery Assurance
    PS -->|subscribe| PA

    %% Agent chain
    PA -->|MCP tools| MCP
    PA -->|"DeliveryPlanned"| MA
    MA -->|MCP tools| MCP

    %% Monitor → Pub/Sub (breach)
    MA -->|"quality.risk.detected"| PS

    %% Pub/Sub → Breach
    PS -->|subscribe| BF

    %% Monitor → Order Service (status update)
    MA -->|"delivery.status.update"| OS

    %% Firestore connections
    OS -.->|reads/writes| FS
    INV -.->|reads/writes| FS
    MCP -.->|reads/writes| FS

    %% Styling
    classDef rest fill:#dbeafe,stroke:#3b82f6,stroke-width:2px,color:#1e3a8a
    classDef faas fill:#f3e8ff,stroke:#9333ea,stroke-width:2px,color:#4c1d95
    classDef agent fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    classDef mcp fill:#fff0f0,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
    classDef pubsub fill:#fef9c3,stroke:#b45309,stroke-width:2px,color:#78350f
    classDef db fill:#f1f5f9,stroke:#475569,stroke-width:2px,color:#1e293b
    classDef wf fill:#fff7ed,stroke:#f97316,stroke-width:2px,color:#9a3412

    class OS rest
    class CW wf
    class INV faas
    class PA agent
    class MA faas
    class BF faas
    class MCP mcp
    class PS pubsub
    class FS db
```

> **Legend:** 🔵 Supporting domain · 🟢 Core domain · 🔴 Custom MCP server (built by us) · Solid arrows = events/calls · Dashed arrows = database access

---

## Services & GCP Resources

### 🔵 Order Management (Supporting)

| Service | GCP Resource | Notes |
|---|---|---|
| **Order Service** | Cloud Run (FastAPI · REST) | Stateless. 4 operations. Publishes `order.dispatched` on confirm. |
| **Cloud Workflows** | Google Cloud Workflows (YAML) | Orchestrates: validate → checkInventory → confirm → publish. |

**Operations:** `createOrder()` · `getOrder()` · `cancelOrder()` · `updateOrderStatus()`

---

### 🟣 Procurement (Supporting)

| Service | GCP Resource | Notes |
|---|---|---|
| **Inventory Function** | Cloud Function (Python · FaaS) | Triggered by `order.dispatched`. Reads/writes Firestore inventory collection. Mocked supplier response. |

**Operations:** `checkInventory()` · `updateInventory()` · `createPurchaseOrder()`

---

### 🟢 Delivery Assurance (Core Domain · MAS)

| Service | GCP Resource | Notes |
|---|---|---|
| **Planning Agent** | Cloud Run (Python · Agent) | Subscribes to `order.dispatched`. Groups orders by proximity, sorts by freshness window. Calls Telemetry MCP. Publishes `delivery.planned`. |
| **Monitor Agent** | Cloud Function (FaaS · Pub/Sub trigger) | Triggered by `delivery.planned`. Simulates time elapsed. Publishes `delivery.status.update` and `quality.risk.detected` if breach. |
| **Breach Function** | Cloud Function (FaaS · Pub/Sub trigger) | Triggered by `quality.risk.detected`. Calls `notifyCustomer()` — mocked email log. |
| 🔴 **Telemetry MCP** | Cloud Run (custom MCP server) | Built by us. Exposes `logDeliveryEvent()` and `queryDeliveryEvents()` tools over Firestore. Used by Planning Agent and Monitor Agent. |

**Operations:** `planDelivery()` · `logDeliveryEvent()` · `monitorDelivery()` · `detectBreach()` · `notifyCustomer()`

---

## Operations Summary (12 total — minimum required: 12)

| # | Operation | Service | Domain | GCP Type |
|---|---|---|---|---|
| 1 | `createOrder(items, address)` | Order Service | Order Management | Cloud Run |
| 2 | `getOrder(orderId)` | Order Service | Order Management | Cloud Run |
| 3 | `cancelOrder(orderId)` | Order Service | Order Management | Cloud Run |
| 4 | `updateOrderStatus(orderId, status)` | Order Service | Order Management | Cloud Run |
| 5 | `checkInventory(ingredientId)` | Inventory Function | Procurement | Cloud Function |
| 6 | `updateInventory(ingredientId, delta)` | Inventory Function | Procurement | Cloud Function |
| 7 | `createPurchaseOrder(items)` | Inventory Function | Procurement | Cloud Function |
| 8 | `planDelivery(orders[])` | Planning Agent | Delivery Assurance | Cloud Run |
| 9 | `logDeliveryEvent(event)` | Planning Agent → MCP | Delivery Assurance | MCP Tool |
| 10 | `monitorDelivery(deliveryId)` | Monitor Agent | Delivery Assurance | Cloud Function |
| 11 | `detectBreach(deliveryId)` | Monitor Agent | Delivery Assurance | Cloud Function |
| 12 | `notifyCustomer(orderId, message)` | Breach Function | Delivery Assurance | Cloud Function |

---

## End-to-End Use Case — Order Fulfilment

This scenario walks a single Bossche Bol order from placement to delivery, demonstrating both **orchestration** (Cloud Workflows) and **choreography** (Pub/Sub).

**Step 1 — Customer places order**
Customer calls `createOrder()` on the Order Service. Order is persisted in Firestore with status `pending`. Returns `orderId`.

**Step 2 — Cloud Workflows orchestrates confirmation** *(orchestration)*
Cloud Workflows runs the confirmation sequence in order:
1. Validate the order
2. Call `checkInventory()` on Inventory Function — confirm ingredients available
3. If OK → call `updateOrderStatus("confirmed")`
4. Publish `order.dispatched` to Cloud Pub/Sub

**Step 3 — Procurement reacts** *(choreography)*
Inventory Function is subscribed to `order.dispatched`. Runs `checkInventory()` — if any ingredient is below the reorder threshold, calls `createPurchaseOrder()` (mocked supplier response) and `updateInventory()`.

**Step 4 — Delivery planned** *(MAS + MCP)*
Planning Agent (Cloud Run) is also subscribed to `order.dispatched`. Runs `planDelivery()` — groups pending orders by proximity, sorts by remaining freshness window (most urgent first), assigns a courier. Calls `logDeliveryEvent()` via the Telemetry MCP Server → immutable record written to Firestore. Publishes `delivery.planned`.

**Step 5 — Delivery monitored** *(FaaS agent)*
Monitor Agent Cloud Function is triggered by `delivery.planned`. Runs `monitorDelivery()` — simulates time elapsed against the freshness deadline. Publishes `delivery.status.update` → Order Service calls `updateOrderStatus("in-transit")`. If simulated delivery exceeds freshness window → runs `detectBreach()` → publishes `quality.risk.detected`.

**Step 6 — Breach handled** *(if triggered)*
Breach Function is triggered by `quality.risk.detected`. Calls `notifyCustomer()` — logs a notification message (mocked email). Does not interrupt planning or monitoring.

---

## Requirements Checklist

| Requirement | Met? | How |
|---|:---:|---|
| ≥ 4 microservices / agents (excl. external APIs & MCP) | ✅ | 5 services: Order Service, Inventory Function, Planning Agent, Monitor Agent, Breach Function |
| ≥ 12 operations | ✅ | Exactly 12 — see table above |
| Services from ≥ 2 domains (core first) | ✅ | Delivery Assurance (Core) + Order Management + Procurement |
| Orchestration and/or choreography | ✅ | Cloud Workflows = orchestration · Pub/Sub = choreography |
| Mix of FaaS and RESTful | ✅ | Cloud Run = REST · Cloud Functions = FaaS |
| Agents must use custom MCP servers | ✅ | Telemetry MCP (Cloud Run) built by us — used by Planning Agent and Monitor Agent |
| Implementations mimic expected behaviour | ✅ | Rule-based logic + Firestore · supplier/email responses are mocked |

---

## Assumptions & Simplifications

- **No real Kafka** — Cloud Pub/Sub replaces Kafka. Same publish/subscribe model, no cluster setup required.
- **No real supplier API** — `createPurchaseOrder()` returns a hardcoded success response.
- **No real email** — `notifyCustomer()` prints a log or calls a mock HTTP endpoint.
- **No real payment** — payment is out of scope for the demo; orders are confirmed if inventory is sufficient.
- **Delivery simulation** — Monitor Agent simulates time elapsed rather than reading a real courier GPS signal.
- **Single Firestore database** — all domains write to their own collections (`orders`, `inventory`, `delivery-telemetry`). Acceptable for the demo; in production each domain would own its own database instance.
- **MCP server scope** — Telemetry MCP exposes only two tools (`logDeliveryEvent`, `queryDeliveryEvents`). Minimum to demonstrate the pattern.

---

## Proposed Division of Work

| Team Member | Implements |
|---|---|
| **Niek Fleerakkers** | Delivery Assurance: Planning Agent (Cloud Run), Monitor Agent (Cloud Function), Breach Function (Cloud Function), Telemetry MCP Server (Cloud Run) |
| **Lars Breepoel** | Order Management: Order Service (Cloud Run / FastAPI), Cloud Workflows YAML definition |
| **Jan Nemec** | Procurement: Inventory Function (Cloud Function), Firestore inventory schema |
| **Abdulhabir / Titas** | Shared infra: Firestore setup, Pub/Sub topics, GCP project config, end-to-end demo script |

> Everyone should be able to run the full demo before the **22nd May** lab session.
