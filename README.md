# ships-tracker
A Ships Tracker

## Description
A Slack Bot which fetches projects from a base url and verifies the user is channel manager before sending the projects to channel.

## Features

1. This can be called using both slash command and app mention.
2. Sends notifications to the same channel where it is called.
3. Can be switched between socket mode and HTTP URLs usage.
4. Fetches projects directly from API on each call to provide accurate reponses.
5. Checks if user is channel manager to avoid abuse.

> App currently only supports public channels due to not been able to verify channel manager for private channels. Also the bot should be invited to the channel before usage.

## Setup

1. Create a New App on [Slack API Dashboard](https://api.slack.com/apps).

2. Under `OAuth & Permissions`, provide `commands` and `chat:write` Bot Token Scopes.

3. Under `Slash Commands`, create a new command and ensure `Escape channels, users, and links sent to your app` is checked.

4. Install the app from `Install App`

5. Clone the repo

6. **Change `.env.example` to `.env` with the following keys-**
    * Bot User OAuth Token which can be obtained from `OAuth & Permissions`
    * App-Level Tokens which can be obtained from `Basic Information`
    * Signing Secret(For using HTTP URLs)
    * Base URL for programs and projects
    * Base URL for checking channel manager

7. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

## Usage

The bot can be used in 2 ways-
1. Socket Mode- If App token is set in .env then it automatically defaults to socket mode.
2. HTTP URLs- If App token is not filled and signing secret is filled.

### Running the Application

Once setup is verified, `main.py` can be run to start the discord bot.
