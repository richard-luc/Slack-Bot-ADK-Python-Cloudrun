# slack-bot-adk-python-cloudrun

[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/richard-luc/slack-bot-adk-python-cloudrun)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)

<img width="2172" height="724" alt="Slack Bot ADK Python Cloud Run" src="https://github.com/user-attachments/assets/506de9ca-34ac-4d96-8356-40610c559829" />

`slack-bot-adk-python-cloudrun` is a production-oriented Slack bot backend built with Python, Slack Bolt, Google Agent Development Kit (ADK), Gemini, FastAPI, and Cloud Run. It handles Slack mentions and direct messages, preserves thread context, supports multimodal files, delegates work to specialized ADK agents and tools, and can be deployed as a containerized Cloud Run service.

## Developer

Developed and maintained by [Richard](https://github.com/richard-luc).

## Overview

The bot connects Slack conversations to Gemini through ADK. Users can mention the bot in a channel or message it directly to ask questions, analyze attached files, summarize thread context, search the web, fetch URLs, generate images, or query an MCP-backed sample service.

The application is designed for cloud deployment while remaining straightforward to run locally for development and testing.

## Key Features

- Slack event handling with [Slack Bolt for Python](https://slack.dev/bolt-python).
- Gemini-powered responses through [Google Agent Development Kit](https://google.github.io/adk-docs/).
- Cloud Run-ready FastAPI service.
- Thread-aware conversation context using Slack message history.
- Direct message and channel mention support.
- Multimodal input support for text, images, PDFs, plain text files, video, and audio.
- Web search and URL fetch sub-agents using ADK `AgentTool`.
- Image generation with Gemini image models and automatic Slack thread uploads.
- MCP sample integration through `mock_service_agent` and `mcp_servers/mock_service_server.py`.
- Optional Slack workspace, user, and bot allowlists for access control.
- Slackbot reminder support for scheduled or recurring agent tasks.
- Slack-compatible Markdown formatting and response chunking for long answers.
- Deployment helper script for building and releasing to Cloud Run.

## Use Cases

### Interactive Slack Assistant

Mention the bot in a channel or direct message it to:

- Ask general questions.
- Summarize Slack thread discussions.
- Analyze images, PDFs, text files, videos, or audio clips.
- Search the web or fetch a specific URL.
- Generate and upload images into a Slack thread.
- Query the MCP sample user directory.

### Scheduled Slack Automations

The bot can be invoked by allowlisted bot users such as Slackbot. This makes it possible to run recurring tasks with ordinary Slack reminders:

```text
/remind #ops "@YourBot Summarize the open incidents and post the highlights" every weekday at 9:00
```

When Slackbot posts the reminder, the bot receives the mention and runs the agent workflow. This pattern can support daily digests, standup prompts, recurring lookups, lightweight monitoring summaries, and other scheduled Slack workflows.

## Project Structure

```text
app/
  main.py                     # FastAPI app, Slack Bolt handlers, access control, agent wiring
  agents/
    comedian.py               # Example conversational sub-agent
    web_search_agent.py       # Web search and URL fetch agents
    mock_service_agent.py     # MCP-backed user directory sub-agent
  tools/
    generate_image.py         # Gemini image generation tool
    get_current_datetime.py   # Date/time utility tool
  skills/
    greeting-skill/           # File-based ADK greeting skill
    datetime-skill/           # File-based ADK datetime skill
mcp_servers/
  mock_service_server.py      # FastMCP server wrapping the JSONPlaceholder mock API
scripts/
  deploy.sh                   # Cloud Run deployment helper
Dockerfile                    # Container definition
requirements.txt              # Python dependencies
llms.txt                      # ADK documentation summary for LLM reference
llms-full.txt                 # Extended ADK documentation corpus
```

## Requirements

- Python 3.14
- Slack workspace admin access
- Google Cloud project with Cloud Run, Cloud Build, Artifact Registry, and Vertex AI access
- [Google Cloud SDK](https://cloud.google.com/sdk) authenticated locally
- Slack app credentials:
  - `SLACK_BOT_TOKEN`
  - `SLACK_SIGNING_SECRET`

## Local Development

1. Create and activate a virtual environment:

   ```bash
   python -m venv venv
   source venv/bin/activate
   ```

   On Windows PowerShell:

   ```powershell
   python -m venv venv
   .\venv\Scripts\Activate.ps1
   ```

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Configure environment variables:

   ```bash
   cp .env.example .env
   ```

   Edit `.env` with your Slack and Google Cloud values.

4. Run the local server:

   ```bash
   uvicorn app.main:fastapi_app --host 0.0.0.0 --port 8080 --reload
   ```

5. Expose the Slack event endpoint during development with a tunneling tool such as ngrok:

   ```text
   http://localhost:8080/slack/events
   ```

## ADK Web Development UI

ADK includes a local web UI for testing and inspecting agent behavior:

```bash
gcloud auth application-default login
adk web
```

Open the local URL shown by ADK, usually `http://127.0.0.1:8000`.

## Slack App Configuration

1. Create a Slack app at <https://api.slack.com/apps>.
2. Under **OAuth & Permissions**, add these bot token scopes:
   - `app_mentions:read`
   - `chat:write`
   - `channels:history`
   - `groups:history`
   - `im:history`
   - `mpim:history`
   - `files:read`
   - `files:write`
   - `reactions:write`
   - `users:read`
3. Install the app to your workspace and copy the bot token and signing secret into `.env`.
4. Enable **Event Subscriptions**.
5. Set the Request URL to:

   ```text
   https://<your-cloud-run-service-url>/slack/events
   ```

6. Subscribe to bot events:
   - `app_mention`
   - `message.im`
7. Invite the bot to any channels where it should respond.

## Environment Variables

| Variable | Required | Purpose |
| --- | --- | --- |
| `SLACK_BOT_TOKEN` | Yes | Slack Bot User OAuth token. |
| `SLACK_SIGNING_SECRET` | Yes | Verifies Slack request signatures. |
| `GOOGLE_GENAI_USE_VERTEXAI` | Yes | Routes ADK/GenAI SDK calls through Vertex AI when set to `TRUE`. |
| `GOOGLE_CLOUD_PROJECT` | Yes | Google Cloud project ID. |
| `GOOGLE_CLOUD_LOCATION` | Yes | Vertex AI location, commonly `global` for Gemini models. |
| `CLOUD_RUN_LOCATION` | No | Cloud Run deployment region used by `scripts/deploy.sh`. |
| `MODEL_NAME` | No | Gemini model used by the root agent and sub-agents. |
| `IMAGE_MODEL_NAME` | No | Default model for image generation. |
| `ALLOWED_SLACK_WORKSPACE` | No | Restricts requests to one Slack team ID. |
| `ALLOWED_SLACK_USERS` | No | Comma-separated human user IDs allowed to invoke the bot. |
| `ALLOWED_SLACK_BOTS` | No | Comma-separated bot user IDs allowed to invoke the bot. |
| `ACCESS_DENIED_MESSAGE` | No | Custom reply for disallowed human users. |
| `REACTION_PROCESSING` | No | Emoji reaction added while processing. |
| `REACTION_COMPLETED` | No | Emoji reaction added after completion. |

## Access Control

Access control is optional but useful for production Slack workspaces.

| Variable | Empty behavior | When set |
| --- | --- | --- |
| `ALLOWED_SLACK_WORKSPACE` | Allows all workspaces. | Only accepts events from the configured Slack team ID. |
| `ALLOWED_SLACK_USERS` | Allows all human users. | Only listed human users can invoke the bot. |
| `ALLOWED_SLACK_BOTS` | Ignores bot messages. | Only listed bot user IDs can invoke the bot. |

Human users who are denied access receive a permission message in-thread. Bot users that are not allowlisted are ignored silently to prevent reply loops and channel noise.

To allow Slack reminders to invoke the bot, include Slackbot's user ID:

```text
ALLOWED_SLACK_BOTS="USLACKBOT"
```

## MCP Integration Sample

`mock_service_agent` demonstrates how to connect an ADK agent to an external service through the [Model Context Protocol](https://modelcontextprotocol.io/).

- `mcp_servers/mock_service_server.py` starts as a stdio subprocess through ADK's `McpToolset`.
- The sample exposes read-only `list_users` and `get_user(user_id)` tools.
- The tools are backed by the public [JSONPlaceholder](https://jsonplaceholder.typicode.com/) mock API.

To adapt this sample for a real backend, replace `MOCK_API_BASE_URL` and update the tool implementations with the required authentication, schemas, and service operations.

## Deploy to Cloud Run

Before deployment, make sure `.env` includes the required Slack and Google Cloud values.

Enable Cloud Build once per project:

```bash
gcloud services enable cloudbuild.googleapis.com
```

Deploy the service:

```bash
./scripts/deploy.sh
```

The deployment script:

1. Loads environment variables from `.env` when present.
2. Ensures required Google Cloud APIs are enabled.
3. Creates the Artifact Registry repository when needed.
4. Builds the container image with Cloud Build.
5. Deploys the image to Cloud Run.
6. Applies the required runtime environment variables.

After deployment, update the Slack app's event subscription URL to the deployed Cloud Run `/slack/events` endpoint.

## Repository

- Repository name: `slack-bot-adk-python-cloudrun`
- Developer: [Richard](https://github.com/richard-luc)
- GitHub profile: <https://github.com/richard-luc>


## License

This project is released under the MIT License. See [LICENSE](LICENSE) for details.
