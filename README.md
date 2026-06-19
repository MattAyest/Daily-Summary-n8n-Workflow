# Automated AI Briefing Aggregator

An n8n workflow that aggregates public news feeds and private schedule data, processes them through dual LLM pipelines (cloud and local), and delivers a unified briefing to Mattermost.

## Architecture

The workflow operates on a scheduled trigger and splits into two parallel processing paths to ensure private data remains on-premises.

### Public Intelligence Pipeline
* **Sources:** RSS feeds from BBC News, NPR, France 24, Reuters, Ars Technica, and DW.
* **Processing:** Data is merged, tidied via JavaScript, and processed by Google's Gemini Chat Model for summarization and formatting.

### Private Intelligence Pipeline
* **Sources:** Google Calendar events and Gmail messages. HTTP requests are used to spool up/verify the local host environment prior to processing.
* **Processing:** Data is formatted via JavaScript and sent to a local Ollama model (PrivateAI) to ensure sensitive information does not leave the local network.

### Delivery
Outputs from both the Gemini and Ollama models are merged into a single payload and posted to a local Mattermost channel.

## Prerequisites

* [n8n](https://n8n.io/) instance
* Mattermost server
* Local Ollama instance with an active model
* Google Gemini API credentials
* Google Workspace (Gmail/Calendar) API credentials

## Installation

1.  Import the `workflow.json` file into your n8n instance.
2.  Configure the following credentials in n8n:
    * Google Gemini API
    * Google OAuth2 (for Gmail and Calendar)
    * Mattermost API/Webhook
3.  Update the HTTP Request nodes in the private pipeline with the correct IP address or hostname for your local server/Ollama instance.
4.  Activate the workflow.
