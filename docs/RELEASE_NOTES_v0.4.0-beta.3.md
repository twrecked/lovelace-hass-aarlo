# Lovelace Hass Aarlo v0.4.0-beta.3 — Release Notes

## Pan and tilt in live view

Open a live stream and tap an arrow to move the camera one step. Tap the home icon to return to the camera's saved home position. The controls appear automatically in both the card and the expanded player. Only supported directions appear, and the controls stay hidden on fixed cameras and during recording playback.

These controls require **hass-aarlo v0.9.0-beta.12 or later** for the `aarlo.camera_ptz` action. No card configuration changes are needed. If you're testing the VMC3083A, please share your results in [hass-aarlo#1209](https://github.com/twrecked/hass-aarlo/issues/1209).

## Upgrading via HACS

Open **HACS → Aarlo Glance → Redownload**, enable beta versions, and select `v0.4.0-beta.3`. Hard-refresh the dashboard to load the updated card.
