# AI MCP

AI MCP lets a compatible external client discover and call registered AI
Tools through a configured server.

Enable AI MCP and [[AI Tools|AI-Tools]]. Open **MCP**
(`admin/config/services/mcp`) with `administer ai mcp` or
`administer site configuration`. Add a server, select a dedicated account
with the permissions its tools need, and restrict the server to the tools
the client needs.

Save and copy the endpoint and one-time bearer token into the client.
**Allow write tools** is off by default. Enabling it lets authorized write
tools run immediately on client request. If a tool is missing, check the
server’s restrictions and the tool’s module. If a token is lost, generate
a replacement in the server settings.

[Return to AI](Home)
