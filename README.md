# 🛡️ FFXIV Raid Overlay for Discord & OBS

A lightweight, stateless, and fully customizable Discord voice overlay designed specifically for Final Fantasy XIV raiders and streamers. 

Unlike the standard Discord StreamKit, this overlay strictly limits visibility to your 8-man party (acting as a whitelist), features native FFXIV job icons and role-based coloring, and runs completely without a backend database.

## ✨ Key Features

* **Stateless Architecture:** No database required. Your entire party configuration is compressed into a Base64 string and passed directly via the URL.
* **Strict Whitelist:** Only the 8 players defined in your URL config will appear on screen. If a 9th person joins your Discord channel, the overlay completely ignores them, keeping your stream UI clean.
* **FFXIV Native Aesthetic:** Uses specific role colors (Blue for Tanks, Green for Healers, Red for DPS) and applies native-style drop shadows and fonts when players speak.
* **Zero Server Latency:** Connects directly to the user's local Discord client (`127.0.0.1:6463`) via WebSockets for instantaneous, lag-free visual updates.
* **OBS Optimized:** Built with Nuxt 3 (SPA mode) and Tailwind CSS to be incredibly lightweight and consume minimal resources in OBS.

## 🏗️ How It Works

This application is split into three main parts:

1. **The Generator (`/config`):** A UI where the streamer assigns up to 8 Discord User IDs to specific FFXIV Jobs. The app compresses this data into a secure Base64 URL.
2. **The Overlay (`/overlay`):** The actual widget pasted into an OBS Browser Source. It decodes the URL to build the party whitelist.
3. **The Bridge (Discord RPC):** The overlay establishes a local WebSocket connection to Discord, listening to `VOICE_STATE_UPDATE` and `SPEAKING_START` to dynamically trigger Tailwind CSS classes.

## 🚀 Getting Started (Development)

Want to run this locally or contribute? You'll need [Node.js](https://nodejs.org/) installed.

### 1. Discord Setup
To interact with Discord's RPC, you need a Client ID:
* Go to the [Discord Developer Portal](https://discord.com/developers/applications).
* Create a New Application (e.g., "FFXIV Raid Overlay").
* Copy your **Client ID** and place it in your Nuxt environment variables or config.

### 2. Installation
Clone the repository and install the dependencies:
```bash
git clone [https://github.com/yourusername/ffxiv-discord-overlay.git](https://github.com/yourusername/ffxiv-discord-overlay.git)
cd ffxiv-discord-overlay
npm install
