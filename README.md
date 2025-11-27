# Data Weaver

A complete framework for orchestrating data fetching, geometric modeling, and integrated agent-driven workflows through dynamic channels.

Data Weaver is a comprehensive system designed to unify disparate operations into cohesive, agent-driven workflows. It provides a foundation for dynamically fetching data, modeling complex geometric structures, and running integrated workflows via diverse communication channels.

## Features

*   **Dynamic Data Fetching:** Advanced capabilities for orchestrating data retrieval via dedicated channel data fetchers and internal API routes.
*   **Geometric Modeling:** Core functionality for building and managing geometric structures (e.g., DXF) using dedicated builder services.
*   **Agent-Driven Workflows:** Integration of agent capabilities managed through structured definitions (`rule_definition.ts`) and prompt handling, enabling automated task execution.
*   **Channel Orchestration:** Mechanism to connect various workflows through dynamic communication channels, facilitating cross-system communication.
*   **State and Configuration Management:** Centralized storage for runtime state, organizational settings, and terminal store information.
*   **Schema & Indexing:** Built-in utilities for schema generation, database management, and vector indexing (via `vector_index_api.ts`).
*   **Server Capabilities:** Services implemented for broadcasting data, managing API tasks, and serving custom models.

## Installation

To set up and run the Data Weaver framework, follow these steps:

1.  **Prerequisites:** Ensure you have a suitable Node.js or TypeScript environment configured.
2.  **Clone the Repository:**
    ```bash
    git clone https://github.com/sherfries129/data-weaver.git
    cd data-weaver
    ```
3.  **Install Dependencies:**
    ```bash
    npm install
    # or yarn install
    ```
4.  **Compile and Run:**
    Build the TypeScript modules and execute the main workflow handlers or service entry points as defined in the project structure. Refer to the `technical_specification.txt` for deep operational constraints.

## Getting Started

The framework relies on tightly integrated components for data flow and geometric handling. Core orchestration involves linking data fetching, defining geometric targets, and spawning agent tasks through the installed modules.

### Workflow Overview

1.  **Data & Channel Ingestion:** Utilize the data fetcher modules (`src/data_fetcher.ts`, `src/channel_data_fetcher.ts`) to inject required data through various dynamic channels, managed by the broadcast and service layers.
2.  **Geometric Transformation:** Implement the `dxf_geometry_builder.ts` to translate fetched data into structural geometric models.
3.  **Agent Execution:** Define operational rules and compile models to spawn integrated agent tasks and actions.
4.  **State Persistence:** All runtime variables, configurations, and results are managed and stored within the `runtime_store.ts` and associated service modules (`src/org_settings_service.ts`).

For specific endpoint interactions or CLI usage, review the files within the `src/` directory and related command files.