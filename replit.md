# Minecraft AFK Bot

## Overview

This project is a Minecraft AFK (Away From Keyboard) bot built with Node.js. It connects to Minecraft servers and maintains an active presence without requiring manual player input. The bot is designed to keep players connected to servers that might have AFK kick timers, automate chat messages, and optionally navigate to specific positions.

Key features include:
- Automated server connection with configurable credentials
- Anti-AFK functionality (sneaking to prevent idle detection)
- Auto-reconnection on disconnection
- Optional chat message automation
- Position-based pathfinding
- Username rotation on connection failures
- Simple HTTP health check endpoint

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Application Structure
- **Single-file application**: Core bot logic resides in `index.js`
- **Configuration-driven**: All settings externalized to `settings.json` for easy customization without code changes

### Bot Framework
- **Mineflayer**: Uses the mineflayer library as the core Minecraft bot framework, which handles protocol communication with Minecraft servers
- **Pathfinder plugin**: Integrated mineflayer-pathfinder for navigation capabilities when position holding is enabled

### Connection Management
- **Resilient reconnection**: Implements automatic reconnection with configurable delays
- **Username rotation**: On repeated connection failures, rotates through numbered username variants to handle potential bans or rate limits
- **Error handling**: Catches and logs connection errors, implementing retry logic

### Health Check Server
- **Express server**: Runs on port 8000 to provide a simple HTTP endpoint
- **Purpose**: Allows external monitoring to verify the bot process is running (useful for platforms like Replit that need an HTTP endpoint to keep processes alive)

### Configuration Schema (settings.json)
- `bot-account`: Authentication credentials (username, password, auth type)
- `server`: Target server details (IP, port, Minecraft version)
- `position`: Optional coordinates for the bot to navigate to
- `utils`: Feature toggles for anti-afk, chat messages, auto-reconnect, and logging

## External Dependencies

### NPM Packages
| Package | Purpose |
|---------|---------|
| `mineflayer` | Core Minecraft bot library handling protocol and game logic |
| `mineflayer-pathfinder` | Navigation and movement automation |
| `express` | HTTP server for health checks and keep-alive |

### Runtime Requirements
- Node.js runtime environment
- Network access to target Minecraft server
- Port 8000 available for health check endpoint

### External Services
- Connects to Minecraft servers (specifically configured for Aternos-hosted servers)
- Supports Mojang authentication (legacy) or offline mode depending on configuration