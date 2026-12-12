# Evidence Workspace

The modern frontend is stored in `index.html`. It requires the supplied FastAPI backend (`web.api:app`) and the BOM-EAR Python engine; these are not yet published here.

From a full source checkout:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[web]'
python -m uvicorn web.api:app --host 127.0.0.1 --port 8000
```

Open http://127.0.0.1:8000. Uploaded CSVs are sent to the same-origin server; the resolver runs offline. Keep the server on localhost for private work. The browser limits uploads to 5 MB; a corresponding server-side limit is included in the prepared source package. Do not expose the development server publicly without authentication, authorization, request limits and deployment hardening.

The interface renders untrusted values using text-only DOM operations and does not load a CDN. It uses the Python engine rather than duplicate browser classification rules. Sandbox checkout no longer pretends to grant entitlements. Since the existing API returns draft artifacts directly, the cosmetic download paywall has been removed; enforce subscription authorization on the server before using it commercially.

Draft findings are not regulatory clearance. The lockfile remains writable.

Local verification: 31 Python tests passed in the prepared source package. Browser interactions were tested using Chromium with requests bridged to the actual FastAPI TestClient (direct localhost navigation was blocked in the test environment). No public deployment or live payment was tested.
