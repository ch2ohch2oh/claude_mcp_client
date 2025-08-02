# Claude MCP Client Demo

## How it works?

The MCP client connects to the MCP server to discover available tools, and make it 
available to Claude (the brain of the AI agent). When Claude asks for a tool, the
client will send the request to the server, and the server will execute the tool and
return the result to the client. The client will then send the result back to Claude.

Claude does not offer free API keys :(
  
```txt
PS C:\Users\Dazhi Wang\mcp\mcp_client\mcp-client> uv run client.py ..\..\claude_weather_mcp\weather.py

Connected to server with tools: ['get_alerts', 'get_forecast']

MCP Client Started!
Type your queries or 'quit' to exit.

Query: what is the weather in jersey city

Error: Error code: 400 - {'type': 'error', 'error': {'type': 'invalid_request_error', 'message': 'Your credit balance is too low to access the Anthropic API. Please go to Plans & Billing to upgrade or purchase credits.'}}

Query:
```
