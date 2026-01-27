# Open WebUI on OpenShift

Deploy Open WebUI for offline/air-gapped environments with vLLM and RHOAI inference endpoints.

## Deploy

```bash
oc apply -k .
```

## Verify

```bash
oc get pods -n open-webui
oc get route -n open-webui
```

## Configure

1. Open the route URL
2. Create admin account (first user becomes admin)
3. Go to **Admin Panel** → **Settings** → **Connections** → **OpenAI API**
4. Add your vLLM endpoint URL and API token

## Features

- **Offline mode** - No internet required, all external fetches disabled
- **Server-side API** - Connections made from pod (bypasses CORS)
- **Self-signed certs** - SSL verification disabled for OpenShift routes
- **Persistent storage** - User data stored on PVC

## Files

| File | Purpose |
|------|---------|
| `configmap.yaml` | Feature toggles, API settings, offline config |
| `deployment.yaml` | Container resources, image tag |
| `pvc.yaml` | Storage size (default: 2Gi) |
| `route.yaml` | External hostname |

## Cleanup

```bash
oc delete -k .
```
