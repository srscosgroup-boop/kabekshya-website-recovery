# KABEKSHYA website recovery — evidence package

This package was extracted from the Chrome HAR supplied by the site owner.

## Recovered
- Original HTML document.
- Original compiled Webpack frontend bundle (decoded from HAR base64).
- Captured CSS responses.
- Captured API JSON snapshots for products, collection products, and auth/me.
- Product thumbnail/card images and two remote editorial images when their bodies were included in the HAR.
- Request inventory and Webpack module path markers.

## Important limitations
- This is an evidence/recovery package, not yet a clean, runnable independent rebuild.
- The compiled bundle may depend on the original server/API routes and Emergent runtime.
- HAR does not include database contents beyond the responses observed during this browsing session.
- Auth endpoint returned HTTP 401 in the capture.
- Font requests were recorded, but font binary response bodies were not included in the HAR.
- The HAR includes a WebSocket handshake, not a full backend implementation.
- No secrets or session credentials should be assumed recoverable from this file.

## Next stage
Reverse-engineer the frontend bundle into readable modules, map the page/components and API dependencies, then implement an independent app with local product data and replaceable backend adapters.
