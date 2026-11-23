# 00 - Architecture & Codebase Map

## File Structure
- `bookings_fleet_enterprise.html` — Single-file UI, CSS, and application logic.

## Core DOM IDs
- `#app` — Main application container
- `#vehicle-list` — Registered fleet vehicles container
- `#schedule-grid` — Slot schedule matrix
- `#calendar-modal` — Pop-up modal for date/slot selection
- `#paneTrainerRegistration` — Trainer registration form and trainer profile cards (`#trainerProfileList`)
- `#paneTrainerSchedule` — Trainer schedule builder (single date / date range + weekly or monthly recurring hours)
- `#trainerWeeklyRows`, `#trainerMonthlyGrid` — Recurrence inputs (weekday rows / day-of-month chips)
- `#savedTrainerScheduleList` — Saved trainer working-hour rules

## State Keys
- `vehicles` — Array of registered fleet items (bikes, cars, JCB/Excavators, mini buses, forklifts, tempos)
- `bookings` — Active and historical slot assignments
- `restWindows` — Configured cooldown/rest durations per vehicle category
- `trainers` — Trainer roster and profiles (`id`, `name`, `phone`, `specialty`, `experience`, `languages`, `hub`, `vehicleId`, `role`)
- `trainerSchedules` — Trainer working-hour rules: `{ trainerId, scope: "single"|"range", startDate, endDate, recurrence: "weekly"|"monthly", weekly: [{ day, start, end }], monthly: [{ dayOfMonth, start, end }] }`

## Line Number Reference
- `<style>` block: Lines 1–XX
- HTML layout & modals: Lines XX–XX
- State & storage helpers: Lines XX–XX
- Slot generation & rendering: Lines XX–XX
