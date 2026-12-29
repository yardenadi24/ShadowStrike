# Dashboard

React 18, TypeScript, Vite, Tailwind. A local web UI for the agent's REST API at `/api/v1` (port 9443).

**No live backend.** `src/PhantomCore/API/RESTServer` implements the server side, but no caller found that starts it, so the
pages have nothing to talk to. The product's real UI is the Qt client in `PhantomHome/UI`.

| Path | Role |
|---|---|
| `src/api/client.ts` | all HTTP calls |
| `src/pages/` | Overview, Alerts, Threats, Scan, Quarantine, Reports, ThreatIntel, Settings |
| `src/components/`, `src/hooks/`, `src/types/`, `src/utils/` | layout, polling hooks, API types, formatting |

```bash
cd dashboard && npm install
npm run dev | build | lint | type-check
```

Keep `src/types/index.ts` in step with the JSON from `RESTServer.cpp`. The API must stay on localhost.
