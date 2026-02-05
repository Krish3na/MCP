# Image Research Assistant

This project is a multimodal AI agent that combines computer vision with deep research capabilities. It overcomes the limitation of disconnected tools by orchestrating a seamless workflow: identifying the subject of an image and then researching it to provide context.

The system is built on a modular architecture with two specialized MCP servers:
1. **VisualAnalysisServer**: Uses Gemini's vision model to analyze and describe images.
2. **WikipediaResearchServer**: Searches Wikipedia to retrieve detailed information based on the visual description.

The **MCP Client** acts as the intelligent orchestrator, managing the flow of data between these servers and presenting a unified interface to the user.

## System Architecture
![Architectural design of the Image Research Assistant](Architecture.png)

## User Interface
The application features a user-friendly web interface built with Gradio, allowing easy image upload and interaction.
![Gradio User Interface](UI.png)

## Input Image
 The image used for this example is the Pyramids of Giza.
![Input Image](Input.png)

## Example Result
Here is an example of the assistant analyzing an image of the Pyramids and providing a research summary.
![Example Output](Result.png)
