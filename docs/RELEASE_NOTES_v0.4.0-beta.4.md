# Lovelace Hass Aarlo v0.4.0-beta.4 — Release Notes

## Event Captions & Recognition in Library Tooltips

When hovering over or viewing recordings in the library view, the card now displays Arlo Intelligence event captions, recognized people, and recognized vehicles alongside the capture timestamp.

### Improvements & Fixes

- **Live Tooltip Updates**: Automatically updates hover tooltips as new captions or recognized people/vehicles arrive from Home Assistant without requiring a page refresh.
- **Request Coalescing**: Coalesces concurrent library reload requests to prevent duplicate WebSocket lookups when recordings and caption updates arrive close together.
- **Localization**: Added captions, people, and vehicles tooltip labels to English, French, and Arabic translation packs.

## Requirements

- Requires **hass-aarlo v0.9.0-beta.13 or later** for caption and recognition data.

## Upgrading via HACS

Open **HACS → Aarlo Glance → Redownload**, enable beta versions, and select `v0.4.0-beta.4`. Hard-refresh the dashboard to load the updated card.
