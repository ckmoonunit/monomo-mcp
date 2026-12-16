# MoNomo MCP server

Ex-Mormon and post-Mormon meetups, groups, resources, podcasts and news for any AI app that speaks MCP.

MoNomo is a community app for people who have left the Mormon church or are thinking about it. This repo is documentation only: the server is hosted, so there is nothing to install or run.

Not affiliated with The Church of Jesus Christ of Latter-day Saints.

## Addresses

| Address | Sign-in | What it gets |
| --- | --- | --- |
| `https://api.monomoapp.com/mcp` | OAuth (MoNomo account) | Everything below, plus member events and groups, and RSVP, join/leave and favorites when you ask |
| `https://api.monomoapp.com/mcp/public` | None | Public listings, resources, podcasts and news. 30 lookups a day per internet address |

Both are Streamable HTTP (POST only).

## Tools

No sign-in needed: `search_events`, `get_event`, `search_groups`, `get_group`, `search_resources`, `search_podcasts`, `get_news`.

Signed in, the server also offers your RSVPs, groups and favorites, and can RSVP, join or leave a group, or add or remove a favorite. Your AI app should ask you before each change.

Listed events and groups are public info MoNomo didn't organize. Each carries its source link; check the details there before you go.

## What it never touches

Journals, messages, Vent, saved articles, settings, profiles, friends lists, other members' names, who's going, or where a member meetup happens (it gets the city; the exact spot stays in the app for people going).

## Connect

Claude: add `https://api.monomoapp.com/mcp` as a custom connector. Other apps: add it wherever they take a remote MCP server by URL. The app opens the MoNomo website to sign in and approve; you never paste a password or token into the AI app.

```json
{
  "mcpServers": {
    "monomo": {
      "type": "streamableHttp",
      "url": "https://api.monomoapp.com/mcp"
    }
  }
}
```

To disconnect, open MoNomo, Settings, Account, **Connected AI apps**.

## Auth details

OAuth 2.1 with PKCE (S256), Dynamic Client Registration or a Client ID Metadata Document, tokens bound to the `/mcp` address. Access tokens last an hour; refresh tokens rotate on every use. Protected resource metadata (RFC 9728): `https://api.monomoapp.com/.well-known/oauth-protected-resource/mcp`.

## Links

- People: https://monomoapp.com/ai
- Agents: https://monomoapp.com/llms.txt
- Server card: https://api.monomoapp.com/mcp/server-card (copy in `server-card.json`)
- MCP Registry: `com.monomoapp/monomo`
- Glama: https://glama.ai/mcp/connectors/com.monomoapp/monomo
- Support: support@monomoapp.com

Run by Knight Developers LLC, Utah.

## Crisis

MoNomo isn't a crisis line. In the US, call or text 988. Elsewhere, contact your local emergency number or a local crisis line.
