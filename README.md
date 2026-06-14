# 🚀 Agentic AI Learning Journey with LangChain v1

A hands-on repository documenting my exploration of modern Agentic AI development using LangChain v1, LangGraph, Groq, and Google Gemini.

This repository serves as a structured learning log where I progressively build from basic LLM interactions to memory-enabled AI agents capable of tool usage, structured outputs, and conversation management.

---

# 📂 Repository Structure

```text
langchainUpdated/
│
├── 1intro.ipynb
│   └── LLM integrations and basic model invocation
│
├── 2mdl_Integration.ipynb
│   └── Streaming, batching and model interaction patterns
│
├── 3tools.ipynb
│   └── Tool creation, tool binding and tool execution loops
│
├── 4_messages.ipynb
│   └── Human, AI, System and Tool message types
│
├── 5_StructuredOutput.ipynb
│   └── Pydantic schemas, TypedDicts and response validation
│
├── 6_middleware.ipynb
│   └── Memory, checkpointing and Summarization Middleware
│
├── requirements.txt
├── pyproject.toml
├── uv.lock
└── README.md
```

---

# 🎯 Learning Objectives

The objective of this repository is to understand how modern AI applications are built by combining:

* Large Language Models (LLMs)
* Tool Calling
* Structured Outputs
* Agents
* Memory Systems
* Middleware
* LangGraph Runtime

Instead of only using AI models for chat, the focus is on learning how to build intelligent systems capable of reasoning, memory management, and external tool interaction.

---

# 🛠 APIs & Models Used

## Groq

Used for high-speed inference and agent execution.

Models explored:

* `qwen/qwen3-32b`
* `llama-3.3-70b-versatile`
* `llama-3.1-8b-instant`

Applications:

* Chat completion
* Tool calling
* Structured outputs
* Agent execution
* Summarization middleware

---

## Google Gemini

Used through Google Generative AI integration.

Models explored:

* `gemini-2.5-flash-lite`

Applications:

* Prompt execution
* Streaming responses
* Batch processing

---

# 📚 Topics Covered

## 1️⃣ LLM Integrations

Connected multiple providers and learned how to interact with different models through a unified LangChain interface.

### Concepts

* Model initialization
* API configuration
* Prompt execution
* Response handling

---

## 2️⃣ Streaming Responses

Implemented token-level streaming to understand real-time output generation.

### Concepts

* Streaming architecture
* Incremental generation
* User experience improvements

---

## 3️⃣ Batch Processing

Executed multiple prompts concurrently.

### Concepts

* Parallel execution
* Throughput optimization
* Concurrency management

---

## 4️⃣ Tool Calling

Created custom tools using LangChain's tool abstraction.

Example:

```python
@tool
def getname(num: int):
    ...
```

### Concepts

* Function calling
* Tool schemas
* Agent-tool communication

---

## 5️⃣ Tool Execution Loop

Implemented the complete agent execution workflow.

```text
User Request
      ↓
LLM
      ↓
Tool Call
      ↓
Tool Execution
      ↓
Tool Result
      ↓
Final LLM Response
```

### Concepts

* Agent reasoning
* Tool orchestration
* Multi-step execution

---

## 6️⃣ Message Architecture

Explored LangChain's message abstraction layer.

### Message Types

* HumanMessage
* AIMessage
* SystemMessage
* ToolMessage

### Concepts

* Conversation state management
* Message serialization
* Context propagation

---

## 7️⃣ Structured Outputs

Generated validated outputs using schema-driven responses.

### Techniques

#### Pydantic Models

```python
class Movie(BaseModel):
    ...
```

#### TypedDict

```python
class MovieDict(TypedDict):
    ...
```

### Concepts

* Information extraction
* Schema validation
* Reliable JSON generation

---

## 8️⃣ Agent Development

Built AI agents using LangChain v1.

### Features

* System prompts
* Tool integration
* Structured responses
* Agent workflows

---

## 9️⃣ Memory & Middleware

Implemented conversational memory using LangGraph.

### Components

#### Checkpointing

```python
InMemorySaver()
```

#### Summarization Middleware

```python
SummarizationMiddleware(
    model="groq:llama-3.1-8b-instant",
    trigger=("messages", 16),
    keep=("messages", 3)
)
```

### Concepts Learned

* Long-term conversation management
* Context compression
* Thread-based memory
* Token optimization
* Stateful agents

---

# 🧠 Key Takeaways

Through these practical experiments I developed an understanding of:

* LLM integration patterns
* Tool calling workflows
* Agent architecture
* Structured output generation
* Message management
* LangGraph memory systems
* Middleware design
* Context window optimization

---

# 🔭 Upcoming Topics

The next phase of learning includes:

* Retrieval Augmented Generation (RAG)
* Vector Databases
* LangGraph Workflows
* Multi-Agent Systems
* Guardrails
* Evaluation Frameworks
* Production AI Systems
* AI Observability

---

# 💡 Why This Repository Exists

This repository is not intended as a finished product.

It is a public record of my progression into Agentic AI Engineering, documenting concepts, experiments, implementation patterns, and practical learnings while building a strong foundation in modern AI application development.

Every notebook represents a step toward designing production-grade AI systems rather than simple chatbot applications.
