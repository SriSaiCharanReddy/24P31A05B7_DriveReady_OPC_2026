# Day 2 – Prompts, Memory and the Python Agents Need

**Workshop:** AI Agents Workshop – DriveReady OPC 2026  
**Day:** 2  
**Case Study:** Sweet Crumbs Home Bakery  
**Platform:** Google Colab

## 1. Objective

The objective of Day 2 is to learn prompt engineering, conversation memory, structured JSON responses and Python concepts required to build AI-powered applications.

## 2. Concepts Covered

- **Messages and Roles:** Understanding system, user and assistant roles in LLM conversations.
- **System Prompts:** Defining the AI's role, facts, rules and response format.
- **Few-Shot Prompting:** Providing examples to guide the AI's responses.
- **JSON Responses:** Extracting structured information from customer messages.
- **Memory Management:** Maintaining conversation history between API calls.
- **Python Dictionaries:** Storing and accessing business information using key-value pairs.
- **Functions and Type Hints:** Creating reusable functions with input and output types.
- **Decorators:** Adding extra functionality to Python functions.
- **Error Handling:** Using try/except to handle API errors gracefully.

## 3. Technologies Used

- Python
- Google Colab
- Groq API
- OpenAI Python SDK
- JSON

## 4. API Configuration

The Groq API is used to communicate with the language model.

1. Create an API key from the Groq Console.
2. Configure the `GROQ_API_KEY` secret in Google Colab.
3. Install the OpenAI Python SDK.
4. Connect to Groq using the OpenAI-compatible API interface.

**Security:** The API key is stored securely using Colab Secrets and is not included in the source code.

## 5. Implementation

### Messages and Roles

Used system, user and assistant messages to control the behaviour and communication of the AI assistant.

### System Prompt

Created a system prompt containing the bakery's role, business facts, rules and response format.

### Few-Shot Prompting

Provided sample customer messages and their categories to classify new messages into:

- Order
- Question
- Complaint

### JSON Extraction

Extracted structured order details from customer messages, including:

- Customer name
- Item
- Quantity
- Date
- Eggless preference

Used Python's `json` module to parse and access the extracted data.

### Memory Management

Maintained conversation history using a Python list of messages and resent the history with API requests to provide conversational context.

### Python Dictionaries

Created a bakery menu dictionary containing product names and prices and performed dictionary operations.

### Functions and Type Hints

Implemented a `get_price()` function to calculate the total price for bakery products based on quantity.

### Decorators

Created a logging decorator to display function names, arguments and return values when functions are executed.

### Error Handling

Used `try/except` blocks to handle API errors such as rate limits, authentication problems and connection failures.

## 6. Experiments Performed

1. Tested system, user and assistant roles.
2. Created a bakery system prompt.
3. Classified customer messages using few-shot examples.
4. Extracted order details into JSON format.
5. Tested conversation memory by maintaining chat history.
6. Created and accessed menu data using Python dictionaries.
7. Calculated product prices using functions and type hints.
8. Added logging functionality using decorators.
9. Handled API errors using exception handling.
10. Built an interactive Sweet Crumbs Home Bakery chatbot.

## 7. Learning Outcomes

After completing Day 2, I learned:

- How to design effective system prompts.
- How few-shot prompting improves response consistency.
- How to extract structured data from natural-language messages.
- How to maintain conversational memory using chat history.
- How to use Python dictionaries and JSON.
- How to create functions with type hints.
- How decorators add functionality to existing functions.
- How to handle API errors safely.
- How to combine Python concepts with LLM API integration to build a chatbot.

## 8. How to Run

1. Open the Day-2 Google Colab notebook.
2. Configure the `GROQ_API_KEY` secret.
3. Install the required package:

   ```bash
   pip install openai
   ```

4. Run the notebook cells in order.
5. Test the experiments and chatbot using customer messages.

## 9. Files Included

```text
Day-2/
├── task.py
└── README.md
```

## 10. Conclusion

Day 2 focused on prompt engineering, memory management and Python programming concepts required for AI applications. By developing the Sweet Crumbs
