<h1 align="center">Micro - Minimalist Fitness Activity Tracker for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-0891b2?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Micro - activity tracker, calorie log, sleep tracking, fitness dashboard</i></p>

<p align="center"><img src="./assets/cover.png" alt="Micro on Windows, reference page banner" width="100%"></p>

<h2 align="center">⬇️ Click to Install</h2>

<p align="center">
  <a href="https://fernandob1985.github.io/micro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Micro

Micro is a Windows fitness app from the Micro project that logs daily activity, calorie intake, and sleep through a stripped-down interface. It keeps numbers visible without dashboards full of clutter.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 1.6 GHz | Quad-core 2.4 GHz or faster |
| RAM | 2 GB | 4 GB |
| GPU or network | DirectX 10 capable GPU | DirectX 12 capable GPU |
| Storage | 150 MB free | 500 MB free on SSD |
| Sync | Manual export only | Optional cloud sync account |

## Recipes

### Recipe 1: Log today's step count
​
Record walking activity for the current day.

1. Open Micro and click the Activity tile on the home screen.
2. Select Today in the date strip.
3. Type the step total into the Steps field and press Enter.
4. Click Save Entry to commit the record.

**Gotcha:** Editing a past day requires switching the date strip first, or the number overwrites today's entry.

### Recipe 2: Add a meal and its calories

Enter a food item with a calorie value for the day.

1. Click the Calories tile, then Add Food.
2. Type the food name in the search box and pick a match, or choose Custom.
3. Enter the portion size and calorie count.
4. Click Add to Meal and choose Breakfast, Lunch, or Dinner.

**Gotcha:** Custom foods are saved locally, so they will not appear on another Windows machine after a sync.

### Recipe 3: Record last night's sleep

Log bedtime, wake time, and sleep quality.

1. Open the Sleep tile and click Log Sleep.
2. Set the Bedtime and Wake Time fields with the time pickers.
3. Drag the Quality slider to rate the night.
4. Click Save to write the session.

**Gotcha:** Sessions crossing midnight must be entered with the wake date on the following day, or the duration reads negative.

### Recipe 4: Export a week of data to CSV

Produce a spreadsheet-ready file for a date range.

1. Go to File > Export > Activity Data.
2. Choose Last 7 Days or set a custom range.
3. Select CSV as the format and pick a folder.
4. Click Export and confirm the summary dialog.
​
**Gotcha:** CSV export includes only completed days by default. Tick Include Today to add the in-progress entry.

### Recipe 5: Set a daily calorie goal

Define a target that the dashboard tracks against.

1. Click the gear icon to open Settings.
2. Select Goals in the left panel.
3. Enter a Daily Calorie Target and an Activity Goal.
4. Click Apply, then close Settings.

**Gotcha:** Goals apply from the current day forward and do not recalculate historical progress bars.

### Recipe 6: Back up the local database

Copy the data file before a Windows reinstall or hardware change.

1. Open Settings and click Data Location.
2. Click Open Folder to reveal the database directory.
3. Close Micro fully from the system tray.
4. Copy the micro.db file to a backup drive or cloud folder.

**Gotcha:** Copying while Micro is still running can produce a locked or partially written file.

## FAQ

### Does Micro sync across multiple Windows PCs?

Sync is optional and off by default. Enable it under Settings > Sync to link an account, otherwise each machine keeps its own local database.

### Can I import data from another fitness app?

Micro imports CSV files matching its export column layout. Use File > Import > From CSV and map columns in the dialog before confirming.

### How does Micro handle a missed day?

Empty days stay empty and do not break streaks silently. The dashboard flags gaps with a gray marker, and you can backfill by selecting the date in each tile.

### Where does Micro store my data?

Everything lives in the micro.db file inside the folder shown under Settings > Data Location. Nothing leaves the machine unless sync or export is enabled.

## Notes

Micro is a product of the Micro project. Windows is a trademark of Microsoft Corporation. All other product names referenced belong to their respective owners.

<!-- m:e596207ac7 -->

