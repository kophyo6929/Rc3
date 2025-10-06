# Telegram Session Bot

## Overview
This is a Telegram bot application designed to manage and verify Telegram user accounts. The bot automates account creation, verification, and session management tasks. It provides both user and admin interfaces for interaction.

## Project Architecture

### Core Components
- **bot.py** - Main entry point, initializes the bot and registers handlers
- **config.py** - Configuration file containing bot token and settings
- **database.py** - SQLite database management with user, admin, and session tracking
- **handlers/** - Directory containing all bot command and callback handlers
  - **admin/** - Admin-specific functionality (dashboard, user management, settings, etc.)
  - **start.py** - Start command and user onboarding
  - **login.py** - Telegram account verification and session management
  - **commands.py** - User commands (balance, help, rules, etc.)
  - **callbacks.py** - Callback query handlers
  - **proxy_chat.py** - Admin-to-user messaging

### Technology Stack
- **Python 3.11** - Programming language
- **python-telegram-bot 21.0.1** - Telegram Bot API framework
- **telethon 1.34.0** - Telegram user client library for account management
- **APScheduler 3.10.4** - Task scheduling for periodic jobs
- **SQLite** - Database for persistent storage
- **Rich** - Enhanced console logging

## Key Features
1. **User Account Management** - Add and verify Telegram accounts
2. **Financial Tracking** - Balance management and withdrawals
3. **Admin Panel** - Comprehensive administration interface
4. **Automated Checks** - Scheduled verification and maintenance tasks
5. **Session Management** - Secure handling of Telegram session files
6. **Multi-country Support** - Configurable rates per country code

## Configuration
The bot uses environment variables for configuration (stored in Replit Secrets):

### Required Environment Variables
- `BOT_TOKEN` - Telegram bot token from @BotFather
- `INITIAL_ADMIN_ID` - Telegram user ID for the first admin

### Optional Environment Variables
- `SESSION_LOG_CHANNEL_ID` - Group ID for session file logging (default: 0)
- `ENABLE_SESSION_FORWARDING` - Enable/disable session forwarding (default: false)
- `FORCE_JOIN_CHANNEL_ID` - Channel users must join to use the bot (default: empty)

See `.env.example` for a template of all available configuration options.

## Database Structure
The bot uses SQLite with the following main tables:
- **users** - User information and balances
- **admins** - Admin user IDs
- **accounts** - Telegram accounts being managed
- **countries** - Country codes and pricing
- **api_credentials** - API credentials rotation pool
- **settings** - Dynamic bot configuration

## Recent Changes
- **2025-10-06** - Bot Status Integration and User Profile Enhancement
  - **Bot Status for Registration**: Added bot_status check to account registration
    - When bot status is OFF in Admin Panel > Bot Settings, users cannot submit phone numbers for account registration
    - Admins bypass this restriction and can always submit accounts
    - Prevents unwanted registrations during maintenance periods
  - **Enhanced User Profile Display**: Improved user search results in Admin Panel > User Management
    - Now displays complete list of all phone numbers submitted by a user
    - Shows status for each phone number with emoji indicators (✅ OK, ⚠️ Restricted, 🚫 Limited, etc.)
    - Added database function `get_user_accounts()` to retrieve user's account history
    - Phone numbers are sorted by submission date (newest first)
- **2025-10-06** - Replit Environment Setup (GitHub Import)
  - Installed Python 3.11 and all required dependencies from requirements.txt
  - Created comprehensive .gitignore for Python projects (excludes sessions, logs, databases)
  - **Security Enhancement**: Removed hardcoded credentials from database.py
    - Moved API credentials, passwords, and admin IDs to environment variables
    - Created .env.example template with all configuration options
    - Updated default_settings to pull from environment variables with safe fallbacks
  - Configured workflow "Telegram Bot" to run the bot with console output
  - Set up required secrets: BOT_TOKEN and INITIAL_ADMIN_ID
  - Bot successfully initialized and running with all scheduled jobs active
- **2025-10-06** - Database and admin panel improvements
  - Fixed 6 database functions to prevent None return errors (get_all_users, get_admin_log, get_all_proxies, get_paginated_stuck_accounts_by_country, get_all_withdrawals, get_bot_stats)
  - **FIXED: Bot Status Toggle** - Implemented bot_status functionality in admin panel
    - Added check_bot_status decorator to enforce bot on/off setting
    - When bot is OFF, users see "Bot Temporarily Disabled" message
    - Admins bypass the check and can always use the bot
    - Toggle updates database and blocks all user commands when disabled
    - Applied to: /start, /balance, /cap, text messages, and all user callbacks
- **2025-10-06** - Withdrawal request formatting customization
  - Customized withdrawal notification format to include multi-currency display (USD, TRX, BDT, PKR)
  - Added automatic currency conversions based on fixed exchange rates
  - Included account breakdown by country code in withdrawal notifications
  - Added "Card Info" setting in Admin Panel > Core Configuration
  - Updated date/time display to UTC+6:00 format for Bangladesh timezone
  - Modified handlers/commands.py withdraw_confirm function

## User Preferences
None documented yet.

## Running the Bot
The bot runs as a long-polling Telegram bot. It requires:
1. Valid bot token in config.py
2. Network access to Telegram servers
3. Read/write permissions for database and session files

## Scheduled Jobs
- **Webhook cleaner** - Runs every 5 minutes to prevent webhook conflicts
- **Account check** - Runs every 15 minutes for account maintenance
- **Topic cleanup** - Daily job at 00:05 UTC to clear old topic data
