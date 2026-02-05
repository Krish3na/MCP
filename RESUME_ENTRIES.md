# Resume Bullet Points for MCP Projects

Here are the project descriptions formatted for your resume, following the "Action Verb + Architecture + Tech Stack + Outcome" style.

### Weather Assistant (Single-Server MCP Architecture)
**Engineered a decoupled agentic system using the Model Context Protocol (MCP)** to separate cognitive reasoning from technical execution; built a specialized FastMCP server exposing live OpenWeatherMap data and server-side prompts for complex queries, orchestrated by a LangGraph client that autonomously selected tools to deliver context-aware weather insights and comparative analytics.

### Image Research Assistant (Multimodal Agent Orchestration)
**Built a multimodal analysis pipeline orchestrating distinct MCP servers for vision and research**; utilized Gemini Pro Vision to extract semantic meaning from images and a Wikipedia server to retrieve historical context, managed by a LangGraph state machine. Deployed a responsive Gradio UI to enable end-to-end "pixels-to-knowledge" workflows, seamlessly bridging visual data with external knowledge bases.

### Corporate Document Assistant (RAG Pipeline)
**Developed a secure RAG-based document assistant using MCP** to ground AI answers in private enterprise data; implemented a specialized server for ingesting documents into a persistent ChromaDB vector store with Gemini embeddings. Exposed semantic search tools to a LangChain agent, enabling accurate, context-aware responses to queries about proprietary internal policies (e.g., Employee Handbooks) without data leakage.
