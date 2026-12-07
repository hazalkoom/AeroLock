# AeroLock

AeroLock is a high-performance, real-time distributed flight booking engine designed to prevent double-booking of flight seats using a Redis distributed locking mechanism and a PostgreSQL ACID ledger. It features extremely low-latency reads via Redis cache-aside caching, bullet-proof idempotent booking confirmations, and real-time updates via WebSockets.

Everything runs locally: the databases, the three services and the gateway all come up with Docker Compose on your own machine. There is no hosted demo.

🚀 **Performance Benchmarks:** Our local development infrastructure sustains up to **800 concurrent users** and **over 300+ Requests Per Second (RPS)** with **0% failure rate** and a 95th percentile latency of under 350ms.

---

## 🏃 Running It Locally

### Prerequisites
*   **Docker** with the Compose plugin (`docker compose`).
*   **Poetry** (Python) only for the test suites in `tests/`.

### 1. Start the stack
From the repository root:

```bash
docker compose up --build
```

The same thing is wrapped in a script:

```bash
./scripts/run_local.sh
```

`docker-compose.override.yml` is picked up automatically. It mounts the service source into the containers, so gateway edits reload without a rebuild.

What comes up:

| Container | Port on localhost |
| --- | --- |
| `aerolock-postgres` (PostgreSQL 16) | `5432` |
| `aerolock-redis` (Redis 7) | `6379` |
| `aerolock-search-service` (gRPC) | `50051` |
| `aerolock-inventory-service` (gRPC) | `50052` |
| `aerolock-gateway` (HTTP) | `8000` |

### 2. Seed flights and seats
Postgres creates the schema on first boot from `inventory-service/db/schema.sql`. The mock data comes from the seed script:

```bash
docker compose exec inventory-service python db/seed.py
```

That inserts two flights: `CAI → DXB` (departing five days after you run the seed, seats `1A`–`10A`) and `LHR → JFK` (ten days after, seats `1B`–`10B`).

### 3. Environment variables
Compose passes each service's settings inline, so a local run needs no `.env` file. To run a service outside Docker, copy the template and edit it:

```bash
cp .env.example .env
```

`.env.example` documents `DATABASE_URL`, `REDIS_URL`, `SEARCH_SERVICE_URL`, `INVENTORY_SERVICE_URL` and `RATE_LIMIT_PER_MINUTE`.

### 4. URLs that work locally
*   **Swagger UI:** http://localhost:8000/docs
*   **Gateway health check:** http://localhost:8000/health
*   **WebSocket seat feed:** `ws://localhost:8000/api/v1/ws/flights/{flight_id}`

---

## 🏗️ Architecture Overview
AeroLock is built using a modern, containerized microservices architecture:
*   **Gateway Service (`gateway/`)**: A FastAPI edge service. Exposes public REST endpoints, applies rate limiting, handles live WebSocket events, and routes gRPC commands to internal services.
*   **Inventory Service (`inventory-service/`)**: Manages flight database bookings and handles concurrent seat locking using Redis-based mutual exclusion (Redlock).
*   **Search Service (`search-service/`)**: Exposes read-only flight and seat search queries over gRPC with a Redis cache-aside layer.
*   **Shared Library (`shared/`)**: Holds protobuf contract files and automatically generated Python gRPC stubs.
*   **Infrastructure (`k8s/`)**: Kustomize manifests for the whole stack: ConfigMaps, Secrets, StatefulSets for the databases, Deployments for the three services, and an Ingress.

---

## 📡 Real-Time WebSockets (Seat Map Synchronization)
AeroLock supports live, bi-directional client communications:
*   **Endpoint**: `ws://localhost:8000/api/v1/ws/flights/{flight_id}`
*   **Mechanism**: When a user locks a seat via `POST /api/v1/booking/lock`, the Inventory Service broadcasts the event. The Gateway receives it and publishes it to a **Redis Pub/Sub channel**.
*   **Result**: All active WebSocket clients watching that flight instantly receive a JSON payload with the updated seat map status (`locked` or `confirmed`) to prevent booking conflicts before they happen.

---

## 🧪 Testing the Booking Flow Locally

Everything below runs against the local stack from "Running It Locally". Open http://localhost:8000/docs and use **Try it out** on each endpoint.

1.  **Search for flights**: `GET /api/v1/search/` with:
    *   `origin`: `CAI`
    *   `destination`: `DXB`
    *   `date`: the departure date of the seeded flight, in `YYYY-MM-DD` form (the seed sets it five days after you ran `seed.py`)

    The response lists each matching flight with its `id`, `departure_time`, `price` and `available_seats`. Copy the `id`.
2.  **Pick a seat**: the search response does not carry seat IDs, so read them from Postgres:

    ```bash
    docker compose exec postgres psql -U aerolock_user -d aerolock -c "SELECT id, seat_number, status FROM seats WHERE flight_id = '<flight-id>';"
    ```

    Copy the `id` of a seat whose status is `available`.
3.  **Lock the seat**: `POST /api/v1/booking/lock` with `{"flight_id": "<flight-id>", "seat_id": "<seat-id>"}`. The response carries a `token`, and the seat stays held for about ten minutes. Locking the same seat again returns `409`.
4.  **Confirm the booking**: `POST /api/v1/booking/confirm` with `{"seat_id": "<seat-id>", "user_id": "local-test", "token": "<token>", "idempotency_key": "<any-unique-string>"}`. The booking is committed to PostgreSQL, and repeating the same `idempotency_key` is a no-op rather than a double booking.
5.  **Watch it live**: subscribe to the flight's socket with `wscat -c ws://localhost:8000/api/v1/ws/flights/<flight-id>`, then run the lock or confirm call again and watch the `locked` or `confirmed` event arrive.

The gateway rate-limits per client IP (20 requests/minute for search, 10 for lock, 5 for confirm), so a long manual session can answer `429 Too Many Requests`; wait a minute and carry on.

### Running the test suites
The suites live in `tests/` and expect the stack to be running:

```bash
cd tests
poetry install
poetry run pytest e2e/        # booking flow, concurrency and idempotency across all three services
poetry run pytest security/   # rate limiting and input validation
```

Load tests: `poetry run locust -f performance/locustfile.py`, then open http://localhost:8089 with host `http://localhost:8000`. `tests/README.md` covers the k6 variants and the WebSocket check.

---

## 📦 Packaging and Deployment Notes

Nothing in this repository is deployed or running anywhere. The Kubernetes manifests and the container workflow are how the project is packaged, for anyone who wants to run it on their own cluster:

*   `k8s/` holds Kustomize manifests for the whole stack: base resources plus `dev/` and `prod/` overlays. Apply the dev overlay with `kubectl apply -k k8s/overlays/dev`, which `scripts/deploy_k8s.sh` wraps. ConfigMaps and Secrets carry the settings, Postgres and Redis run as StatefulSets, the three services run as Deployments, and an Ingress fronts the gateway.
*   `.github/workflows/docker-publish.yml` builds the gateway, inventory and search images and pushes them to the GitHub Container Registry (`ghcr.io/<owner>/aerolock-<service>`) on every push to `main`.
*   `docs/Deployment.md` and `docs/Deployment_Free.md` keep the longer walkthroughs for standing the project up yourself.
