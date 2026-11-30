# Day 4 – Building Tool-Using AI Agents

**Workshop:** DriveReady OPC 2026 – AI Agents Workshop  
**Day:** 4  
**Project:** Sweet Crumbs Home Bakery AI Agent & Stationery Shop AI Agent

## 1. Objective

The objective of Day 4 is to learn how to build tool-using AI agents with LangChain. The project focuses on connecting AI models with external tools, extracting structured data using Pydantic, interacting with Google Sheets, and building AI agents capable of performing business tasks.

## 2. Concepts Covered

- **Tool-Using AI Agents:** AI agents that can select and use tools to perform tasks.
- **LangChain Agents:** Building agents that interact with tools based on user requests.
- **Groq LLM Integration:** Connecting LangChain applications to Groq-hosted language models.
- **Tool Calling:** Allowing AI models to call functions for calculations, information retrieval and other actions.
- **Structured Output:** Extracting information from natural-language messages into structured formats.
- **Pydantic Models:** Validating order details and ensuring data follows the required format.
- **Google Sheets Integration:** Storing customer orders in Google Sheets.
- **gspread:** Python library for interacting with Google Sheets.
- **Google Authentication:** Authenticating access to Google Sheets.
- **Conversation History:** Maintaining previous messages for contextual responses.
- **Error Handling:** Handling agent failures and providing fallback responses.
- **Tool Call Inspection:** Inspecting model messages and counting tool calls.
- **Agent Testing:** Testing agents with valid, invalid and incomplete customer requests.

## 3. Technologies Used

- Python
- Google Colab
- LangChain
- LangChain-Groq
- Groq API
- `openai/gpt-oss-20b` Model
- Pydantic
- gspread
- Google Sheets

## 4. Project – Sweet Crumbs Home Bakery AI Agent

Built a tool-using AI agent for Sweet Crumbs Home Bakery that can answer customer questions, calculate order prices, check business hours, extract order details and save confirmed orders to Google Sheets.

### Business Information

| Item | Price |
|---|---:|
| Plum Cake | ₹500 |
| Chocolate Cake | ₹650 |
| Cupcake | ₹80 |

### Opening Hours

- Monday–Saturday: 9 AM – 8 PM
- Sunday: 10 AM – 6 PM

### Assistant Rules

- Require at least 24 hours' notice for orders.
- Offer eggless versions.
- Never invent product prices or opening hours.
- Never promise delivery times.
- Ask customers for missing order information.
- Do not confirm an order as saved unless the Google Sheets saving tool reports success.

## 5. Project – Stationery Shop AI Agent

Built a second AI agent for a stationery shop to demonstrate how the same agent architecture can be used for a different business.

### Stationery Catalogue

| Item | Price |
|---|---:|
| Notebook | ₹50 |
| Pen | ₹10 |
| Pencil | ₹5 |

### Agent Capabilities

- Calculate stationery order prices.
- Check catalogue items and their prices.
- Extract customer names, items and quantities.
- Save validated orders to Google Sheets.
- Ask for missing order information.

## 6. Implementation

### Model Setup
Installed the required packages and configured LangChain with the Groq-hosted `openai/gpt-oss-20b` model.

### Google Sheets Integration
Used Google authentication and `gspread` to access or create Google Sheets for storing bakery and stationery orders.

### Structured Order Extraction
Created Pydantic models to extract and validate customer order details from natural-language messages.

Bakery orders include:
- Customer name
- Item
- Quantity
- Pickup date
- Eggless preference

Stationery orders include:
- Customer name
- Item
- Quantity

### Agent Tools
Created tools that allow the AI agents to:
- Calculate product prices.
- Check opening hours or catalogue items.
- Save validated orders to Google Sheets.

### Agent Creation
Built agents that understand customer requests, select appropriate tools and use the tool results to generate responses.

### Conversation History
Maintained conversation history so the bakery assistant can understand follow-up messages and retain context during the conversation.

### Error Handling
Implemented fallback responses when agent execution fails and ensured that the agent does not falsely claim that an order has been saved.

### Testing and Tool Call Inspection
Created and updated `tests.csv` with sample test questions. Ran example interactions and inspected model messages and tool-call counts to understand how the agent uses its tools.

## 7. Experiments Performed

1. Tested bakery questions about menu items and prices.
2. Checked bakery opening hours using the agent's tools.
3. Tested order extraction from natural-language messages.
4. Tested incomplete and invalid customer orders.
5. Checked the 24-hour order notice requirement.
6. Tested eggless cake requests.
7. Verified order-saving functionality using Google Sheets.
8. Tested stationery catalogue and price calculations.
9. Built and tested a second agent for the stationery shop.
10. Inspected model messages and counted tool calls.
11. Tested error handling and fallback responses.
12. Updated and reviewed test cases in `tests.csv`.

## 8. Learning Outcomes

- Learned how tool-using AI agents work.
- Connected LangChain with a Groq-hosted language model.
- Understood how agents select and invoke tools.
- Learned to define tools for business operations.
- Used Pydantic models for structured data extraction and validation.
- Integrated Google Sheets with Python using gspread.
- Implemented Google authentication.
- Built AI agents for two different business scenarios.
- Maintained conversation history.
- Practised error handling in agent applications.
- Inspected tool calls and model interactions.
- Tested AI agents using different customer requests.

## 9. How to Run

1. Open `TASK_4.ipynb` in Google Colab.
2. Install the required packages.
3. Open Colab Secrets and add `GROQ_API_KEY` with your Groq API key.
4. Enable notebook access to the secret.
5. Run the notebook cells in order.
6. Complete Google authentication when prompted.
7. Test the bakery and stationery agents using the sample customer questions.
8. Check the generated Google Sheets for saved orders.
9. Review the `tests.csv` file created or updated by the notebook.

**Required Packages:**

```bash
pip install langchain langchain-groq gspread pydantic
```

## 10. Files Included

```text
Day-4/
├── TASK_4.ipynb
├── README.md
└── tests.csv
```

- `TASK_4.ipynb` – Notebook implementation and examples.
- `README.md` – Project description and setup instructions.
- `tests.csv` – Example test questions generated or updated during notebook execution.

## 11. Conclusion

Day 4 introduced tool-using AI agents and demonstrated how AI models can perform tasks beyond generating text. By building agents for Sweet Crumbs Home Bakery and a stationery shop, I gained practical experience with LangChain agents, tool calling, structured data validation, Google Sheets integration, conversation history, error handling and agent testing.

**Status:** Day 4 – Completed
