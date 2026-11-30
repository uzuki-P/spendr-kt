# Screenshots

Public screenshots in `docs/screenshots/demo/` are captured using the app's
built-in mock data (`Settings -> Debug -> Seed debug data`, implemented in
`DebugSeeder.kt`) in light theme with the default color seed.

## Public screenshots (`demo/`)

| File | Screen |
| --- | --- |
| `home.png` | Home dashboard with spending pace chart and recent transactions |
| `transactions.png` | Monthly transactions list with search and day grouping |
| `reports.png` | Reports with daily trend chart and category breakdown |
| `add-spending.png` | Add Spending entry form and numeric keypad |

## Refreshing screenshots

1. Install a debug build (`./gradlew :app:installDevDebug` or `:app:installMainAppDebug`).
2. Seed mock data via **Settings -> Debug -> Seed debug data**.
3. Capture each screen into `docs/screenshots/demo/<screen>.png`.
