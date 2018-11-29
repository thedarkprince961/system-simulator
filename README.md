# system-simulator

A comprehensive engine for orchestrating machine agents and simulating complex operational workflows, coupled with deep performance benchmarking and data ingestion tools.

## 🚀 Overview

`system-simulator` is a high-performance framework designed for the creation, execution, and analysis of complex, multi-agent systems. It provides the necessary infrastructure to simulate real-world operational environments, allowing users to rigorously test agent behavior, benchmark processing performance, define dynamic system states, and ingest performance metrics related to specialized data providers.

The system integrates sophisticated capabilities in agent orchestration, database simulation, dynamic resource scheduling (tick engine), and performance reporting necessary for complex operational modeling.

## ✨ Features

*   **Agent Orchestration:** Manages the lifecycle and interactions of multiple machine agents through specialized orchestration modules.
*   **Workflow Simulation:** Tools to simulate complex operational workflows step-by-step, tracking dependencies and state transitions.
*   **Tick-Based Scheduling:** A finely tuned `tick_engine` allows for precise, discrete-time simulation of system activity and agent events.
*   **Performance Benchmarking:** Integrated tools for deep performance analysis, including specialized benchmarking modules for assessing system throughput.
*   **Database Simulation:** The ability to define, simulate, and manage state through relational and functional database models to represent system data.
*   **Data Ingestion Pipeline:** Adapters (`provider_adapter`) and parsers enable robust mechanisms for ingesting, processing, and simulating time-series data (e.g., Garmin health data).
*   **Modular Components:** Deep internal modules for agent configuration (`llm_config`), character category generation, and skeleton representation.
*   **Validation Framework:** Extensive unit and integration tests to ensure the stability and correctness of all architectural components.

## ⚙️ Setup and Installation

This project requires Python environment and Rust compilation via Cargo to function effectively.

### Prerequisites

*   **Python 3.x**
*   **Rust Toolchain (Cargo)**

### Installation Steps

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/thedarkprince961/system-simulator.git
    cd system-simulator
    ```

2.  **Setup Dependencies (Rust & Python):**
    Ensure dependencies are linked or installed according to the `Cargo.toml` specifications and necessary Python packages run time.

3.  **Configuration:**
    Configure core system behavior and LLM/Agent specific parameters using:
    *   `preset_config.py`
    *   `llm_config.py`

### Running Simulations and Benchmarks

Use the entry point scripts to initiate complex runs:

**To Run Agent Orchestration Simulation:**
```bash
python agent_orchestration.py
```

**To Execute Performance Benchmarks:**
```bash
python szpredict_benchmark.py
```

**To Run Database/Ingestion Examples (Example commands within provided modules):**
Refer to specific scripts like `src/db/table_simulation.py` or `src/src_vibelens_ingest_parsers_kilo.py` to run specific data modeling and parsing tasks.

## 📖 Architecture and Core Modules

The system is built around several interconnected modules designed to handle distinct domains of complexity:

| Module | Responsibility | Key Files |
| :--- | :--- | :--- |
| **Tick Engine** | Manages the discrete-time advancement of the simulation and agent events. | `src/tick_engine.py` |
| **Agent Core** | Handles the high-level planning, behavior, and orchestrate actions of machine agents. | `src/agent_orchestration.py`, `src/mcp_client.py` |
| **Data Abstraction** | Connects to external providers and handles internal data processing pipelines. | `src/provider_adapter.py`, `src/src_vibelens_ingest_parsers_kilo.py` |
| **Database Simulation**| Defines simulated data structures and runtime state representation. | `src/db/table_definitions.py`, `src/db/table_simulation.py`, `src/db/table_example.py` |
| **State & Rendering** | Defines the agents/entities being simulated. | `src/skeleton_renderer.py`, `src/character_category_generator.py` |
| **Utility & Reporting** | Tools for configuration and output visualization. | `src/utils/moe_plotter.py`, `preset_config.py`, `llm_config.py` |