# Slack Inbox Push Application

This application manages Slack inbox checking and project notifications.

## Features

- Checks Slack DMs for project instructions
- Manages project tasking
- Integrates with NotebookLM for research and documentation
- Provides deployment and reporting capabilities

## Project Structure

- `/cron/slack-last-seen.txt` - Tracks last message timestamp for Slack inbox
- `/tasking.json` - Active task management system
- Notebooks - Project-specific research and documentation in NotebookLM

## Setup

1. Configure Slack bot token
2. Set up cron jobs for periodic inbox checks
3. Configure NotebookLM MCP server for research capabilities

## Deployment

The application can be deployed to test VM:
```bash
cd /home/hal/.openclaw/workspace/workplace/<slug>
npm install && npm test
```

For production deployment, see project documentation.

## API Integration

- Slack API for messaging
- NotebookLM API for research artifacts
- GitLab for version control (main repository)
- Play VM for testing and staging

## License

Internal USMLabs project