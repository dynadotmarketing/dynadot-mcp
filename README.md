Dynadot MCP

Manage your domains from your AI assistant. Dynadot MCP is the official hosted Model Context Protocol server from Dynadot, an ICANN-accredited domain registrar.

Connect it to Claude, Cursor, Cline, VS Code, ChatGPT or any MCP client, and ask in plain language:

"Is coolstartup.com available? What about .io and .ai?"
"Point my-site.com to these nameservers."
"Add an A record for blog.my-site.com."
"Show me expired domains with 'cloud' in the name."

Server URL: https://mcp.dynadot.com/mcp
Product page: https://www.dynadot.com/domain/mcp
MCP Registry name: com.dynadot/mcp

This is a hosted server. There is nothing to download or install.

What you can do
Search: check domain availability and pricing, and get name suggestions
Register and renew: register, renew and restore domains
DNS: view and update DNS records, nameservers, forwarding and DNSSEC
Transfers: transfer domains in, check transfer status and manage auth codes
Aftermarket: browse auctions, backorders and expired closeout domains, and list your own domains for sale
Account: view your domains, orders, contacts and folders

Full tool list: https://mcp.dynadot.com/mcp/tools

Before you connect
Sign in to your Dynadot account (or create one for free).
Go to your API settings, create an API key, and turn on MCP.
Wait a few minutes for MCP access to activate.

The first time your AI app connects, it opens a Dynadot sign-in page. Sign in and approve access.

Setup
Claude Code
bash
claude mcp add --transport http dynadot https://mcp.dynadot.com/mcp
Claude (web and desktop)

Go to Settings → Connectors → Add custom connector, name it Dynadot, and paste https://mcp.dynadot.com/mcp.

Cursor

Add this to ~/.cursor/mcp.json:

json
{
  "mcpServers": {
    "dynadot": {
      "url": "https://mcp.dynadot.com/mcp"
    }
  }
}
Cline

Add this to Cline's MCP settings (cline_mcp_settings.json), then click Authenticate next to dynadot in the MCP Servers panel:

json
{
  "mcpServers": {
    "dynadot": {
      "type": "streamableHttp",
      "url": "https://mcp.dynadot.com/mcp"
    }
  }
}
VS Code (GitHub Copilot)

Add this to .vscode/mcp.json:

json
{
  "servers": {
    "dynadot": {
      "type": "http",
      "url": "https://mcp.dynadot.com/mcp"
    }
  }
}
ChatGPT
Turn on Developer mode in ChatGPT under Settings → Security and login.
Go to Plugins, click +, and name it Dynadot.
Paste https://mcp.dynadot.com/mcp as the server URL.
Complete the Dynadot sign-in when asked.
Good to know
Free to connect: turning on and using Dynadot MCP costs nothing. Paid actions like registering or renewing a domain are charged to your Dynadot account at normal pricing.
Your account only: the AI can only act on the Dynadot account that signed in.
Keep approvals on: we recommend leaving your AI app's tool approval turned on, so you confirm each paid action before it runs.
Support
Product page: https://www.dynadot.com/domain/mcp
Help center: https://www.dynadot.com/help
Questions or problems: open an issue in this repository or contact Dynadot support.
