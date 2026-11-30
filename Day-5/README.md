# Day 5 – AI-Powered Stationery Shop Assistant

**Workshop:** DriveReady OPC 2026 – AI Agents Workshop  
**Day:** 5  
**Project:** AI-Powered Stationery Shop Assistant

## 1. Objective

The objective of Day 5 is to build an AI-powered customer-support assistant for a stationery shop using LangChain, LangGraph, Groq, ChromaDB and Google Sheets. The project focuses on building an AI agent capable of answering customer queries, retrieving business policies, calculating prices, maintaining conversation memory, validating orders and saving confirmed orders to Google Sheets.

## 2. Concepts Covered

- **AI-Powered Chat Assistant:** Building an AI assistant to handle customer queries.
- **LangChain:** Framework for developing applications powered by Large Language Models.
- **LangGraph:** Framework for building stateful AI agents and managing conversation workflows.
- **Tool Calling:** Allowing AI agents to use tools for calculations, policy searches and order management.
- **Retrieval-Augmented Generation (RAG):** Retrieving relevant business information to answer customer questions.
- **ChromaDB:** Vector database used to store and retrieve business facts.
- **Embeddings and Vector Search:** Finding relevant information based on the meaning of customer questions.
- **Pydantic:** Validating structured customer order data.
- **Google Sheets Integration:** Recording customer orders in Google Sheets.
- **Conversation Memory:** Maintaining conversation context using customer/thread IDs.
- **InMemorySaver:** Saving conversation state during the notebook runtime.
- **CSV-Based Evaluation:** Testing the assistant using questions and expected answer keywords.
- **Order Validation:** Checking customer confirmation and stock verification before saving orders.

## 3. Technologies Used

- Python
- Google Colab
- LangChain
- LangChain-Groq
- LangGraph
- Groq API
- `openai/gpt-oss-20b` Model
- ChromaDB
- Pydantic
- gspread
- Google Sheets
- CSV

## 4. Project – AI-Powered Stationery Shop Assistant

Built an AI-powered customer-support assistant for a stationery shop that answers customer questions about products, prices, business policies, payments, returns, delivery, bulk orders and pickup.

### Product Catalogue

| Item | Price |
|---|---:|
| Notebook | ₹50 |
| Pen | ₹10 |
| Pencil | ₹5 |

### Business Information

- Opening Hours: 9 AM – 8 PM, Monday–Saturday.
- Sunday: Closed.
- Payments: Cash and UPI.
- Damaged products can be returned within 7 days.
- Used products cannot be returned.
- Bulk discounts require owner approval.
- Home delivery is unavailable.
- Customers can collect orders from the shop.
- Orders are recorded in Google Sheets.
- Product availability must be verified before confirming orders.

### Assistant Capabilities

- Answer product price questions.
- Calculate prices for multiple items.
- Answer questions about shop opening hours.
- Search business policies using RAG.
- Provide information about returns and payments.
- Answer delivery and pickup-related questions.
- Handle bulk-order enquiries.
- Maintain conversation history.
- Validate customer order details.
- Verify stock availability before order confirmation.
- Save confirmed orders to Google Sheets.

## 5. Implementation

### Model Setup
Installed the required packages and configured LangChain with the Groq-hosted `openai/gpt-oss-20b` model.

### Business Facts
Created a `business_facts.txt` file containing the stationery shop's product information, opening hours, payment methods, return policy, delivery details, bulk-order policy and other business facts.

### ChromaDB Integration
Stored business facts in a ChromaDB collection and used vector search to retrieve relevant information when answering customer questions.

### Retrieval-Augmented Generation (RAG)
Implemented RAG to allow the assistant to search the business facts and provide answers based on the retrieved information instead of relying only on the language model's knowledge.

### Price Calculation Tool
Created a tool to calculate stationery prices based on the product and quantity.

### Order Validation
Used Pydantic models to validate customer names, listed products and order quantities before processing orders.

### Google Sheets Integration
Connected Google Sheets using Google authentication and `gspread`. Created or accessed the `Stationery Shop Orders` spreadsheet to record confirmed orders.

The order records contain:

- Customer name
- Item
- Quantity
- Total price

### Order Confirmation and Stock Verification
Designed the order-saving tool to save an order only when:

1. The customer has confirmed the order.
2. The owner has verified stock availability.

The tool also validates the customer name, product and quantity.

### Conversation Memory
Implemented conversation memory using LangGraph's `InMemorySaver` and thread IDs to maintain separate conversation contexts for different customers or sessions.

### CSV-Based Testing
Created a `tests.csv` file containing 20 customer questions and expected answer keywords. The assistant's responses were evaluated by checking whether the expected keywords appeared in the answers.

## 6. Experiments Performed

1. Tested questions about stationery product prices.
2. Calculated prices for multiple notebooks, pens and pencils.
3. Tested shop opening-hour questions.
4. Checked payment-related questions about cash and UPI.
5. Tested return-policy questions for damaged and used products.
6. Tested delivery and in-store collection queries.
7. Tested bulk-order questions and owner approval requirements.
8. Tested business-policy retrieval using ChromaDB.
9. Tested conversation memory using customer/thread IDs.
10. Tested structured order validation using Pydantic.
11. Verified order-confirmation and stock-verification requirements.
12. Tested order recording in Google Sheets.
13. Ran 20 test questions using `tests.csv`.
14. Evaluated responses using expected keyword matching.

## 7. Testing Results

The notebook's recorded test run produced the following results:

| Metric | Result |
|---|---:|
| Total Tests | 20 |
| Passed | 15 |
| Failed | 5 |
| Pass Percentage | 75% |

### Test Evaluation

The tests use keyword matching to check whether expected words appear in the assistant's response.

The five failed test cases involved:

- Opening and closing hour questions without a specified day.
- Different wording for delivery-related answers.
- Google Sheets-related responses.
- In-store collection responses.

A failed keyword test does not necessarily mean the answer was incorrect. The assistant may provide a semantically correct answer using different wording.

## 8. Learning Outcomes

- Learned how to build AI-powered customer-support assistants.
- Understood the role of LangChain and LangGraph in agent development.
- Implemented an AI agent using Groq.
- Learned the basics of Retrieval-Augmented Generation (RAG).
- Integrated ChromaDB for business-fact retrieval.
- Used Pydantic for structured data validation.
- Integrated Google Sheets with Python.
- Implemented conversation memory using LangGraph.
- Used thread IDs to maintain separate conversation contexts.
- Implemented order-confirmation and stock-verification requirements.
- Tested AI responses using CSV-based evaluation.
- Learned the limitations of keyword-based testing.
- Evaluated an AI assistant using test pass rates.

## 9. How to Run

1. Upload `TASK_5.ipynb` to Google Colab and open it.
2. Run the dependency installation cell.

**Required Packages:**

```bash
pip install -q langchain langchain-groq langgraph chromadb gspread pydantic
```

3. Create a Groq API key from your Groq account.
4. Open Google Colab Secrets and add a secret named `GROQ_API_KEY`.
5. Enable notebook access to the secret.
6. Run the notebook cells in order.
7. Complete Google authentication when prompted.
8. Allow the notebook to access Google Sheets.
9. Run the interactive assistant cell.
10. Enter a customer/thread ID and start asking questions.
11. Type `exit` to stop the conversation.
12. Review the generated `tests.csv` file and test results.

## 10. Files Included

```text
Day-5/
├── TASK_5.ipynb
├── business_facts.txt
├── tests.csv
└── README.md
```

- `TASK_5.ipynb` – Main Google Colab notebook containing the implementation.
- `business_facts.txt` – Business information and policies used for retrieval.
- `tests.csv` – Test questions and expected answer keywords.
- `README.md` – Project documentation and setup instructions.

The notebook creates `business_facts.txt` and `tests.csv` when the corresponding `%%writefile` cells are executed.

## 11. Limitations

- Requires a working Groq API key and internet connection.
- Google Sheets requires authentication and appropriate permissions.
- ChromaDB uses an in-memory client, so stored collections may not persist after the runtime ends.
- Conversation memory uses `InMemorySaver` and is not permanent.
- Product stock is not connected to a live inventory system.
- Stock availability must be verified by the shop owner.
- CSV testing uses keyword matching and may produce false failures.
- Model responses may vary between runs.
- The notebook is a learning/demo project and is not production-ready.

## 12. Future Improvements

- Fix and rerun the five failing test cases.
- Add persistent ChromaDB storage.
- Integrate live inventory checking.
- Improve the order-confirmation workflow.
- Add structured logging and clearer error handling.
- Develop a web interface for customers.
- Add more test cases.
- Evaluate answer correctness beyond keyword matching.
- Improve conversation memory persistence.

## 13. Conclusion

Day 5 focused on developing an AI-powered stationery shop assistant using LangChain, LangGraph, Groq and ChromaDB. The project demonstrated how AI agents can retrieve business information, calculate prices, maintain conversation memory, validate orders and interact with Google Sheets. It also provided practical experience with RAG, vector databases, order validation and AI application testing.

**Status:** Day 5 – Completed
