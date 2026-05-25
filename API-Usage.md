# API Usage

## Endpoint

```
POST /api/v1/recommend
```

---

## What it does

- routes requests
- invokes recommendation pipeline
- returns structured tips

---

## Important Notes

- Phase 6 is the ONLY entrypoint
- No direct phase invocation allowed
- Response is deterministic

---

## Example Flow

Request → API → Pipeline → Response

