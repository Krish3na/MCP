# Weather Assistant

This project demonstrates a single-server Model Context Protocol (MCP) architecture. It separates the agent's reasoning capabilities from its technical skills, creating a modular and secure system.

The application consists of two main components:
1. Weather Server: Acts as the tool provider. It connects to the OpenWeatherMap API to fetch live data, defines prompts for complex workflows like city comparisons, and exposes resources such as delivery logs for context-aware tasks.
2. MCP Client: Acts as the agent's brain. Built with LangGraph and LangChain, it intelligently interprets user queries and orchestrates the server's tools to provide helpful responses.

Key features include:
- Real-time weather fetching for any city.
- Comparative weather analysis using server-defined prompts.
- Context-aware processing using file resources.

## System Architecture
![Single-server MCP architecture](Architecture.png)

## Workflows

### Prompt Workflow
![The prompts workflow in single-server MCP application](PromptWorkflow.png)

### Resources Workflow
![The resources workflow in MCP](ResourcesWorkflow.png)
