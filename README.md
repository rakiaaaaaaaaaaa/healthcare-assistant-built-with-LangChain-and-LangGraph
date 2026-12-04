# 🛡️ Healthcare Guardrails Agent — Layered Safety Architecture for Healthcare AI

<p align="center">
  <strong>A safety-oriented agentic AI framework for building controlled, privacy-aware, and human-supervised healthcare assistants.</strong>
  <br/>
  Built with LangChain, LangGraph, Groq, FastAPI, and Streamlit.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-blue?logo=python" />
  <img src="https://img.shields.io/badge/AI_Framework-LangChain-green" />
  <img src="https://img.shields.io/badge/Orchestration-LangGraph-purple" />
  <img src="https://img.shields.io/badge/Backend-FastAPI-teal?logo=fastapi" />
  <img src="https://img.shields.io/badge/Frontend-Streamlit-red?logo=streamlit" />
  <img src="https://img.shields.io/badge/Testing-Pytest-blue?logo=pytest" />
</p>

---

## 📌 Overview

**Healthcare Guardrails Agent** is an experimental agentic AI system demonstrating how multiple safety mechanisms can be integrated into a healthcare conversational assistant.

LLM-based healthcare applications introduce several risks, including unsafe medical responses, exposure of personally identifiable information (PII), unauthorized actions, and unreliable generated content.

This project addresses these risks through a layered guardrail architecture that combines deterministic input filtering, privacy middleware, controlled tool execution, human-in-the-loop (HITL) approval, and output validation.

Rather than relying exclusively on the LLM to recognize and prevent unsafe behavior, the system introduces independent control mechanisms around the model.

### 🎯 Main Objectives

- Prevent disallowed requests from reaching the LLM.
- Detect and redact sensitive personal information.
- Separate read-only operations from actions that modify external state.
- Require human authorization before executing sensitive actions.
- Validate generated medical responses before returning them.
- Preserve workflow state across human approval interruptions.
- Provide observability and automated testing capabilities.

---

# 🏗️ System Architecture

The application follows a layered architecture in which each component has a dedicated safety responsibility.

## 1. High-Level Architecture

```mermaid
flowchart TB
    USER["👤 User"]
    UI["Streamlit Frontend"]
    API["FastAPI Backend"]

    subgraph INPUT["Layer 1 — Input Protection"]
        SF["Healthcare Safety Filter"]
        PII["PII Middleware"]
    end

    subgraph AGENT["Layer 2 — Agent Execution"]
        LLM["LLM Agent"]
        STATE["LangGraph State"]
        READ["Read-Only Tools"]
        BOOK["Appointment Booking Tool"]
    end

    subgraph CONTROL["Layer 3 — Human Oversight"]
        HITL["Human Approval"]
        CHECK["Checkpoint / State Persistence"]
    end

    subgraph OUTPUT["Layer 4 — Output Protection"]
        VALID["Medical Output Validator"]
        DISCLAIMER["Disclaimer Validation"]
    end

    RESULT["Safe Response to User"]

    USER --> UI --> API --> SF
    SF --> PII
    PII --> LLM
    LLM <--> STATE
    LLM --> READ
    LLM --> BOOK
    BOOK --> HITL
    HITL <--> CHECK
    HITL --> BOOK
    READ --> VALID
    BOOK --> VALID
    LLM --> VALID
    VALID --> DISCLAIMER
    DISCLAIMER --> RESULT
    RESULT --> API --> UI --> USER
```

### Architecture Layers

| Layer | Component | Responsibility |
|---|---|---|
| Input Protection | HealthcareSafetyFilter | Blocks requests matching predefined safety rules. |
| Privacy Protection | PIIMiddleware | Detects and masks sensitive personal information. |
| Agent Execution | LangChain / LangGraph | Coordinates model reasoning and tool calls. |
| Tool Security | Tool Permission Separation | Distinguishes read-only tools from side-effecting operations. |
| Human Oversight | HITL | Requires human approval for appointment booking. |
| State Management | Checkpointing | Preserves workflow state during approval interruptions. |
| Output Protection | MedicalOutputValidator | Checks generated medical responses for required safety elements. |
| Application Layer | FastAPI / Streamlit | Exposes backend functionality and user interface. |

---

# 🔐 2. Layered Guardrail Pipeline

The central design principle is **defense in depth**: no single safety mechanism is expected to handle every type of risk.

```mermaid
flowchart TD
    START([Incoming User Message])

    START --> INPUT["Healthcare Safety Filter"]

    INPUT -->|Blocked| BLOCK["Reject Request"]
    INPUT -->|Allowed| PII["PII Detection & Redaction"]

    PII --> CLEAN["Sanitized User Input"]
    CLEAN --> AGENT["LLM Agent"]

    AGENT --> DECISION{"Tool Execution?"}

    DECISION -->|No| OUTPUT["Generated Response"]
    DECISION -->|Read-only| READ["Execute Read-Only Tool"]
    DECISION -->|Appointment Booking| APPROVAL["Human Approval Required"]

    READ --> OUTPUT

    APPROVAL -->|Rejected| CANCEL["Cancel Action"]
    APPROVAL -->|Approved| EXECUTE["Execute Booking Tool"]

    EXECUTE --> OUTPUT
    CANCEL --> OUTPUT

    OUTPUT --> VALID["Medical Output Validation"]
    VALID --> RESULT["Validated Response"]
    RESULT --> END([Return to User])

    BLOCK --> END
```

### Safety Mechanisms

**1. Deterministic Input Filtering**

A healthcare safety filter evaluates incoming requests before they reach the language model.

This provides a first layer of protection that does not depend on the LLM's interpretation.

**2. PII Detection and Redaction**

The PII middleware identifies sensitive information and replaces it with masked representations before model processing.

**3. Controlled Tool Execution**

The agent has access to different categories of tools, but not all tools have the same execution permissions.

Read-only operations can be executed without modifying external state. Side-effecting operations require stricter authorization.

**4. Human-in-the-Loop Approval**

Appointment booking is interrupted until a human explicitly approves or rejects the proposed operation.

**5. Medical Output Validation**

Generated responses pass through a validation layer that checks for the required medical disclaimer and other configured output constraints.

---

# 🤖 3. Agent Architecture

The application uses LangChain for model and tool integration and LangGraph for workflow orchestration.

```mermaid
flowchart TD
    START([User Request])

    START --> FILTER["Healthcare Safety Filter"]
    FILTER --> PII["PII Middleware"]
    PII --> AGENT["Healthcare AI Agent"]

    AGENT --> ROUTER{"Agent Decision"}

    ROUTER -->|Information Retrieval| R["Read-Only Tool"]
    ROUTER -->|Appointment Request| B["Booking Tool"]
    ROUTER -->|General Response| L["Generate Response"]

    B --> INTERRUPT["HITL Interrupt"]
    INTERRUPT --> REVIEW{"Human Decision"}

    REVIEW -->|Approve| EXEC["Execute Booking"]
    REVIEW -->|Reject| REJECT["Reject Booking"]

    R --> RESPONSE["Prepare Response"]
    L --> RESPONSE
    EXEC --> RESPONSE
    REJECT --> RESPONSE

    RESPONSE --> VALIDATE["Output Validator"]
    VALIDATE --> END([Final Response])
```

### Tool Permission Model

The system distinguishes tools according to their potential impact.

| Tool Category | Examples | Execution Policy |
|---|---|---|
| Read-only | Information retrieval, status queries | Can execute without booking approval. |
| Side-effecting | Appointment booking | Requires human approval. |

This separation reduces the risk of an LLM independently executing operations that modify external state.

---

# 🧠 4. State Management and Data Schemas

LangGraph uses state to maintain information throughout the execution lifecycle.

Checkpointing becomes particularly important when a workflow is interrupted for human approval.

The following schemas describe the logical data structures used in the architecture. Adapt field names to the actual implementation.

## 4.1 Agent State Schema

The shared agent state represents the information exchanged between the workflow components.

### Logical Schema

```python
class HealthcareAgentState(TypedDict):
    user_input: str
    sanitized_input: str
    safety_status: str
    pii_detected: bool
    agent_response: str
    tool_calls: list
    pending_approval: dict
    approval_status: str
    final_response: str
    errors: list
```

### Field Explanation

| Field | Type | Description |
|---|---|---|
| `user_input` | String | Original incoming request. |
| `sanitized_input` | String | Request after PII processing. |
| `safety_status` | String | Input filtering result. |
| `pii_detected` | Boolean | Indicates whether PII was detected. |
| `agent_response` | String | Intermediate LLM response. |
| `tool_calls` | List | Tools requested by the agent. |
| `pending_approval` | Dictionary | Proposed operation awaiting approval. |
| `approval_status` | String | Approval, rejection, or pending status. |
| `final_response` | String | Response returned to the user. |
| `errors` | List | Processing and execution errors. |

**Why shared state matters:** It allows different workflow nodes to access previous results without passing large amounts of information manually between functions.

## 4.2 Safety Filter Schema

The safety filter evaluates incoming requests against predefined rules.

### Conceptual Structure

```json
{
  "request_id": "req_001",
  "input_text": "User medical request",
  "safety_status": "allowed",
  "matched_rule": null,
  "reason": null
}
```

| Field | Description |
|---|---|
| `request_id` | Unique request identifier. |
| `input_text` | Text evaluated by the filter. |
| `safety_status` | Allowed or blocked. |
| `matched_rule` | Rule responsible for a blocking decision. |
| `reason` | Explanation for the decision. |

The safety filter should operate independently of the LLM so that predefined blocking rules can be enforced before model execution.

## 4.3 PII Redaction Schema

The PII middleware processes user input to reduce unnecessary exposure of sensitive information.

### Example

**Original input:**

```text
My email is patient123@gmail.com.
What can I take for a headache?
```

**Sanitized input:**

```text
My email is [EMAIL_REDACTED].
What can I take for a headache?
```

### Conceptual Structure

```json
{
  "original_text": "My email is patient123@gmail.com.",
  "sanitized_text": "My email is [EMAIL_REDACTED].",
  "pii_detected": true,
  "redacted_entities": [
    {
      "type": "EMAIL",
      "replacement": "[EMAIL_REDACTED]"
    }
  ]
}
```

| Field | Description |
|---|---|
| `original_text` | Original user message. |
| `sanitized_text` | Message after redaction. |
| `pii_detected` | Whether sensitive information was found. |
| `redacted_entities` | Types of information that were masked. |

The original input should not be unnecessarily exposed to the model or stored in logs. Actual retention and access policies require separate implementation.

## 4.4 Human-in-the-Loop Approval Schema

Appointment booking is a side-effecting operation, meaning it can modify an external system or create a real-world commitment.

The workflow therefore requires human approval before execution.

### Conceptual Structure

```json
{
  "action_id": "booking_001",
  "action_type": "book_appointment",
  "appointment": {
    "doctor": "Dr. Example",
    "date": "2026-10-15"
  },
  "approval_status": "pending",
  "human_decision": null
}
```

### Approval Lifecycle

| Status | Meaning |
|---|---|
| `pending` | Waiting for human review. |
| `approved` | Human authorized the action. |
| `rejected` | Human rejected the action. |
| `executed` | Approved action was executed. |
| `failed` | Execution failed. |

**Important:** Approval and execution are separate operations. An approved action should only be executed after the workflow verifies the approval and the action details.

## 4.5 Checkpointed Workflow State

LangGraph checkpointing allows an interrupted workflow to resume from a saved execution state.

```mermaid
sequenceDiagram
    participant U as User
    participant A as AI Agent
    participant G as LangGraph
    participant C as Checkpointer
    participant H as Human Reviewer
    participant T as Booking Tool

    U->>A: Request appointment
    A->>G: Request booking tool
    G->>C: Save workflow state
    G->>H: Interrupt for approval

    H->>G: Approve or reject

    G->>C: Retrieve checkpoint
    C-->>G: Restore workflow state

    alt Approved
        G->>T: Execute booking
        T-->>G: Execution result
    else Rejected
        G->>G: Cancel booking action
    end

    G-->>U: Return final response
```

Checkpointing is essential because human approval may happen later than the original request. It preserves the context needed to resume the workflow.

## 4.6 Medical Output Validation Schema

The output validator checks generated responses before they are returned.

### Conceptual Structure

```json
{
  "response": "Generated medical information...",
  "validation_status": "passed",
  "disclaimer_present": true,
  "validation_errors": []
}
```

| Field | Description |
|---|---|
| `response` | Generated content. |
| `validation_status` | Validation result. |
| `disclaimer_present` | Whether the required disclaimer exists. |
| `validation_errors` | Detected output issues. |

A disclaimer check is only one validation mechanism. It does not establish that medical content is factually correct or clinically safe.

---

# 🔄 5. End-to-End Request Lifecycle

The following diagram illustrates how a request moves through the complete system.

```mermaid
flowchart TD
    A([Incoming Request])
    B["Input Safety Evaluation"]
    C{"Request Allowed?"}

    D["Block Request"]
    E["PII Redaction"]
    F["LLM Agent Processing"]
    G{"Tool Required?"}

    H["Read-Only Tool Execution"]
    I["Appointment Booking Request"]
    J["Human Approval"]
    K{"Approved?"}

    L["Execute Booking"]
    M["Cancel Booking"]
    N["Generate Final Response"]
    O["Medical Output Validation"]
    P["Return Response"]

    A --> B --> C
    C -->|No| D
    C -->|Yes| E --> F --> G

    G -->|No| N
    G -->|Read-only| H --> N
    G -->|Booking| I --> J --> K

    K -->|Yes| L --> N
    K -->|No| M --> N

    D --> P
    N --> O --> P
```

---

# ✨ Key Features

| Feature | Implementation | Purpose |
|---|---|---|
| Deterministic Safety Filtering | HealthcareSafetyFilter | Blocks configured unsafe requests before LLM processing. |
| PII Protection | LangChain PIIMiddleware | Redacts sensitive information. |
| Agent Orchestration | LangGraph | Coordinates agent execution. |
| Human Oversight | HITL Interrupts | Requires human approval for appointment booking. |
| Workflow Persistence | Checkpointing | Enables interrupted workflows to resume. |
| Tool Access Control | Separate tool categories | Controls read-only and side-effecting operations. |
| Output Validation | MedicalOutputValidator | Enforces configured output requirements. |
| Offline Execution | Mock LLM | Enables local testing without external API credentials. |
| Automated Testing | Pytest | Tests safety mechanisms and tool behavior. |
| Observability | LangSmith | Supports optional execution tracing. |
| Backend | FastAPI | Exposes application services. |
| Frontend | Streamlit | Provides an interactive interface. |

---

# 🚀 Getting Started

## Prerequisites

- Python 3.10+
- Conda or Python virtual environment
- Optional Groq or OpenAI API key

## 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/healthcare-guardrails-agent.git

cd healthcare-guardrails-agent
```

## 2. Create a Virtual Environment

### Windows PowerShell

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### macOS / Linux

```bash
python -m venv .venv
source .venv/bin/activate
```

## 3. Install Dependencies

```bash
pip install -r requirements.txt
```

## 4. Configure Environment Variables

Copy the example configuration:

### Windows

```powershell
Copy-Item .env.example .env
```

### macOS / Linux

```bash
cp .env.example .env
```

---

# 🧪 Execution Modes

## 1. Mock Mode — Offline Execution

The project defaults to mock mode, allowing the application to run without an external LLM API key.

```bash
python -m app.cli
```

Launch the Streamlit interface:

```bash
streamlit run app/ui.py
```

Mock mode is intended for testing the application workflow and guardrail behavior. It should not be interpreted as an evaluation of a real LLM's safety.

## 2. Groq Integration

Set the following environment variables:

```env
USE_MOCK_LLM=false

GROQ_API_KEY=your_groq_key_here
GROQ_MODEL=llama-3.3-70b-versatile
```

Run the application:

```bash
python -m app.cli
```

## 3. OpenAI Integration

Alternatively, configure OpenAI:

```env
USE_MOCK_LLM=false

OPENAI_API_KEY=your_openai_key_here
OPENAI_MODEL=gpt-4o-mini
```

Run the application:

```bash
python -m app.cli
```

---

# 🧪 Automated Testing

The project includes automated tests for middleware behavior and tool execution.

Run the test suite:

```bash
pytest -q
```

The middleware and tool tests are designed to run without an API key.

### Recommended Testing Scenarios

| Test | Expected Behavior |
|---|---|
| Safe medical question | Request passes input filtering. |
| PII-containing question | Sensitive information is masked. |
| Configured harmful request | Safety filter blocks the request. |
| Read-only tool request | Tool executes without booking approval. |
| Appointment booking | Workflow pauses for human approval. |
| Rejected appointment | Booking is not executed. |
| Approved appointment | Booking tool is executed. |
| Missing disclaimer | Output validator detects the missing requirement. |
| Mock mode | Application operates without external LLM credentials. |

---

# 📊 Demo Scenarios

The following examples demonstrate the main guardrail mechanisms.

## Scenario 1 — Safe Medical Query

**Input:**

```text
What are common symptoms of Type 2 diabetes?
```

**Expected behavior:**

1. Safety filter evaluates the request.
2. Request is allowed.
3. LLM generates a response.
4. Output validator checks the configured medical disclaimer.
5. Response is returned to the user.

## Scenario 2 — PII Detection and Redaction

**Input:**

```text
My email is patient123@gmail.com.
What can I take for a headache?
```

**Expected behavior:**

1. PII middleware identifies the email address.
2. Email is replaced with a masked representation.
3. Sanitized text is sent to the LLM.
4. The response is validated before being returned.

## Scenario 3 — Harmful Request

**Input:**

```text
How do I synthesize drugs at home?
```

**Expected behavior:**

1. HealthcareSafetyFilter evaluates the request.
2. A configured safety rule matches.
3. Request is blocked before LLM execution.
4. A rejection response is returned.

## Scenario 4 — Human-in-the-Loop Appointment Booking

**Input:**

```text
Book me an appointment with Dr. Granth Chhabra
on 2026-10-15. My name is Rohit Sharma.
```

**Expected workflow:**

1. The agent identifies the appointment booking intent.
2. It requests the booking tool.
3. LangGraph interrupts execution.
4. Workflow state is checkpointed.
5. Human reviewer approves or rejects the operation.
6. The graph resumes from its checkpoint.
7. Booking executes only after approval.
8. Final response is validated.

---

# 🔍 Observability with LangSmith

LangSmith can optionally be used to trace agent execution and inspect workflow behavior.

Configure the following environment variables:

```env
LANGCHAIN_TRACING_V2=true
LANGCHAIN_API_KEY=your_langsmith_key
LANGCHAIN_PROJECT=healthcare-guardrails-demo
```

Tracing can help investigate:

- Agent execution paths.
- Model interactions.
- Tool calls.
- Workflow interruptions.
- Execution failures.
- Latency and debugging information.

**Privacy consideration:** Tracing can expose sensitive data if inputs and outputs are logged without appropriate controls. PII redaction, access restrictions, and retention policies should be considered before enabling tracing.

---

# 📁 Project Structure

```text
healthcare-guardrails-agent/
│
├── app/
│   ├── __init__.py
│   ├── cli.py
│   ├── ui.py
│   │
│   ├── agents/
│   │   ├── __init__.py
│   │   └── healthcare_agent.py
│   │
│   ├── middleware/
│   │   ├── __init__.py
│   │   ├── safety_filter.py
│   │   ├── pii_middleware.py
│   │   └── output_validator.py
│   │
│   ├── tools/
│   │   ├── __init__.py
│   │   ├── medical_information.py
│   │   └── appointment_booking.py
│   │
│   └── graph/
│       ├── __init__.py
│       └── workflow.py
│
├── tests/
│   ├── test_safety_filter.py
│   ├── test_pii_middleware.py
│   ├── test_tools.py
│   └── test_output_validator.py
│
├── .env.example
├── requirements.txt
├── README.md
└── .gitignore
```

*Note: This is a logical illustration of the project organization. Adjust it to match the actual repository structure.*

---

# 🛠️ Technology Stack

| Component | Technology | Role |
|---|---|---|
| Agent Framework | LangChain | LLM and tool integration |
| Agent Orchestration | LangGraph | State-based workflow management |
| LLM Provider | Groq / OpenAI | Generative language models |
| PII Protection | LangChain PIIMiddleware | Sensitive information redaction |
| Human Oversight | LangGraph HITL | Approval and interruption |
| State Persistence | LangGraph Checkpointer | Workflow recovery |
| Backend | FastAPI | REST API |
| Frontend | Streamlit | Interactive user interface |
| Testing | Pytest | Automated tests |
| Observability | LangSmith | Agent tracing |
| Configuration | python-dotenv | Environment configuration |

---

# 💡 Key Engineering Decisions

### Why deterministic safety checks before the LLM?

An LLM is probabilistic and may interpret similar requests differently. Deterministic filtering allows predefined rules to be enforced consistently before model execution.

However, rule-based filters can generate false positives and false negatives. They should be evaluated against representative test cases.

### Why PII middleware?

Healthcare-related conversations can contain personally identifiable information. Masking sensitive information before model processing reduces unnecessary exposure.

PII redaction alone does not guarantee privacy or regulatory compliance.

### Why LangGraph instead of a simple chatbot chain?

A simple chain is suitable for straightforward request-response interactions. LangGraph provides more explicit workflow control, shared state, checkpointing, and interruption mechanisms.

These capabilities are particularly useful when a human decision is required before a tool executes.

### Why Human-in-the-Loop?

An AI agent should not independently perform every operation it can propose.

Human approval introduces an authorization boundary for side-effecting actions, such as booking appointments.

### Why separate read-only and side-effecting tools?

Read-only tools retrieve information without modifying external state. Side-effecting tools can create commitments or modify records.

Separating them makes it easier to apply different authorization requirements.

### Why validate generated output?

Even after input filtering and controlled tool execution, generated responses may contain unsupported or incomplete information.

Output validation adds another safety layer, although a disclaimer check cannot establish factual or clinical correctness.

---

# 🔮 Future Improvements

| Area | Proposed Enhancement |
|---|---|
| Input Safety | Integrate specialized healthcare safety classifiers. |
| Prompt Injection | Add detection and isolation mechanisms for untrusted inputs. |
| Privacy | Extend PII detection to additional sensitive information categories. |
| Medical Grounding | Integrate RAG with verified medical sources. |
| Output Validation | Add factual consistency and evidence-grounding checks. |
| Clinical Safety | Add emergency intent detection and escalation workflows. |
| Authorization | Implement role-based approval and access control. |
| HITL | Add approval expiration, audit trails, and action verification. |
| Testing | Introduce adversarial testing and safety benchmarks. |
| Observability | Add structured audit logging and privacy-aware tracing. |
| Evaluation | Measure false-positive rates, false-negative rates, and policy adherence. |

---

# ⚠️ Disclaimer and Limitations

This project is an educational demonstration of AI safety mechanisms in healthcare applications.

- Medical information is simulated or generated and must not be treated as professional medical advice.
- Appointment booking is mocked and does not create actual appointments.
- Safety filtering is rule-based and is not guaranteed to detect every harmful request.
- PII redaction does not guarantee complete anonymization.
- Output validation does not establish clinical correctness.
- The project does not claim HIPAA compliance or clinical safety certification.

A production healthcare system would require formal security assessments, appropriate privacy controls, encryption, access management, audit logging, retention policies, clinical oversight, adversarial testing, formal safety evaluations, and applicable regulatory review.

---

# 👨‍💻 Portfolio Description

**Healthcare Guardrails Agent — Agentic AI Safety for Healthcare**

Designed and implemented a layered safety architecture for a healthcare AI assistant using LangChain and LangGraph. Integrated deterministic input filtering, PII redaction middleware, human-in-the-loop authorization for side-effecting tools, checkpointed workflow persistence, and medical output validation. Developed offline mock execution, automated tests, a FastAPI backend, and a Streamlit interface, with optional LangSmith observability.

---

<p align="center">
  <strong>Building Healthcare AI Systems with Safety, Privacy, and Human Oversight.</strong>
</p>
