# Services

Backend APIs and background workers.

## Guidelines

- One subfolder per service (for example `supplier-directory/`, `inventory-api/`).
- Each service is an independent Python project managed with `uv`, with its own `pyproject.toml`, `.env.example` and README.
- Business rules live in the service layer, never in route handlers.
- Configuration is read from environment variables in a single module per service.

## Contents

_No components yet._
