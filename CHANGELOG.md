# Changelog

## 1.4.2 — 2026-12-05

- Allow removing retired devices from Home Assistant through its native device
  removal action after verifying they are absent from the current shared inventory.
- Protect devices that are still shared, including offline devices, and the
  integration's diagnostic service device. Refuse removal when cloud access
  cannot be verified or the integration is not loaded.

## 1.4.1 — 2026-09-30

- Fix translated trigger and opening-request button names being overridden by
  an explicitly unnamed entity. Preserve the existing button entity identifier.

## 1.4.0 — 2026-09-30

- Keep REST health and the reconciliation schedule independent of incoming push
  reports, including repeated reports and recovery from REST failures.
- Retry failed OpenMQ credential renewals even while the old connection remains
  active, and recover with fresh credentials after unexpected disconnects.
- Require successful acknowledgement of every subscription before declaring
  cloud push healthy.
- Add a per-device option to disable cover closing for controllers with an
  automatic close timer, with an opening-request button label in this mode.
- Add a read-only, translated controller-alarm sensor. Retain raw controls as
  advanced diagnostic entities and preserve existing entity identifiers and
  enablement preferences.
- Correct the door travel-time label and translate device entities, alarm
  states, and command errors into English and Spanish.
- Record safe failure categories and connection/renewal outcomes in downloaded
  diagnostics; distinguish planned renewals from unexpected disconnects in logs.
- Exclude only matching command confirmations from REST recovery metrics instead
  of skipping unrelated changes in the same poll.
- Reuse the initial shared inventory, copy only the reported device's datapoints
  on push, improve runtime types, and add behavioral regression tests.

## 1.3.0 — 2026-09-17

- Add a dedicated **Tuya Shared Cloud** service device for integration-level
  diagnostics.
- Move the existing Cloud push connectivity entity onto that service device and
  add an independent REST polling health entity.
- Add enabled timestamp, delivery-ratio, and REST-correction sensors, plus
  optional detailed counters, polling duration, interval, and shared-device
  count.
- Count the initial REST reconciliation and failed attempts, and record the
  latest attempt, success, failure, and duration without exposing credentials or
  device values.
- Keep diagnostic health entities available while a transport is down so they
  show the failure instead of becoming unavailable.
- Keep device entities available when REST fails but OpenMQ remains connected
  and subscribed.
- Add English and Spanish entity translations and expand standalone coverage.
## 1.2.0 — 2026-09-16

- Correct garage-door control for Tuya category `ckmkzq` to use the standard
  Boolean `switch_1` datapoint instead of the unrelated `door_control_1` enum.
- Add independent per-device options for command inversion, contact-state
  inversion, contact-state trust, and the stateless door trigger button.
- Add a stateless garage-door trigger that remains safe to use when the physical
  contact is stuck or unreliable.
- Stop applying optimistic command values: Tuya push or REST must now confirm a
  state before Home Assistant displays it.
- Keep every raw function exposed, including `switch_1`, `door_control_1`, and
  physically unsupported close commands.
- Move Paho MQTT certificate loading off Home Assistant's event loop.
- Log the normal interval between MQTT connection and subscription
  acknowledgement at debug level instead of warning.
- Document garage-door quirks and the recommended configuration workflow.

## 1.1.0 — 2026-09-16

- Import only devices received through Tuya individual device sharing.
- Add Smart Home OpenMQ cloud push with automatic credential renewal.
- Add a slow REST reconciliation safety net and push-delivery diagnostics.
- Expose writable Boolean, Integer, and Enum datapoints as Home Assistant
  entities while retaining read-only datapoints.
- Add a garage cover entity backed by the physical door-contact state.
- Add HACS metadata, local brand artwork, automated validation, and standalone
  tests.
