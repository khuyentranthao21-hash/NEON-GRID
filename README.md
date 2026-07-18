# NEON GRID

English-language lightweight PWA game.

## Durable add-ons

- `neon_grid_pro_unlock` — Pro Mode Unlock — $5 — durable/non-consumable.
- `neon_grid_master_unlock` — Master Difficulty Unlock — $10 — durable/non-consumable.

Run locally with `python -m http.server 8080`.

The web build uses test purchases only. For Microsoft Store production, create both add-ons as durable products, replace the mock bridge in `store.js`, and restore Store ownership at startup. Do not consume these products.
