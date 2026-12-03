Installing Dynadot MCP (instructions for AI agents)

Dynadot MCP is a hosted remote MCP server. Do not clone, build or run anything. Only add the server URL to the client's MCP settings.

Server URL: https://mcp.dynadot.com/mcp
Transport: Streamable HTTP
Auth: OAuth. The client opens a Dynadot sign-in page on first connection. No API key goes in the config.
Steps
Ask the user to confirm they have done this in their Dynadot account:
Signed in at https://www.dynadot.com
Created an API key and turned on MCP in API settings
Waited a few minutes for MCP access to activate
Add this entry to the client's MCP settings file. For Cline, that is cline_mcp_settings.json:
json
{
  "mcpServers": {
    "dynadot": {
      "type": "streamableHttp",
      "url": "https://mcp.dynadot.com/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}

Keep autoApprove empty. Several tools spend money from the user's Dynadot account (registrations, renewals, auction bids, purchases), so the user should approve each call.

Ask the user to authenticate: open the MCP Servers panel, find dynadot, and click Authenticate (or Connect). A browser window opens. The user signs in to Dynadot and approves access.
Verify the connection with a free, read-only call, such as check_domain on an example domain. Do not call any tool that registers, renews, bids or purchases during setup.
Troubleshooting
Connection fails right after turning on MCP: wait a few minutes and retry. Activation can take a little time.
Sign-in page does not open: remove the dynadot entry, add it again, and click Authenticate.
Tool list: https://mcp.dynadot.com/mcp/tools
