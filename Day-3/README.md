# Day 3 – Introduction to LangChain and AI Agents

**Workshop:** DriveReady OPC 2026 – AI Agents Workshop  
**Day:** 3  
**Project:** Sweet Crumbs Home Bakery AI Assistant

## 1. Objective

The objective of Day 3 is to learn the basics of LangChain and understand how to build AI-powered applications using prompts, chains, conversation history, and agents.

## 2. Concepts Covered

- **LangChain:** Framework for building applications powered by Large Language Models.
- **Prompt Templates:** Creating reusable prompts for AI applications.
- **Chains:** Connecting prompts, language models, and output parsers using the pipe operator.
- **Conversation Memory:** Maintaining conversation history to provide context to the AI.
- **AI Agent:** An AI system capable of using tools to perform tasks.
- **Chatbot vs Agent:** Understanding the difference between answering questions and taking actions.
- **Temperature:** Controlling the randomness of AI-generated responses.
- **Testing AI Applications:** Evaluating chatbot responses using test questions and expected keywords.
- **Traditional AI, Generative AI and Agentic AI:** Understanding their differences.

## 3. Technologies Used

- Python
- Google Colab
- LangChain
- LangChain-Groq
- Groq API

## 4. Project – Sweet Crumbs Home Bakery Assistant

Built a bakery assistant using LangChain to answer customer questions about the bakery's products, prices and ordering requirements.

### Business Information

- Plum Cake – ₹500
- Chocolate Cake – ₹650
- Cupcake – ₹80
- Orders require 24 hours' notice.
- Eggless versions are available for all cakes.

### Assistant Rules

- Respond in a friendly manner.
- Keep responses under 50 words.
- Reply in English or Telugu according to the customer's language.
- Never promise a delivery time or place.
- If information is unavailable, say: "I'll check with the owner."

## 5. Implementation

### LangChain Setup
Installed the required LangChain packages and configured the Groq language model.

### Prompt Template
Created a reusable prompt template containing system instructions, conversation history and customer questions.

### Chain Creation
Connected the prompt, language model and output parser using the LangChain pipe operator.

### Conversation Memory
Maintained conversation history to allow the assistant to remember customer information and previous orders during the conversation.

### Testing
Created a `tests.csv` file containing sample customer questions and expected keywords. Tested the assistant's responses and calculated the test pass rate.

### Agent Introduction
Created a basic LangChain agent to understand the agent structure and how agents interact with tools.

## 6. Experiments Performed

1. Tested bakery questions using the LangChain assistant.
2. Checked whether the assistant remembers customer names and orders.
3. Tested price-related questions.
4. Tested questions about eggless cakes and order notice.
5. Tested unknown questions to observe the assistant's handling of unavailable information.
6. Compared responses using different temperature settings.
7. Created a custom assistant for another business.

## 7. Learning Outcomes

- Learned the basics of LangChain.
- Understood how prompt templates work.
- Learned to create chains using the pipe operator.
- Implemented conversation history.
- Built a basic AI-powered bakery assistant.
- Practised testing AI responses using CSV test cases.
- Understood the basic structure of AI agents.
- Explored the difference between chatbots and agents.

## 8. How to Run

1. Open the Day-3 Google Colab notebook.
2. Install the required LangChain packages.
3. Configure the `GROQ_API_KEY` secret.
4. Run the notebook cells in order.
5. Test the assistant using the sample customer questions.
6. Run the tests and observe the results.

## 9. Files Included

```text
Day-3/
├── task.py
└── README.md
```

## 10. Conclusion

Day 3 introduced LangChain and its important components for developing AI applications. By building the Sweet Crumbs Home Bakery assistant, I gained practical experience with prompt templates, chains, conversation history, testing and the basic concept of AI agents.

**Status:** Day 3 – Completed
