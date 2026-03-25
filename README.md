## Prerequisites

1. Python 3.11+ installed
2. Poetry installed (`pip install poetry`)
3. LLM API key (optional; required only for real LLM calls / Shopify demo)

## Setup

1. **Install dependencies:**
```bash
poetry install --with dev
```

2. **Create environment file for settings:**
```powershell
# Copy the shipped template (do not commit real secrets in the artifact package).
Copy-Item example.env .env
```

3. **Initialize database:**
```bash
poetry run python -m src.persistence.models
```

## Running the System

### Basic Product Upload Workflow

```bash
poetry run python -m src.main
```

This will:
- Initialize the database
- Create a Product Upload workflow
- Execute 3 steps (validate → generate listing → confirm)
- Save checkpoints after each step
- Log all events

### Full Vendor Workflow (Product + Marketing)

```python
from src.workflows.vendor_workflow import create_vendor_workflow
from src.agents.base import AgentState
import uuid

workflow = create_vendor_workflow()
thread_id = str(uuid.uuid4())

initial_state: AgentState = {
    "task_id": f"task-{uuid.uuid4()}",
    "agent_id": "product-agent-1",
    "thread_id": thread_id,
    "current_step": 0,
    "status": "pending",
    "messages": [],
    "product_data": {
        "name": "Test Product",
        "price": 29.99,
        "category": "Electronics",
        "description": "A test product",
        "sku": "TEST-001"
    },
    "generated_listing": None,
    "error": None,
    "metadata": {},
}

config = {"configurable": {"thread_id": thread_id}}
result = workflow.invoke(initial_state, config)
print(f"Status: {result['status']}")
```

### Reconstruction Demo

```bash
poetry run python -m src.reconstruction.demo
```

This demonstrates:
- Workflow execution
- Failure detection
- State reconstruction using LLM
- Workflow resumption

## Testing

Run all tests:
```bash
poetry run pytest -v
```

Run specific test file:
```bash
poetry run pytest tests/test_agents.py -v
poetry run pytest tests/test_persistence.py -v
poetry run pytest tests/test_reconstruction.py -v
```

## Project Structure

```
Full_System/
├── src/
│   ├── agents/          # Agent implementations
│   ├── workflows/       # LangGraph workflow definitions
│   ├── persistence/     # State persistence and event logging
│   ├── reconstruction/  # Failure detection and state reconstruction
│   │   ├── hybrid.py           # Hybrid reconstruction (automata + LLM)
│   │   └── automata_reconstructor.py  # Automata-based recovery
│   ├── protocol/        # Message schemas and validation
│   ├── messaging/       # Kafka messaging for peer context retrieval
│   ├── chaos/           # Chaos engineering framework
│   │   ├── decorators.py       # Fault injection decorators
│   │   ├── scenarios.py        # Chaos scenarios
│   │   ├── runner.py           # Scenario runner
│   │   ├── metrics.py          # MTTR-A metrics collection
│   │   └── export.py           # JSON/CSV export
│   ├── semantic/        # Semantic protocol layer
│   │   ├── embedder.py         # Sentence-Transformers wrapper
│   │   ├── similarity.py       # Term alignment checking
│   │   ├── handshake.py        # 5-step handshake protocol
│   │   └── negotiator.py       # LLM-based term negotiation
│   └── automata/        # L* automata learning
│       ├── learner.py          # L* algorithm wrapper
│       ├── predictor.py        # Behavior prediction
│       └── event_generator.py  # Synthetic event generation
├── tests/              # Test suite (322 tests)
├── data/               # SQLite database files
│   └── experiments/    # Experiment results (900+ runs)
└── scenarios/          # YAML scenario templates (synthetic + optional real API)
```

## Usage

### Run a simple agent workflow:
```bash
poetry run python -m src.main
```

### Run tests:
```bash
poetry run pytest -v
```

### Run recovery tests:
```bash
poetry run pytest -k reconstruction
```

This will run all reconstruction and recovery tests, including:
- Failure detection tests
- Basic reconstruction functionality
- Integration tests for failure recovery at different steps
- Event log validation after recovery

### Using the Recovery Helper

The `recover_and_resume_workflow()` helper function provides a complete recovery flow:

```python
from src.workflows.product_workflow import create_product_upload_workflow
from src.reconstruction.reconstructor import recover_and_resume_workflow

workflow = create_product_upload_workflow()
initial_state = {
    "task_id": "task-123",
    "agent_id": "product-agent-1",
    "thread_id": "thread-123",
    # ... other state fields
}

# Automatically detects failure, reconstructs, and resumes
result = recover_and_resume_workflow(
    workflow=workflow,
    agent_id="product-agent-1",
    thread_id="thread-123",
    initial_state=initial_state
)

if result["recovered"]:
    print("Workflow was recovered and completed!")
    print(f"Final status: {result['final_result']['status']}")
```

### Failure Injection for Testing

To test failure scenarios, you can inject failures at specific steps using the `fail_step` config:

```python
config = {"configurable": {"thread_id": "thread-123", "fail_step": "generate_listing"}}
# This will raise RuntimeError at the generate_listing step
workflow.invoke(initial_state, config)
```

### Run recovery tests (failure + reconstruction):
```bash
poetry run pytest -k reconstruction
```

This will run all reconstruction and recovery tests, including:
- Failure detection tests
- Basic reconstruction functionality
- Integration tests for failure recovery at different steps
- Event log validation after recovery

### Using the Recovery Helper

The `recover_and_resume_workflow()` helper function provides a complete recovery flow that automatically detects failures, reconstructs state, and resumes workflows:

```python
from src.workflows.product_workflow import create_product_upload_workflow
from src.reconstruction.reconstructor import recover_and_resume_workflow

workflow = create_product_upload_workflow()
initial_state = {
    "task_id": "task-123",
    "agent_id": "product-agent-1",
    "thread_id": "thread-123",
    "current_step": 0,
    "status": "pending",
    "messages": [],
    "product_data": {...},
    # ... other required state fields
}

# Automatically detects failure, reconstructs, and resumes
result = recover_and_resume_workflow(
    workflow=workflow,
    agent_id="product-agent-1",
    thread_id="thread-123",
    initial_state=initial_state
)

if result["recovered"]:
    print("Workflow was recovered and completed!")
    print(f"Final status: {result['final_result']['status']}")
```

### Async Recovery with Peer Context

For enhanced reconstruction using peer agent context via Kafka:

```python
import asyncio
from src.reconstruction.reconstructor import recover_and_resume_workflow_async

result = await recover_and_resume_workflow_async(
    workflow=workflow,
    agent_id="product-agent-1",
    thread_id="thread-123",
    initial_state=initial_state,
    use_peer_context=True,  # Query peer agents via Kafka
    peer_context_timeout=5.0,  # Wait up to 5 seconds for responses
)

if result["recovered"]:
    print(f"Workflow recovered with peer context: {result['peer_context_used']}")
```

### Failure Injection for Testing

To test failure scenarios, you can inject failures at specific steps using the `fail_step` config:

```python
config = {"configurable": {"thread_id": "thread-123", "fail_step": "generate_listing"}}
# This will raise RuntimeError at the generate_listing step
workflow.invoke(initial_state, config)
```

Available failure injection points:
- `"validate_product_data"` - Fails at step 1
- `"generate_listing"` - Fails at step 2
- `"confirm_upload"` - Fails at step 3

### Protocol Message Integration

The system now supports structured protocol messages for inter-agent communication. The vendor workflow uses protocol messages for handoff between Product Upload and Marketing agents.

**Protocol Message Types:**
- `TASK_ASSIGN` - Assign a task to an agent
- `TASK_COMPLETE` - Report task completion
- `REQUEST_CONTEXT` - Request context from another agent
- `PROVIDE_CONTEXT` - Provide context to another agent

**Using Protocol Messages:**

```python
from src.protocol.handoff import create_task_assign_message, extract_state_from_message
from src.protocol.validator import validate_message

# Create a protocol message
message = create_task_assign_message(
    sender="product-agent-1",
    receiver="marketing-agent-1",
    state=agent_state,
    task_description="Generate marketing copy"
)

# Validate message
validate_message(message.model_dump())

# Extract state from message
state = extract_state_from_message(message)
```

**Protocol Handoff in Workflows:**

The vendor workflow automatically uses protocol messages for handoff:
- Product agent completes → creates `TASK_COMPLETE` message
- Marketing agent receives → creates `TASK_ASSIGN` message
- State extracted from message for processing
- Protocol messages logged in event store

**Run Protocol Tests:**
```bash
poetry run pytest tests/test_protocol.py -v
```

## Experiment

Run experiments with 3 conditions:
- **Baseline**: No resilience (agent failure = workflow failure)
- **Reconstruction**: LLM-based reconstruction only
- **Full System**: Semantic + Automata + LLM hybrid

### Run Experiments
```bash
# Run all experiments (900+ runs)
poetry run python -m src.experiments.runner --runs 300 --all-conditions --seed 42 --output data/experiments

# Run single condition
poetry run python -m src.experiments.runner --runs 100 --condition full_system
```

## Artifact Evidence (Video)

For a recorded end-to-end demonstration (test run + real Shopify demo), see `artifact_demonstrate.mp4`.

## Optional: Run the Shopify Demo (requires real keys)

```powershell
# Fill real LLM + Shopify credentials in your local .env (created from example.env)
poetry run python scripts/demo_shopify_video.py --scenario both --no-pause --cleanup
```


