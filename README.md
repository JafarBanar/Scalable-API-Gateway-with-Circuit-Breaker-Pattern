# Scalable API Gateway with Circuit Breaker Pattern

An API gateway in Go that puts a circuit breaker in front of a Rust cache service backed by Redis, with a small web dashboard that shows the breaker state.

## Features

- **Circuit Breaker Pattern Implementation**
  - CLOSED state: Normal operation, requests flow through
  - OPEN state: Fails fast when service is down
  - HALF-OPEN state: Tests service recovery
  - Automatic state transitions based on failure thresholds

- **Real-time Monitoring Dashboard**
  - Live state visualization with Chart.js
  - WebSocket-based real-time updates
  - State change timeline
  - Color-coded status indicators

- **Gateway**
  - Rate limiting: 100 requests per minute per client IP (the `/health`, `/metrics` and `/api/cache` paths are not limited)
  - API key authentication
  - Prometheus metrics at `/metrics`

- **Technology Stack**
  - Go (API Gateway)
  - Rust (Cache Service)
  - Redis (Caching)
  - WebSocket (Real-time Updates)
  - Chart.js (Visualization)
  - Docker (Containerization)

## Getting Started

### Prerequisites

- Docker and Docker Compose
- To build without Docker: Go 1.21 or later and Rust 1.82 or later

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/JafarBanar/Scalable-API-Gateway-with-Circuit-Breaker-Pattern.git
   cd Scalable-API-Gateway-with-Circuit-Breaker-Pattern
   ```

2. Build and run with Docker Compose:
   ```bash
   docker-compose up --build
   ```

3. Access the monitoring dashboard:
   ```
   http://localhost:8080/monitor
   ```

## API

| Method and path | Description |
|---|---|
| `POST /api/cache` | Store `{"key": "...", "value": "...", "ttl": 60}` (`ttl` in seconds, optional) |
| `GET /api/cache/{key}` | Read a value |
| `GET /api/example` | Example protected endpoint |
| `GET /health` | Health check |
| `GET /metrics` | Prometheus metrics |
| `GET /monitor` | Dashboard |
| `GET /test-circuit` | Start the simulated breaker test |

The `/api` paths need the header `Authorization: Bearer <API_KEY>`.

## Configuration

### Environment Variables

```env
PORT=8080                    # API Gateway port
CACHE_SERVICE_URL=http://localhost:8081  # Cache service URL
API_KEY=your-secret-key      # API key (this is also the default, so change it)
```

### Circuit Breaker Settings

```go
MaxRequests: 1              // Allow only one request in half-open state
Timeout: 10 * time.Second   // Time before transitioning to half-open
ConsecutiveFailures: 3      // Number of failures before opening circuit
```

## Monitoring

The dashboard receives breaker state changes over a WebSocket and plots them with Chart.js. `/metrics` exposes request counts and request duration, and `docker-compose.yml` starts Prometheus on port 9090 to scrape them.

## Testing

Run the circuit breaker test sequence:
1. Click "Run Circuit Breaker Test" on the dashboard
2. Watch the state transitions:
   - CLOSED → OPEN (after 3 failures)
   - OPEN → HALF-OPEN (after 10 seconds)
   - HALF-OPEN → CLOSED (after successful request)

The test sends simulated failures through the gateway's breaker; it does not stop the cache service.

## Architecture

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│                 │     │                 │     │                 │
│  API Gateway    │────▶│  Cache Service  │────▶│     Redis       │
│    (Go)         │     │    (Rust)       │     │                 │
│                 │     │                 │     │                 │
└─────────────────┘     └─────────────────┘     └─────────────────┘
        │
        │
        ▼
┌─────────────────┐
│                 │
│  Monitoring     │
│  Dashboard      │
│                 │
└─────────────────┘
```

## Limitations

- The breaker counts a failure only when the request to the cache service fails at the transport level. An HTTP 500 response counts as a success.
- The `status` label on `http_requests_total` is always 200, so the metrics cannot be used for error rates.
- `RATE_LIMIT` is read but not applied; the limit is fixed in `main.go`.
- The gateway serves plain HTTP. There is no TLS.
- The gateway uses [sony/gobreaker](https://github.com/sony/gobreaker). The package in `api-gateway/circuitbreaker/` is a separate hand-written breaker with its own tests.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- [Go Circuit Breaker](https://github.com/sony/gobreaker)
- [Chart.js](https://www.chartjs.org/)
- [Gorilla WebSocket](https://github.com/gorilla/websocket)
- [Prometheus Client](https://github.com/prometheus/client_golang) 