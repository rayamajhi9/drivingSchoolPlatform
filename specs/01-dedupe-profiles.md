# 01 - Feature Modification Spec: Dedupe Profiles

## Objective
Prevent duplicate vehicle or operator profiles during registration and bulk import.

## Requirements
- Normalize unique identifiers (e.g., registration plate / profile ID) before insertion.
- Merge or prompt user on conflict rather than creating duplicate entries.
- Update state cleanly without breaking existing booking references.
