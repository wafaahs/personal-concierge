
# 📘 Personal Concierge — Multi-Agent Life Automation Assistant

A unified AI concierge that automates meal planning, grocery lists, travel itineraries, and daily schedules — built with the Google Agent Development Kit (ADK) and Gemini models.

---

## 🚀 Overview

**Personal Concierge** is a multi-agent system that simplifies everyday life by coordinating several specialized agents:

- 🍽️ Meal Planner  
- 🛒 Grocery List Generator (with Python execution!)  
- ✈️ Travel Planner  
- 📅 Daily Scheduler  
- 🔎 Web Search Agent (using google_search)

Built for the **Kaggle AI Agents Intensive – Concierge Agents Track**.

---

## 🧠 Multi-Agent Architecture

```
           ┌──────────────────────────────┐
           │     PersonalConcierge        │
           │  (Root Orchestrator Agent)   │
           └──────────────┬───────────────┘
                          AgentTool calls
 ┌────────────────────────┼──────────────────────────┐
 │                        │                          │
 ▼                        ▼                          ▼
MealPlannerAgent   TravelPlannerAgent     DailyPlannerAgent
(LLM only)         (LLM only)             (LLM only)

 ▼
ShoppingAgent
(LLM + BuiltInCodeExecutor)

 ▼
Grocery List Output

Separate Module:
SearchOnlyAgent  → google_search tool
```

---

## 🧩 Agent Responsibilities

### **PersonalConcierge (Root)**
- Interprets user intent  
- Routes tasks using `AgentTool`  
- Supports multi-step workflows (meal → grocery list)

### **MealPlannerAgent**
- Creates structured 7‑day meal plans  
- Supports dietary preferences, restrictions, budgets  

### **ShoppingAgent**
- Uses `BuiltInCodeExecutor` to:
  - Parse meal plan markdown  
  - Extract ingredients  
  - Aggregate quantities  
  - Categorize groceries  

### **TravelPlannerAgent**
- Produces day‑by‑day itineraries  
- Groups activities by locality  
- Adds packing lists  

### **DailyPlannerAgent**
- Builds realistic daily agendas  
- Structures focus blocks, breaks, and transitions  

### **SearchOnlyAgent**
- Dedicated to the `google_search` built‑in tool  
- Enabled due to ADK’s current tool-type restriction  
- Handles live lookups (e.g., exhibitions, events)

---

## 🛠️ ADK Concepts & Tools Used

### ✔ Multi-Agent System
Using `AgentTool(agent=...)` for delegation.

### ✔ Tool Usage
- `BuiltInCodeExecutor` (ShoppingAgent)
- `google_search` (SearchOnlyAgent)

### ✔ Debugging & Observability
All agent interactions tested using:

```python
await runner.run_debug(...)
```

Gives:
- Tool call traces  
- Thought-process visibility (via ADK events)  
- Rich debugging output  

---

## 📂 Repository Structure

```
personal-concierge/
│
├── orchestrator.py
├── agents/
│   ├── meal_planner.py
│   ├── shopping_agent.py
│   ├── travel_planner.py
│   ├── daily_planner.py
│   ├── search_only_agent.py
│
├── main.py
├── personal_concierge.ipynb
├── .env
└── README.md
```

---

## 🧪 Example Use Cases

### 🧳 Travel Planning
Create a 3‑day itinerary with cafes, photography spots, and museum visits.

### 🍽 Meal Planning
Generate weekly meal plans tailored to dietary preferences.

### 🛒 Grocery List Automation
Python executes inside the agent to create accurate, consolidated lists.

### 📅 Daily Planning
Generate realistic schedules for workdays or personal routines.

### 🔎 Live Search
SearchOnlyAgent retrieves live info (events, exhibitions, local recommendations).

---

## ⚠️ Limitations

- google_search cannot be combined with multi-agent function-call tools  
- Ingredient parsing depends on consistent formatting  
- No persistent long-term memory yet  

---

## 🔮 Future Enhancements

- Google Calendar integration  
- Memory Bank for user profiles  
- Dashboard interface  
- Additional agents (fitness, finance, wellness)  
- Automated weekly workflows  

---

## 🎉 Conclusion

**Personal Concierge** demonstrates a powerful, extensible multi-agent system for real-life automation.  
It combines tool use, Python execution, and clean orchestration to create a seamless “life OS” that assists users across domains.

