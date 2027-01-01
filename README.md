# Ferry Phone MCP server
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-darshanbathija-ferry-mcp-3e10e0aa/badge.svg)](https://www.tensorblock.co/mcp/servers/github-darshanbathija-ferry-mcp-3e10e0aa)


Give your AI agent a real US or Canadian phone number. [Ferry](https://ferryphone.com/for-agents) is a remote MCP server: your agent can find a number, send texts, ring your phone to start a call, and search what was said.

There is nothing to install. This repo holds the connection details, not Ferry's source code.

**Server address:** `https://api.ferryphone.com/mcp` (streamable HTTP, sign in with OAuth)

## Connect

**Claude:** open Customize, then Connectors. Choose Add custom connector and paste the address.

**Claude Code:**

```
claude mcp add --transport http ferry https://api.ferryphone.com/mcp
```

Then type `/mcp` to sign in.

**Other apps that support remote MCP servers:**

```json
{
  "mcpServers": {
    "ferry": { "url": "https://api.ferryphone.com/mcp" }
  }
}
```

Ferry opens in your browser. Sign in and press Allow. Then try: "Find me a 415 number on Ferry."

## Tools

| Tool | What it does | Changes something? |
| --- | --- | --- |
| `get_account` | Your numbers, each number's credit left this month, your balance and limits | No |
| `get_pricing` | The current pay-as-you-go prices | No |
| `search_available_numbers` | Find a US or Canadian number by area code, city or digits | No |
| `buy_number` | Ask to buy a number | Yes: after you approve, or by itself inside a budget you set |
| `get_request` | See if you approved a request | No |
| `get_funds_link` | The page where you add funds | No |
| `get_usage` | Charges on your balance | No |
| `update_number` | Change the name, voicemail greeting or call forwarding | Yes. Forwarding to someone else's phone needs your OK |
| `release_number` | Ask to give a number up for good | Yes, after you approve |
| `send_text` | Send a text | Yes. A US number needs a free registration before it can text US mobiles |
| `list_texts` | Read texts | No |
| `start_call` | Ring your US, Canadian or UK mobile, then connect you to someone | Yes |
| `list_recent_calls` | Your latest calls | No |
| `search_calls` | Search what was said on calls | No |
| `get_call_summary` | The notes from one call | No |
| `get_transcript` | One call, written out | No |

## Prices

Pay as you go, in US dollars, before tax. No subscription.

- A number: $5 a month, with $3 of calls and texts included each month
- Calls to or from the US and Canada: $0.04 a minute. To the UK: $0.16
- Connect calls (Ferry rings you, then them): $0.08 a minute
- Texts: $0.04 a part to send, $0.02 to get

Live prices: https://api.ferryphone.com/v1/agents/pricing

## What it doesn't do

- **No AI voice.** You do the talking. Ferry rings your phone first.
- **No promise on sign-up codes.** These are internet numbers, and some services turn them down.
- **No 911** or other emergency calls.
- **No mass texting or cold calls.** It's against our rules.

You approve each number your agent asks to buy, unless you set a monthly budget. Agents never see your card.

## Links

- [Ferry for agents](https://ferryphone.com/for-agents): full guide and prices
- [llms.txt](https://ferryphone.com/llms.txt): plain-text facts for agents
- Official MCP registry name: `com.ferryphone/ferry`
- Help: support@ferryphone.com

Made by Montauk Analytics Inc.
