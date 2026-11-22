# 00 - Architecture & Codebase Map

## File Structure
- `bookings_fleet_enterprise.html` — Single-file UI, CSS, and application logic.

## Core DOM IDs
- `#app` — Main application container
- `#vehicle-list` — Registered fleet vehicles container
- `#schedule-grid` — Slot schedule matrix
- `#calendar-modal` — Pop-up modal for date/slot selection

## State Keys
- `vehicles` — Array of registered fleet items (bikes, cars, JCB/Excavators, mini buses, forklifts, tempos)
- `bookings` — Active and historical slot assignments
- `restWindows` — Configured cooldown/rest durations per vehicle category

## Line Number Reference
- `<style>` block: Lines 1–XX
- HTML layout & modals: Lines XX–XX
- State & storage helpers: Lines XX–XX
- Slot generation & rendering: Lines XX–XX
