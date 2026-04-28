# ArchFlow Studio

A browser-based tool for creating and animating microservice architecture diagrams. Describe your architecture in a simple DSL or plain language, and ArchFlow generates an animated SVG diagram with step-by-step API flow visualization.

**Live version:** [https://archflow.s3.cubbit.eu/index.html](https://archflow.s3.cubbit.eu/index.html)

![ArchFlow Studio](screen/archflow-studio.jpg)

> 🎬 [Demo video](screen/demo.mov)

---

## Running locally

> Not recommended — the AI assistant requires a Mimir API key and makes direct API calls that may be blocked by browser security policies when running from a local file.

1. Download `index.html`
2. Open it directly in your browser (`File → Open` or drag onto a browser tab)
3. Enter your Mimir API key in the key bar on the left panel

---

## ArchFlow DSL

ArchFlow uses a declarative text language to describe nodes, clusters, and flows. Write it directly in the editor or ask the AI assistant to generate it from plain language.

### Nodes

```
node <id> "<label>" type:<type> [emoji:<emoji>] [pos:<x>,<y>]
```

| Type | Default emoji | Role | Layout layer |
|------|--------------|------|-------------|
| `client` | 👤 | Browser, Mobile App, User | above gateway |
| `edge` | 🌐 | API Gateway, Load Balancer | top |
| `rp` | 🔁 | Reverse Proxy (nginx, haproxy) | top |
| `svc` | ⚙️ | Microservice, REST API | middle |
| `evt` | 📨 | Kafka, Queue, Event Bus | middle |
| `db` | 🗄️ | Database, Cache, Object Store | bottom |

- **id** — alphanumeric only, no spaces (`apiGw`, `ordersDb`)
- **emoji** — optional, overrides the default icon
- **pos** — optional manual position in SVG coordinates; set automatically when you drag a node

### Clusters

Groups nodes visually with a colored dashed border.

```
cluster "<label>" [id1, id2, ...] color:<#hex>
```

With zone-based layout and optional DNS label:

```
cluster "<label>" [id1, id2, ...] color:<#hex> type:<zone> dns:"hostname"
```

| Zone type | Position |
|-----------|----------|
| `gateway` | top row, full width |
| `coordinator` | left column |
| `swarm` | right column |
| `database` | below coordinator (left) |

> When any cluster uses `type:`, all clusters should have a type for correct zone layout.

`dns` is optional — the hostname is shown on hover and when an animated flow step enters the cluster.

### Flows

Defines a named sequence of API calls to animate.

```
flow <id> "<label>" color:<#hex>
  <from> -> <to>          "<API call>"  [note:"context"]
  <from> -> [t1, t2, t3]  "<API call>"  [note:"context"]
```

- Steps **must be indented** (2+ spaces or a tab)
- Each flow needs at least 2 steps
- `[t1, t2, t3]` creates a fork — the packet is sent to multiple targets simultaneously
- `note:` adds a context annotation shown in the info panel during playback

### Suggested colors

```
Clusters:  #BA7517  #185FA5  #0F6E56  #534AB7  #993556
Flows:     #EF9F27  #5DCAA5  #AFA9EC  #F09595  #97C459
```

### Rules

- Define all nodes **before** using them in clusters or flows
- Node IDs are alphanumeric only — no spaces, no hyphens
- Undefined node IDs are highlighted in red in the editor

---

## Example

```archflow
node user "User"         type:client
node gw   "API Gateway"  type:edge
node auth "Auth Service" type:svc
node db   "Auth DB"      type:db

cluster "Edge"     [gw]   color:#BA7517
cluster "Services" [auth] color:#185FA5
cluster "Data"     [db]   color:#534AB7

flow login "User Login" color:#EF9F27
  user -> gw   "POST /auth/login"   note:"credentials"
  gw   -> auth "forward request"
  auth -> db   "SELECT user"
  db   -> auth "{ hash, userId }"
  auth -> gw   "200 { token: JWT }"
  gw   -> user "200 { token: JWT }"
```

---

## Session storage (S3)

Sessions can be persisted to any S3-compatible bucket and synced across devices. The app signs requests with AWS Signature V4 directly from the browser — no backend required.

### Setup

1. Open **⊞ Sessions** → **☁ S3**
2. Fill in the fields:

| Field | Description |
|-------|-------------|
| Endpoint URL | Your S3-compatible endpoint (e.g. `https://s3.cubbit.eu`) |
| Bucket | Bucket name |
| Access Key | S3 API key ID |
| Secret Key | S3 API secret |

3. Click **Save config**, then **↓ Sync from S3** to pull existing sessions.

> The region is hardcoded to `us-east-1` for signature purposes, which is compatible with most S3-compatible providers regardless of actual region.

### How sessions are stored

Each session is saved as a JSON file at `archiflow/<session-id>.json` inside the bucket. Autosave writes to the currently open session — if no named session is open, changes go to a local-only autosave slot.

### CORS

The bucket must allow cross-origin requests from the browser. Add a CORS rule that permits `GET`, `PUT`, `DELETE`, and `HEAD` from the origin where the app is served.

Example CORS configuration:

```json
[
  {
    "AllowedOrigins": ["https://archflow.s3.cubbit.eu"],
    "AllowedMethods": ["GET", "PUT", "DELETE", "HEAD"],
    "AllowedHeaders": ["*"],
    "ExposeHeaders": ["ETag"]
  }
]
```

---

## Export

Use **Export HTML** to generate a self-contained viewer file with the diagram data baked in — no API key or internet connection required. Share it as a standalone file.

![ArchFlow Viewer](screen/visualizer.jpg)

---

## AI Assistant

The built-in AI assistant can generate DSL from plain language descriptions. Describe your architecture in the chat panel and click **Apply to editor** to load the generated DSL. The assistant preserves any existing DSL and only modifies what you ask for.

### LLM configuration

> **Currently only supported with Mimir, Cubbit's internal LLM service.** The assistant is not compatible with OpenAI, Anthropic, or other public providers out of the box.

The app calls the Mimir API directly from the browser using an OpenAI-compatible endpoint:

| Setting | Value |
|---------|-------|
| Endpoint | `https://mimir.cubbit.dev/v1` |
| Model | `vllm/mimir` |
| Protocol | OpenAI Chat Completions (`POST /chat/completions`) |

Enter your Mimir API key in the key bar at the top of the chat panel. The key is stored in `localStorage` and never sent anywhere other than `mimir.cubbit.dev`.
