# ⚡ Order Execution Engine

A high-speed backend system designed to orchestrate token swaps across multiple decentralized exchanges (DEXs). It receives swap requests, determines the most efficient trading route, processes orders through a queue system, and streams live status updates over WebSockets.

---

## 🚀 Introduction

This service provides an end-to-end workflow for executing trades across Raydium and Meteora.  
It compares swap prices, routes trades intelligently, processes multiple orders in parallel, and allows clients to subscribe to order-level updates in real time.

The implementation is fully modular, easy to extend with additional DEXs, and suitable as the foundation for real trading infrastructure.

---

## 🧰 Technology Overview

**Languages & Runtime**

- TypeScript
- Node.js

**Core Libraries**

- **Fastify** – HTTP server + WebSocket support
- **BullMQ** – Redis-backed job queues
- **Redis** – Order persistence & queue management
- **ioredis** – Redis client
- **uuid** – ID generation
- **ts-node-dev** – Local TypeScript runtime with hot reload

---

## 🔑 Major Capabilities

### 🔹 1. Multi-DEX Quote Routing

- Queries Raydium and Meteora in parallel
- Selects the optimal quote based on best output
- Mock implementation simulates delays + DEX responses
- Returns detailed quote results per DEX

**Location:** `src/services/MockDexRouter.ts`  
This module handles:

- parallel quote fetching
- price comparison logic
- internal routing decisions

---

### 🔹 2. Real-time Order Status via WebSockets

Each order emits a series of lifecycle states:

- `pending`
- `routing`
- `building`
- `submitted`
- `confirmed`

Clients connect with:

```
ws://localhost:3001/ws?orderId=<id>
```

Fastify’s WebSocket plugin maintains active sessions and cleans them up automatically on disconnect.

**Implemented in:** `src/index.ts`

---

### 🔹 3. Scalable Order Processing Queue

- Uses BullMQ workers to process orders concurrently
- Redis-backed durability—orders persist through restarts
- Worker executes routing → transaction building → simulated confirmation
- Handles multiple orders simultaneously

**Queue setup:** `src/queue/orderQueue.ts`

---

### 🔹 4. Error Management

The system includes:

- validation of request bodies
- safe WebSocket message sending (checks connection state)
- logging on failures

**Potential enhancements you can add:**

- retry policies for failing DEX calls
- exponential backoff
- dead-letter queue
- fallback routing

---

## 📂 Project Layout

```
src/
│
├── api/               # HTTP route handlers (expandable)
├── queue/             # Queue initialization + config
│   └── orderQueue.ts
├── services/          # Routing + business logic
│   └── MockDexRouter.ts
└── index.ts           # Server + worker bootstrap
```

---

## 🏁 Setup Guide

### Requirements

- Node.js ≥ 18
- Redis ≥ 6
- npm or yarn

### Installation Steps

```bash
git clone <your-repo-url>
cd order-execution-engine
npm install
```

Start Redis:

```bash
docker run -d -p 6379:6379 redis
# OR use your OS service manager
```

Run the server:

```bash
npm start
# or
npm run dev
```

Server defaults to **[http://localhost:3001](http://localhost:3001)**

---

## 🔍 Quick Checks

**Health check**

```bash
curl http://localhost:3001/
```

Expected:

```json
{ "status": "Order Execution Engine Running" }
```

---

## 📘 How to Use

### 1. Create an Order

`POST /api/orders/execute`

**Payload:**

```json
{
  "tokenIn": "USDC",
  "tokenOut": "SOL",
  "amount": 100
}
```

Sample request:

```bash
curl -X POST http://localhost:3001/api/orders/execute \
  -H "Content-Type: application/json" \
  -d '{"tokenIn":"USDC","tokenOut":"SOL","amount":100}'
```

You’ll receive:

```json
{
  "orderId": "<uuid>",
  "message": "Order submitted successfully"
}
```

---

### 2. Subscribe to Order Events

Use the returned `orderId`:

```
ws://localhost:3001/ws?orderId=YOUR_ORDER_ID
```

Using wscat:

```bash
wscat -c "ws://localhost:3001/ws?orderId=YOUR_ORDER_ID"
```

Messages include statuses, quotes, chosen DEX, tx hash, and final executed price.

---

### 3. Example Workflow

```bash
# Submit order
R=$(curl -s -X POST http://localhost:3001/api/orders/execute \
   -H "Content-Type: application/json" \
   -d '{"tokenIn":"USDC","tokenOut":"SOL","amount":100}')

ID=$(echo $R | jq -r '.orderId')

# Stream updates
wscat -c "ws://localhost:3001/ws?orderId=$ID"
```

---

## 📡 API Summary

### `GET /`

Health response.

### `POST /api/orders/execute`

Creates an order; fields required:

- tokenIn
- tokenOut
- amount

### `GET /ws?orderId=...`

Opens WebSocket for live order updates.

---

## 🏗️ Internals & Workflow

```
Client → REST endpoint
      → Job stored in Redis (BullMQ)
      → Worker pulls job
          → Fetches quotes from DEXs
          → Picks best route
          → Builds simulated transaction
          → Emits WebSocket updates
          → Completes with tx hash + final price
```

---

## ⚙️ Configurability

Environment variables can be added for:

- Redis host/port
- server port
- additional DEX configuration

Defaults are in source files.

---

## 🧪 Test Suite

The project includes automated tests (routing, queueing, WebSocket flow, integration).  
Run them with:

```bash
npm test
npm run test:coverage
```

---

## 📝 Closing Notes

This engine is structured as a real-world foundation for DEX routing and execution.  
You can extend it with:

- real Raydium/Meteora SDK integrations
- blockchain transaction sending
- order persistence/storage
- enhanced monitoring
