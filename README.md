# Afterimage – Achievement Tracker

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0f766e?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-0369a1?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a> <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-dc2626?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-ea580c?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-1d4ed8?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a>
</div>

---

## Overview

**Afterimage – Achievement Tracker** is a lightweight, extensible, and highly configurable tool designed to help developers, gamers, and productivity enthusiasts keep a detailed record of their in‑app or in‑game achievements. The repository provides a clean, modular codebase that can be integrated into a wide variety of projects, from Unity‑based games to web applications built with Node.js, Python, or Java.

At its core, Afterimage offers a unified data model for representing achievements, a persistent storage layer that works with SQLite, JSON files, or cloud‑based databases, and a set of APIs that simplify querying, updating, and visualising progress. The library is deliberately framework‑agnostic, allowing you to adopt only the components you need while keeping the rest of your codebase untouched.

The project follows modern software‑engineering best practices: unit‑tested modules, continuous‑integration pipelines, comprehensive documentation, and a strict linting configuration that enforces a consistent coding style. Whether you are building a solo indie title, a large‑scale enterprise platform, or a personal habit‑tracking app, Afterimage supplies the scaffolding necessary to turn raw milestone data into meaningful, shareable achievement records.

---

## Key Features

- **Unified Achievement Model** – A flexible schema that supports static milestones, dynamic challenges, hidden unlocks, and tiered reward systems.
- **Pluggable Persistence** – Out‑of‑the‑box adapters for SQLite, JSON files, PostgreSQL, and a simple in‑memory store for rapid prototyping.
- **Event‑Driven API** – Publish/subscribe mechanisms enable real‑time notifications when an achievement is earned, updated, or revoked.
- **Rich Metadata** – Store custom fields such as icons, descriptions, difficulty ratings, and localisation strings without modifying core logic.
- **Progression Chains** – Define prerequisite relationships so that achievements can be unlocked in a specific order or based on cumulative criteria.
- **Leaderboard Integration** – Built‑in utilities for aggregating scores across users and generating sorted leaderboards.
- **Export & Import** – Seamless JSON and CSV export/import for backup, migration, or community sharing of achievement data.
- **Extensible Hook System** – Register custom callbacks (e.g., awarding in‑game currency, sending emails, or triggering animations) that fire on achievement state changes.
- **Thread‑Safe Operations** – Concurrency‑aware data handling ensures reliability in multi‑threaded environments such as game servers or web back‑ends.
- **Comprehensive Test Suite** – Over 200 unit and integration tests guarantee stability across supported platforms.
- **Detailed Documentation** – Auto‑generated API reference, usage guides, and configuration examples to accelerate onboarding.

---

## Configuration

Afterimage is driven by a single configuration file (`afterimage.config.json`) that lives at the root of your project. The file is parsed at startup and merged with default values, allowing you to override only the sections you need. Below is a representative example with inline explanations.

```json
{
 "storage": {
    "engine": "sqlite",               // Options: "sqlite", "json", "postgres", "memory"
    "options": {
      "filename": "./data/achievements.db",
      "connectionString": "",        // Required only for "postgres"
      "jsonPath": "./data/achievements.json"
    }
 },

 "achievementSchema": {
    "defaultIcon": "assets/icons/default.png",
    "defaultDifficulty": "medium",
    "allowHidden": true,
    "maxTitleLength": 80
 },

 "eventBus": {
    "enabled": true,
    "provider": "node",              // Options: "node", "redis", "custom"
    "redisConfig": {
      "host": "127.0.0.1",
      "port": 6379
    }
 },

 "leaderboard": {
    "enabled": true,
    "maxEntries": 100,
    "sortBy": "score"                // Options: "score", "dateEarned"
 },

 "hooks": {
    "onEarn": "./hooks/onEarn.js",
    "onRevoke": "./hooks/onRevoke.js"
 },

 "logging": {
    "level": "info",                 // Options: "error", "warn", "info", "debug"
    "output": "console"              // Options: "console", "file"
 }
}
```

### Important Configuration Keys

| Section | Key | Description | Typical Values |
|---------|-----|-------------|----------------|
| `storage.engine` | – | Determines which persistence backend is used. | `sqlite`, `json`, `postgres`, `memory` |
| `storage.options.filename` | – | Path to the SQLite file when using the SQLite engine. | `./data/achievements.db` |
| `achievementSchema.defaultIcon` | – | Fallback icon path for achievements that do not specify one. | `assets/icons/default.png` |
| `eventBus.enabled` | – | Turns the event system on or off. | `true` / `false` |
| `leaderboard.enabled` | – | Enables leaderboard generation. | `true` / `false` |
| `hooks.onEarn` | – | Relative path to a JavaScript module that exports a function executed when an achievement is earned. | `./hooks/onEarn.js` |
| `logging.level` | – | Controls verbosity of internal logs. | `info`, `debug`, etc. |

You can also provide environment‑specific overrides by creating files such as `afterimage.config.development.json` or `afterimage.config.production.json`. The runtime will automatically merge these with the base configuration based on the `NODE_ENV` variable.

---

## Usage Steps

Below is a step‑by‑step guide that demonstrates how to integrate Afterimage into a generic JavaScript/TypeScript project. The same concepts apply to other languages; refer to the language‑specific sub‑folders for concrete examples.

### 1. Install the Package

```bash
npm install afterimage-achievement-tracker
```

*If you are using Python, run `pip install afterimage-tracker` instead.*

### 2. Initialise the Engine

Create a bootstrap file (e.g., `src/achievementEngine.ts`).

```ts
import { AchievementEngine } from 'afterimage-achievement-tracker';
import path from 'path';

// Load configuration – the library will automatically locate afterimage.config.json
const configPath = path.resolve(__dirname, '../../afterimage.config.json');
const engine = new AchievementEngine(configPath);

// Optionally, register custom hooks
engine.registerHook('onEarn', async (userId, achievement) => {
 console.log(`User ${userId} just earned "${achievement.title}"!`);
 // Insert additional side‑effects here (e.g., grant in‑app currency)
});
```

### 3. Define Achievements

Create a JSON file (`assets/achievements.json`) that lists all achievement definitions.

```json
[
 {
    "id": "first_login",
    "title": "Welcome Aboard",
    "description": "Log in for the first time.",
    "icon": "assets/icons/login.png",
    "points": 10,
    "hidden": false,
    "criteria": {
      "type": "event",
      "eventName": "userLogin",
      "count": 1
    }
 },
 {
    "id": "marathon_runner",
    "title": "Marathon Runner",
    "description": "Accumulate 42 km of in‑game travel.",
    "icon": "assets/icons/marathon.png",
    "points": 50,
    "hidden": true,
    "prerequisites": ["first_login"],
    "criteria": {
      "type": "stat",
      "statName": "distanceTravelled",
      "threshold": 42000
    }
 }
]
```

Load the definitions at startup:

```ts
await engine.loadDefinitions('assets/achievements.json');
```

### 4. Hook Into Your Application Events

Whenever a relevant event occurs in your application, forward it to the engine so that it can evaluate criteria.

```ts
// Example: a user completes a level
app.post('/level/complete', async (req, res) => {
 const { userId, levelId, timeTaken } = req.body;

 // Record a generic "levelCompleted" event
 await engine.recordEvent(userId, 'levelCompleted', { levelId, timeTaken });

 // Optionally, update a custom statistic
 await engine.incrementStat(userId, 'levelsCompleted', 1);

 res.json({ success: true });
});
```

### 5. Query Achievement Status

You can retrieve a user’s current achievements, earned or pending, through the provided API.

```ts
const earned = await engine.getEarnedAchievements(userId);
const pending = await engine.getPendingAchievements(userId);

console.log('Earned:', earned.map(a => a.title));
console.log('Pending:', pending.map(a => a.title));
```

### 6. Generate Leaderboards

If the leaderboard feature is enabled, generate a sorted list with a single call.

```ts
const topPlayers = await engine.getLeaderboard({ limit: 10 });
topPlayers.forEach((entry, idx) => {
 console.log(`${idx + 1}. ${entry.userName} – ${entry.score} pts`);
});
```

### 7. Export / Import Data

For backups or community sharing, export the entire achievement state to JSON.

```ts
// Export
const exportBlob = await engine.exportData('json');
await writeFile('backup/achievements-export.json', exportBlob);

// Import (replace current state)
const importBlob = await readFile('backup/achievements-export.json');
await engine.importData(importBlob, 'json');
```

### 8. Graceful Shutdown

When your application stops, ensure the engine flushes pending writes and closes connections.

```ts
process.on('SIGINT', async () => {
 await engine.shutdown();
 process.exit(0);
});
```

---