# 🛍️ LangGraph E-commerce Customer Support Agent

An AI-powered customer support agent built with **LangGraph** that automates e-commerce support operations, including order tracking, cancellations, refund requests, and customer inquiries.

The project demonstrates how to build stateful, multi-step AI agent workflows with tool integration, persistent conversation memory, parallel execution, and human-in-the-loop approval.

## 🚀 Features

- **Intent Classification:** Understands customer requests and routes them to the appropriate workflow.
- **Tool Calling:** Interacts with order management, refund processing, and support ticket tools.
- **Order Management:** Retrieves order details and checks order status.
- **Refund Processing:** Validates refund eligibility and applies business rules.
- **Parallel Execution:** Performs independent validation tasks concurrently.
- **Conversation Memory:** Maintains conversation context using LangGraph checkpoints and thread IDs.
- **Time Travel:** Replays and forks workflows from historical checkpoints.
- **Human-in-the-Loop:** Pauses sensitive operations and requests human approval before execution.
- **Multi-language Support:** Supports customer interactions in English, Arabic, and Spanish.

## 🧠 LangGraph Concepts Demonstrated

- StateGraph, Nodes, and Edges
- Conditional Routing
- State Management and Reducers
- ToolNode and Tool Calling
- Graph Loops and Workflow Branching
- Supersteps and Parallel Execution
- Checkpointing and Persistence
- Thread-based Conversation Memory
- State Inspection and Checkpoint History
- Time Travel and Replay
- Human-in-the-Loop with `interrupt()` and `Command`
- Error Handling and Workflow Recovery

## 🛠️ Technology Stack

- Python
- LangGraph
- LangChain
- Anthropic Claude
- LangSmith (Observability)
- uv (Dependency Management)


## ⚙️ Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/langgraph-ecommerce-support-agent.git
cd langgraph-ecommerce-support-agent
```

### 2. Install dependencies

```bash
uv sync
```

### 3. Configure environment variables

Create a `.env` file:

```env
ANTHROPIC_API_KEY=your_api_key
LANGSMITH_API_KEY=your_langsmith_api_key
LANGSMITH_TRACING=true
LANGSMITH_PROJECT=ecommerce-support-agent
```

### 4. Run the project

```bash
uv run python main.py
```

## 🧪 Example Use Cases

**Order Tracking**

> Where is my order ORD-1001?

The agent retrieves the order details and provides the latest status.

**Refund Request**

> I want a refund for order ORD-1002.

The agent checks eligibility, calculates the refund, and determines whether approval is required.

**Human Approval**

> Please refund my $500 order.

The agent pauses execution and requests human approval before processing the refund.

**Conversation Memory**

> Hi, my name is John.

> Can you check my order?

The agent maintains the conversation context and can use previously supplied information.

## 📌 Project Goals

This project is designed to demonstrate practical applications of LangGraph and develop a deeper understanding of stateful AI agents, graph-based orchestration, tool execution, persistence, and human-in-the-loop systems.

## 🔮 Future Improvements

- Integrate a real e-commerce database.
- Add a web-based customer support interface.
- Implement long-term customer memory.
- Add RAG for retrieving company policies and product documentation.
- Deploy the agent using FastAPI.
- Add comprehensive testing and LangSmith evaluations.

## ⚠️ Disclaimer

This project is intended for educational and demonstration purposes. It initially uses mock order data and simulated business operations. Real payment and refund integrations require appropriate authentication, authorization, validation, and security controls.

## 📄 License

MIT License