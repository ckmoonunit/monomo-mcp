# Installing MoNomo

This is a remote MCP server. There is nothing to install, build, or run, and it needs no API key.

Start with the no-sign-in address. It needs no account:

```json
{
  "mcpServers": {
    "monomo": {
      "type": "streamableHttp",
      "url": "https://api.monomoapp.com/mcp/public"
    }
  }
}
```

To check it works, call `search_resources` with `{"query": "therapist"}`, or `get_news` with no arguments.

Tools: `search_events`, `get_event`, `search_groups`, `get_group`, `search_resources`, `search_podcasts`, `get_news`. All are read-only. The public address allows 30 lookups a day per internet address.

If the user has a MoNomo account and wants member events and groups, RSVPs, or favorites, use `https://api.monomoapp.com/mcp` instead. It signs in with OAuth: the client opens the MoNomo website, the user signs in and taps Approve. Never ask the user for a password or token.

Not affiliated with The Church of Jesus Christ of Latter-day Saints.
