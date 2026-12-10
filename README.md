# 🤖 MCP Project: Weather & Slack Tools with FastMCP

A hands-on project that shows how the **Model Context Protocol (MCP)** works, with a **server** and a **client** that talk to each other over HTTP.

- The **MCP Server** (built with [FastMCP](https://gofastmcp.com/)) exposes three tools: get the weather for a city, send a Slack message, and read recent Slack messages.
- The **MCP Client** is a **Streamlit** web app that calls those tools through a simple tabbed interface.

---

## ✨ Features

- 🌤️ **Weather lookup**: get the temperature and conditions for a city (sample data)
- 💬 **Send Slack messages**: post a message to a Slack channel from the web UI
- 📖 **Read Slack messages**: fetch the most recent messages from a channel (1–100)
- 🔌 **Generic MCP tool caller**: one reusable `call_mcp_tool()` function on the client calls any tool on the server
- 🌐 **HTTP transport**: the server runs at `http://localhost:8081/mcp`

---

## 🏗️ Architecture

```
┌──────────────────────┐         HTTP (MCP)          ┌──────────────────────┐        ┌─────────────┐
│   MCP Client App     │  ───────────────────────►   │   MCP Server App     │ ─────► │  Slack API  │
│   (Streamlit UI)     │   localhost:8081/mcp        │   (FastMCP)          │        └─────────────┘
│                      │  ◄───────────────────────   │                      │
│  🌤️ Weather          │                             │  get_weather         │ ─────► weather_service.py
│  💬 Send Slack       │                             │  send_message        │        (sample data)
│  📖 Read Slack       │                             │  read_messages       │
└──────────────────────┘                             └──────────────────────┘
```

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| [Python](https://www.python.org/) | Programming language |
| [FastMCP](https://gofastmcp.com/) | Building the MCP server and client |
| [Streamlit](https://streamlit.io/) | Client web interface |
| [Slack SDK](https://slack.dev/python-slack-sdk/) | Sending and reading Slack messages |
| [python-dotenv](https://pypi.org/project/python-dotenv/) | Loading secrets from `.env` |

---

## 📁 Project Structure

```
MCP-Project/
├── MCP-Server-App/
│   ├── main.py              # FastMCP server with the 3 tools
│   ├── weather_service.py   # Sample weather data
│   ├── demo.py              # Standalone script to test the Slack connection
│   ├── requirements.txt     # Server dependencies
│   └── .env                 # Slack credentials (create this yourself, never commit it!)
│
└── MCP-Client-App/
    ├── app.py               # Streamlit UI
    ├── mcp_client.py        # Functions that call the MCP server tools
    └── requirements.txt     # Client dependencies
```

---

## 🧰 MCP Tools

| Tool | Arguments | Description |
|------|-----------|-------------|
| `get_weather` | `city: str` | Returns the temperature and condition for a city |
| `send_message` | `message: str` | Posts a message to the configured Slack channel |
| `read_messages` | `limit: int = 10` | Returns the most recent messages from the Slack channel |

---

## 🔑 Slack Setup

1. Go to [api.slack.com/apps](https://api.slack.com/apps) and click **Create New App** → **From scratch**.
2. Under **OAuth & Permissions**, add these **Bot Token Scopes**:
   - `chat:write`: send messages
   - `channels:history`: read messages in public channels
   - `groups:history`: read messages in private channels (only if you need it)
3. Click **Install to Workspace** and copy the **Bot User OAuth Token** (it starts with `xoxb-`).
4. In Slack, open your channel and invite the bot:
   ```
   /invite @your-bot-name
   ```
5. Get the **Channel ID**: open the channel details and copy the ID at the bottom (it starts with `C`).

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/MCP-Project.git
cd MCP-Project
```

### 2. Set up and run the MCP Server

```bash
cd MCP-Server-App

python -m venv venv
# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate

pip install -r requirements.txt
```

Create a `.env` file inside `MCP-Server-App/`:

```env
SLACK_BOT_TOKEN=xoxb-your-slack-bot-token
SLACK_CHANNEL_ID=your-channel-id
```

*(Optional)* Test your Slack connection first. This posts a test message and prints the recent channel history:

```bash
python demo.py
```

Start the server:

```bash
python main.py
```

The server runs at **http://localhost:8081/mcp**.

### 3. Set up and run the MCP Client

Open a **new terminal** (keep the server running):

```bash
cd MCP-Client-App

python -m venv venv
# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate

pip install -r requirements.txt
streamlit run app.py
```

The client opens in your browser at **http://localhost:8501**.

---

## 💡 Usage

| Tab | What to do |
|-----|------------|
| 🌤️ **Weather** | Enter a city (`Hyderabad`, `Delhi`, or `Mumbai`) and click **Get Weather** |
| 💬 **Send Slack** | Type a message and click **Send Message**. It appears in your Slack channel |
| 📖 **Read Slack** | Pick how many messages to load and click **Read Messages** |

> ℹ️ The weather data is **sample data** stored in `weather_service.py`, and city names are **case-sensitive**. Add more cities there, or replace it with a real weather API.

---

## 🔒 Security

- **Never commit your `.env` file.** It contains your Slack bot token.
- Add a `.gitignore` to the project root:
  ```gitignore
  .env
  venv/
  __pycache__/
  .idea/
  ```
- If a token is ever exposed, **revoke it right away** in your Slack app settings and generate a new one.

---

## 🔮 Ideas for Improvement

- Connect `get_weather` to a real weather API (for example, OpenWeatherMap)
- Make city lookup case-insensitive
- Return a confirmation from `send_message` so the UI can show success or failure
- Connect an LLM (Claude, Gemini, etc.) to the MCP server so it can decide which tool to call
- Add error handling in the client when the server isn't running

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to fork the repo and open a pull request.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

⭐ If this project helped you learn MCP, give it a star!
