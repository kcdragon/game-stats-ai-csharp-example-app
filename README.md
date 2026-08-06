# Game Stats AI C# example app

A minimal ASP.NET Core backend that sends achievement events to the [Game Stats AI](https://gamestats.ai) API. It accompanies the tutorial [How to track achievements from a C# backend](https://gamestats.ai/blog/track-achievements-from-a-csharp-backend).

The app exposes one endpoint. When a player unlocks an achievement, POST to it and the app forwards an [achievement event](https://gamestats.ai/api-docs#tag/achievements/POST/api/v1/accounts/{account_id}/achievement_events) to Game Stats AI with a typed `HttpClient`.

## Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- A Game Stats AI account with a server API token from [gamestats.ai/api_tokens](https://gamestats.ai/api_tokens)

## Setup

Put your account id in `appsettings.json`:

```json
"GameStats": {
  "BaseUrl": "https://gamestats.ai",
  "AccountId": "YOUR_ACCOUNT_ID"
}
```

Store your server token with user secrets so it stays out of the repository:

```sh
dotnet user-secrets set "GameStats:Token" "server_your_token_here"
```

In production, set it as the `GameStats__Token` environment variable instead.

## Run

```sh
dotnet run
```

Then unlock an achievement for a player:

```sh
curl -i http://localhost:5025/players/player_a7f3c2/achievements \
  -H "Content-Type: application/json" \
  -d '{"achievementName": "Defeated the Boss", "versionName": "1.0.0"}'
```

A `202 Accepted` response means Game Stats AI accepted the event. Achievements, players, and versions are created on first use, and resending the same unlock for the same player has no effect.
