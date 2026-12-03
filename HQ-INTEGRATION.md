# Embedding Room Twin Studio in Huxley HQ

The studio is one self-contained page (`index.html`). There is no build step; every asset path is relative or a CDN URL, so it works under `https://<user>.github.io/<repo>/`.

## 1. Embed

```html
<iframe
  src="https://sebastianhuxley.github.io/huxleydesignlab/?org_id=ORG_ID&token=TOKEN"
  style="width:100%;height:100%;border:0"
  allow="fullscreen"></iframe>
```

With `org_id` present the studio runs in **HQ mode**:
- the page header is hidden and the studio fills the frame;
- the design library loads from and saves to HQ's design-sync API;
- everything it keeps in the browser is filed under `hq:<org_id>:`, so two businesses never share local data on the same computer;
- the token is removed from the address bar as soon as the page loads.

Without `org_id` it runs standalone, saving in the browser.

### Safer token hand-off (recommended)

A token in the URL can end up in browser history and server logs. Instead, embed with only `?org_id=ORG_ID` and send the token by message. The studio announces itself when ready:

```js
// in HQ, around the iframe
window.addEventListener('message', (e) => {
  if (e.origin !== 'https://sebastianhuxley.github.io') return;
  if (e.data?.type === 'hq-ready' || e.data?.type === 'hq-token-expired') {
    iframe.contentWindow.postMessage(
      { type: 'hq-auth', org_id: ORG_ID, token: freshToken() },
      'https://sebastianhuxley.github.io'
    );
  }
});
```

Messages the studio sends to HQ (target origin `https://hq.huxleyandpartners.com`):
- `{ type: 'hq-ready', org_id }` on load
- `{ type: 'hq-token-expired', org_id }` when the API answers 401/403

## 1b. Bridge mode (what Huxley HQ uses)

Embed with `?org_id=ORG_ID&bridge=1`. The studio then never calls an API or holds a token: it asks the page around it.

- Studio → HQ: `{ type: 'hq-req', id, op: 'list' | 'save' | 'delete', org_id, room_id?, name?, room_data? }`
- HQ → studio: `{ type: 'hq-res', id, ok: true, data }` or `{ type: 'hq-res', id, ok: false, error, status? }`
- `list` returns `{ rooms: [{ id, name, room_data, updated_at }] }`, `save` returns `{ id }`.

HQ must check `event.source === iframe.contentWindow` and `event.origin === 'https://sebastianhuxley.github.io'`, then run its own signed-in server functions.

## 2. API contract (REST mode, optional)

Base: `https://hq.huxleyandpartners.com/api/public/design-sync`, header `Authorization: Bearer <token>`.

| Action | Request | Response |
|---|---|---|
| Load | `GET ?org_id=…` | `{ rooms: [{ id, name, room_data, updated_at }] }` |
| Save / update | `POST` JSON `{ org_id, room_id?, name, room_data }` | `{ success: true, id }` |
| Delete | `DELETE ?org_id=…&room_id=…` | any 2xx |

`room_data` is the complete saved design (room shape, openings, finishes, every piece of joinery, prices and a small JPEG thumbnail as a data URL, typically 20–80 KB). Store it as JSON as-is.

The studio autosaves about two seconds after each change, and there is a **Save** button in the toolbar for saving immediately.

## 3. What HQ must do

1. **Check the token and the org on every call.** The token must belong to a user of that `org_id`; never trust `org_id` alone.
2. **Allow cross-origin calls (CORS)** from `https://sebastianhuxley.github.io`, including the preflight:
   - `Access-Control-Allow-Origin: https://sebastianhuxley.github.io`
   - `Access-Control-Allow-Methods: GET, POST, DELETE, OPTIONS`
   - `Access-Control-Allow-Headers: Authorization, Content-Type`
3. Accept request bodies of at least 1 MB (large rooms with thumbnails).
