# 🤖 n8n AI Automation Workflows

A collection of AI-powered automation workflows built with **n8n**, integrating Large Language Models (LLMs), Telegram bots, external APIs, and data sources to create practical automation solutions.

The goal of this repository is to demonstrate practical applications of AI agents and workflow automation.

---

## 🚀 Projects

### 1. Telegram AI Assistant

An AI-powered Telegram assistant built with n8n and Ollama.

**Features:**
- Telegram bot integration.
- AI-powered conversations using Ollama.
- Qwen model integration.
- Conversation memory using Simple Memory.
- Google Sheets integration as an AI tool.
- Automated responses through Telegram.

**Technologies:**
- n8n
- Ollama
- Qwen
- Telegram Bot API
- Google Sheets

### 2. Cryptocurrency Market AI Agent

An AI agent designed to retrieve and analyze cryptocurrency market information through external APIs.

**Features:**
- Telegram-based user interaction.
- AI agent powered by Ollama.
- Cryptocurrency market data retrieval.
- CoinGecko API integration.
- Nobitex API integration.
- Retrieval of cryptocurrency prices and 24-hour market changes.

**Technologies:**
- n8n
- Ollama
- Qwen
- Telegram Bot API
- CoinGecko API
- Nobitex API

---

## 🏗️ Workflow Architecture

The general architecture of these projects follows this structure:

```text
User
  |
  v
Telegram Bot
  |
  v
n8n Workflow
  |
  v
AI Agent (Ollama + Qwen)
  |
  +------ Simple Memory
  |
  +------ External APIs
  |
  +------ Google Sheets
  |
  v
Telegram Response
```

---

## 🛠️ Requirements

To run these workflows, you may need:

- n8n
- Ollama
- A compatible Qwen model
- Telegram Bot API credentials
- Google Sheets credentials (for the AI Assistant)
- API access where required

---

## ⚙️ Installation & Usage

1. Install and launch n8n.
2. Install Ollama and download the required model.
3. Import the desired JSON workflow into n8n.
4. Configure the required credentials and API connections.
5. Review the workflow settings.
6. Activate the workflow and test it.

**Note:** Each workflow requires its own configuration. API credentials and service connections must be configured in your n8n instance before execution.

---

## 🔐 Security

- Never upload API keys, access tokens, passwords, or private credentials.
- Configure credentials through n8n's credential management system.
- Review workflow configuration before importing or running it.
- Replace any personal identifiers or private resource references before sharing.

---

## 🎯 Project Objectives

These projects explore practical applications of:

- AI Agent development
- Workflow automation
- LLM integration
- API integration
- Conversational AI
- Data retrieval and processing
- Connecting AI models to external services

---

## 👨‍💻 Developer

**Ehsan Salim**

Computer Engineering Student | Python & AI Enthusiast

Interested in Artificial Intelligence, Machine Learning, Large Language Models, and Intelligent Automation.

GitHub: [@salimahsan87-cmd](https://github.com/salimahsan87-cmd)

---

*Built with curiosity, experimentation, and a focus on practical AI applications.*
