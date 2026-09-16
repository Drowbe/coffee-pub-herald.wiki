# Coffee Pub Herald

**Audience:** anyone using or working on Herald.

Herald gives one Foundry user a clean, UI-free view of the table that follows the action by itself. Point OBS, a second monitor, or a TV at that user's browser and you have a broadcast feed nobody has to drive. This page is the front door; the guides below are the content.

Herald **requires [Coffee Pub Blacksmith](https://github.com/Drowbe/coffee-pub-blacksmith)**. Install and enable Blacksmith first — Herald's controls live in Blacksmith's menubar and will not appear without it.

Foundry VTT **v13 and v14**.

## For GMs and players

- **[Getting started](userguide-getting-started)** — the first five minutes: pick a camera user, log it in, see a picture.
- **[Broadcast modes](userguide-broadcast-modes)** — the nine ways the camera can follow the action, and when each one is the right pick.
- **[Settings](userguide-settings)** — every setting by its on-screen name.
- **[Stream overlay](userguide-stream-widgets)** — MVP leaderboard on Foundry's `/stream` page, captured by Coffee Pub Studio.
- **[GM guide](userguide-gm)** — running a session with a camera: the View Mode menu, the Tools menu, combat, Studio (OBS) control.
- **[Player guide](userguide-player)** — what players see, and what the camera does with their view.

## Known problems

**[Known issues](known-issues)** — what is currently broken and what to do about it.

## For developers

- **[Broadcast architecture](architecture-broadcast)** — how the feature is built and why.
- **[Stream widgets](architecture-stream-widgets)** — Blacksmith tool windows on `/stream` that Studio crops into OBS sources, default Auto-Hide chrome, and the crop contract they must keep.
- **[Blacksmith APIs](architecture-blacksmith-integration)** — which Blacksmith surfaces Herald consumes, and the contract changes every consumer needs to know.
- **[Studio (OBS) integration](architecture-studio-integration)** — the `/api/automations/*` contract with Coffee Pub Studio, why capabilities are cached with an explicit refresh, and how the recording indicator stays truthful to actual OBS state.
- **[Blacksmith sockets](architecture-blacksmith-sockets)** — socket lifetime and the absent unregister API.
- **[Performance](architecture-performance)** — memory, hot paths, and hook-context cleanup.
