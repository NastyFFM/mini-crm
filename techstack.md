# Tech Stack — Mini CRM

## Project Type
Standalone App — eigenes Git-Repo neben PulseOS

## Allowed
- Vanilla ES6+ JavaScript
- Everything in ONE index.html (HTML + CSS + JS)
- PulseOS SDK: <script src="/sdk.js"></script>
- CSS variables: var(--bg), var(--text), var(--teal), var(--border), var(--bg-card), var(--text-dim)
- Node.js built-ins only server-side (http, fs, path, crypto)

## Forbidden
- No npm, no node_modules, no build tools
- No frontend frameworks (React, Vue, Angular)
- No separate .js/.css files for PulseOS apps

## manifest.json Required Fields
name, icon, color, description, inputs, outputs, dataFiles

## Data API
- Read: GET /app/mini-crm/api/<file>
- Write: PUT /app/mini-crm/api/<file>
