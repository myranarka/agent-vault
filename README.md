# agent-vault

A framework for orchestrating intelligent agents, managing knowledge bases, and handling complex authentication workflows.

## Overview

`agent-vault` is a comprehensive system designed to manage the lifecycle of sophisticated intelligent agents. It provides the necessary infrastructure to orchestrate complex tasks, manage dynamic knowledge bases, define intelligent subagent patterns, and enforce robust, multi-faceted authentication protocols for secure operations.

The framework integrates advanced AI provider interfaces with structured data management (JSON files), allowing users to define jobs, configure tooling, handle conversations, and present interactive interfaces for agent interaction and task monitoring.

## Features

*   **Intelligent Agent Orchestration:** Defines patterns for managing and coordinating multiple intelligent agents (`src/subagents_pattern.ts`).
*   **Knowledge Base Management:** Securely manages and accesses knowledge through structured data (e.g., `packages_data.json`, `src/core/knowledge_base.ts`).
*   **Complex Authentication Workflows:** Implements sophisticated logic for handling user sessions, permissions, and multi-stage authentication flows (`src/auth/authentication_tests.ts`).
*   **AI Provider Integration:** Seamlessly integrates with various AI providers using a standardized interface (`src/ai_provider.ts`).
*   **Data and Job Tracking:** Manages metadata for agent jobs and system configurations, ensuring traceability (`job_metadata.json`, `src/core/tool_converter.ts`).
*   **Interactive UI Components:** Provides reusable components for user interaction, such as sidebar reordering and interactive cards (`src/ui/*`).
*   **Conversational Routing:** Manages the flow of agent conversations and task item grouping (`src/core/conversations_routes.ts`, `src/calendar_task_item_grouping.ts`).

## Setup

### Prerequisites

*   Node.js (LTS version recommended)
*   npm or Yarn

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/myranarka/agent-vault.git
    cd agent-vault
    ```

2.  Install dependencies:
    ```bash
    npm install
    ```

3.  (Optional) Configure environment variables if external services are required (check `rclone_docker_config.json` for related setup details).

### Running the Application

The framework is primarily composed of TypeScript logic, configuration files, and UI components. To run the full orchestration engine or development environment, consult the main application entry point (if defined) and setup instructions within the source directory.

## File Structure Highlights

*   **`src/core/`**: Contains the core logic for knowledge base management (`knowledge_base.ts`), tool conversion (`tool_converter.ts`), session management (`all_session_nodes.ts`), and conversational routing (`conversations_routes.ts`).
*   **`src/auth/`**: Handles all related authentication procedures and testing flows.
*   **`src/ai_provider.ts`**: The abstraction layer for interacting with different AI models.
*   **`src/ui/`**: Contains reusable React/TSX components for the user interface (e.g., `hover_card.tsx`, `checkbox_list.tsx`).
*   **`*.json` Files**: Stores system configurations, job metadata, and package data necessary for agent operation.