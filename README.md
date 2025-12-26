# Project 2 v2 — Multi-Container App with Nginx Reverse Proxy (Docker Compose)

A production-style multi-container setup where a Node.js app runs privately behind an Nginx reverse proxy.

## Architecture
Browser → Nginx (8080) → App (internal:3000)

## What this demonstrates
- Docker Compose orchestration
- Reverse proxying with Nginx
- Service-to-service networking via Compose
- Health checks (`/health`) for operational readiness

## Run locally
```bash
Stop:

docker compose up --build
docker compose down

Save.

---

## 3) Add CI workflow (runs Node tests)
We’ll add a minimal test first so CI has something real.

### 3a) Add tests inside `app/`
```bash
cd app
npm i -D jest supertest

Create test folder + file: 

mkdir -p test
code test/app.test.js

Paste: 

const request = require("supertest");
const express = require("express");

const app = express();
app.get("/health", (req, res) => res.status(200).send("OK"));

test("GET /health returns 200", async () => {
  const res = await request(app).get("/health");
  expect(res.statusCode).toBe(200);
});

Update app/package.json scripts:

code package.json

Ensure:

"scripts": {
  "start": "node app.js",
  "test": "jest"
}

Run locally: 

npm test
cd ..

3b) Create GitHub Actions workflow

mkdir -p .github/workflows
code .github/workflows/ci.yml

Paste:
name: CI

on:
  push:
    branches: ["main"]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: app

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: "18"
          cache: "npm"
          cache-dependency-path: app/package-lock.json

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test

Save.

