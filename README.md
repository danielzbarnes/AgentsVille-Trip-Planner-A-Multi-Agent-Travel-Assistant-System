# AgentsVille-Trip-Planner-A-Multi-Agent-Travel-Assistant-System

In this project, you'll step into the role of an AI Engineer and construct a sophisticated, multi-stage AI assistant: the AgentsVille Trip Planner.

Your "AgentsVille Trip Planner" will be a Jupyter Notebook application that orchestrates interactions with a Large Language Model (LLM) to perform two main functions:

1. The Expert Planner (Initial Itinerary Generation):

- Your Task: Based on a set of user-defined travel preferences (destination, duration, interests, budget), you will prompt the AI to act as an expert travel planner.
- The Outcome: The AI must generate a detailed, day-by-day travel itinerary for AgentsVille. This itinerary needs to be a structured JSON object that conforms to a predefined Pydantic model. This stage will heavily rely on your ability to craft prompts that elicit complex, structured output, guiding the LLM through a planning process.


2. The Resourceful Assistant (Itinerary Enhancement with a Tool-Using ReAct Agent):
- Your Task: Once an initial itinerary is generated, the user might have follow-up questions or request modifications. Additionally, we may have other requirements to satisfy before finalizing the itinerary. You will design an "AI Travel Assistant".
- The Outcome: This agent will analyze the user's request in the context of the current itinerary. It will then decide if any of its available "tools" — like calling the simulated activities API tool — can assist.
  - If a tool is needed, the agent will THINK about its plan and ACT by generating a structured request for the tool.
  - Your Python code will simulate the tool's execution and provide the result back to the agent as an OBSERVATION.
  - The agent will then use this observation to continue its reasoning or formulate a final, helpful answer to the user.

### Provided Resources
- project_lib.py: A Python file containing:
  - Pydantic models (e.g., VacationInfo, TravelItinerary, Activity, DayPlan, ToolCall) for data structure and validation.
  - Mock Python functions for the simulated tools (e.g., get_weather_forecast, search_activities_tool - the solution actually has search_flights_tool, find_hotels_tool, get_weather_tool, get_activities_tool).
  - The available_tools dictionary, which maps tool names to their Python functions and their JSON schemas (for prompting the LLM).
  - Other utility functions like print_in_box.

 ### Local Machine Instructions
 
 1. Install Python:
      - Ensure you have Python installed on your computer. We recommend Python version 3.8 or newer.
      - You can download Python from the official website: (opens in a new tab)https://www.python.org/downloads/(opens in a new tab)
      - During installation, make sure to check the box that says "Add Python to PATH" (or similar wording) if you are on Windows.

2. Create a Project Directory and Virtual Environment (Recommended):

3. Create a new folder for your project on your computer (e.g., agentsville_planner).

4. It's highly recommended to use a virtual environment to manage project dependencies and avoid conflicts with other Python projects.
    - Open your terminal or command prompt.
    - Navigate into your new project directory: cd path/to/agentsville_planner
    - Create a virtual environment. A common name for it is .venv:
    - On macOS/Linux: python3 -m venv .venv
    - On Windows: python -m venv .venv
    - Activate the virtual environment:
    - On macOS/Linux: source .venv/bin/activate
    - On Windows: .venv\Scripts\activate
    - You should see the name of your virtual environment (e.g., (.venv)) appear at the beginning of your terminal prompt.
5. Install Jupyter Notebook or JupyterLab

6. Install Required Python Libraries:
7. The project uses several Python libraries. Install them using pip:
```
 pip install json-repair==0.47.1 numexpr==2.11.0 openai==1.74.0 pandas==2.3.0 pydantic==2.11.7 python-dotenv==1.1.0
```
  - openai: The official OpenAI Python client library (version 1.x or later is needed).
  - numexpr: Useful for evaluating arithmetic in strings
  - pydantic: Used for data validation and modeling.
  - python-dotenv: Useful for managing your API key in a .env file (optional but good practice).
  - pandas: For any data manipulation or display tasks (often useful in data-centric projects).
  - json-repair: Useful for fixing JSON output of LLMs that sometimes omit, e.g. ending braces.
