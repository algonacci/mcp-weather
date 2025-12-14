# mcp-weather
MCP server to get weather info

# Configuration

Create a `.env` file in the project root with your AccuWeather API key:

```env
ACCUWEATHER_API_KEY=your_api_key_here
```

# Usage

```json
{
  "mcpServers": {
    "weather": {
      "command": "uv",
      "args": [
        "--directory",
        "/Users/ericjulianto/Documents/GitHub/mcp-weather",
        "run",
        "python",
        "main.py"
      ]
    }
  }
}
```
