<div align="center">

![Agentic Technologies Hero](./docs/assets/hero.png)

# 🚀 Agentic Technologies Assistant

### **An Intelligent, AI-Powered Human Resources Management System**
*Streamline HR operations at Agentic Technologies with MCP integration and automated workflows.*

[![MCP Protocol](https://img.shields.io/badge/MCP-2025.11.25-6366f1?style=for-the-badge)](https://modelcontextprotocol.io)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776ab?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Claude Optimized](https://img.shields.io/badge/Claude-Optimized-D97706?style=for-the-badge&logo=anthropic&logoColor=white)](https://claude.ai)

---

## 📺 Live Demo

![Agentic Technologies Demo](./docs/assets/demo.webp)

---

</div>

## 🎯 Overview

**Agentic Technologies Assistant** is a cutting-edge HR management system built on the **Model Context Protocol (MCP)**. It empowers AI agents (like Claude) to perform complex HR tasks autonomously—from onboarding new hires and scheduling introductory meetings to managing leaves and support tickets.

Built for the futuristic culture of **Agentic Technologies**, it transforms traditional HR into a seamless, intelligent experience.

---

## ✨ Core Features

### 👥 Employee Management
- **Smart Onboarding**: Automatically register employees and assign managers.
- **Deep Search**: Instantly retrieve detailed employee profiles by name or ID.
- **Org Hierarchy**: Maintain and query reporting structures effortlessly.

### 📅 Meeting & Leave Coordination
- **Introductory Meetings**: **[NEW]** Automatically arrange meetings between new hires and managers to discuss responsibilities, expectations, and company culture.
- **Intelligent Scheduling**: Create, update, or cancel meetings with AI-driven conflict resolution.
- **Leave Self-Service**: Check balances, apply for leave, and view history in seconds.

### 🎫 Ticket & Support Desk
- **Automated Issue Tracking**: Create and manage HR support tickets for equipment or policy queries.
- **Status Monitoring**: Real-time updates on ticket progress and resolutions.

### 📧 Communication Hub
- **Rich Notifications**: Send professional HTML emails for onboarding, announcements, and alerts.
- **Secure Delivery**: Integrated with SMTP (Gmail optimized) with full TLS support.

---

## 🏗️ Architecture

```mermaid
graph TD
    Client[Claude Desktop / IDE] -->|JSON-RPC| MCP[MCP Server]
    MCP -->|Tools| Managers[HR Managers]
    Managers -->|Data| DB[(HR Database)]
    Managers -->|Mail| SMTP[Gmail SMTP]
    
    subgraph "HR Managers"
        EM[EmployeeManager]
        LM[LeaveManager]
        MM[MeetingManager]
        TM[TicketManager]
    end
```

---

## 🚀 Quick Start

### 1. Prerequisites
- [Python 3.10+](https://www.python.org/)
- [uv](https://github.com/astral-sh/uv) (Recommended for package management)

### 2. Installation
```bash
# Clone the repository
git clone https://github.com/yourusername/agentic-technologies-assistant.git
cd agentic-technologies-assistant

# Setup virtual environment and install dependencies
uv sync
```

### 3. Environment Setup
Create a `.env` file in the root directory:
```env
CB_EMAIL="your-email@gmail.com"
CB_EMAIL_PWD="your-app-password"
```

---

## 🔌 Connecting to Claude Desktop

To use this assistant with **Claude Desktop**, add the following configuration to your `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "agentic-technologies": {
      "command": "/Users/sindhuram/Downloads/Agentic_HR_Assistant/.venv/bin/python",
      "args": [
        "/Users/sindhuram/Downloads/Agentic_HR_Assistant/server.py"
      ],
      "env": {
        "CB_EMAIL": "your-email@gmail.com",
        "CB_EMAIL_PWD": "your-app-password"
      }
    }
  }
}
```

> [!TIP]
> Make sure to use the absolute path to your `.venv/bin/python` and `server.py` file.

---

## 🛠️ Available Tools (13)

| Category | Tool | Description |
| :--- | :--- | :--- |
| **Employees** | `add_employee` | Register a new team member |
| | `get_employee_details` | Fetch comprehensive employee info |
| **Leaves** | `apply_leave` | Process a new leave request |
| | `get_employee_leave_balance` | Check remaining leave days |
| | `get_leave_history` | View historical leave records |
| **Meetings** | `schedule_introductory_meeting` | **[NEW]** Setup a Culture & Expectations session |
| | `schedule_meeting` | Create a new calendar event |
| | `cancel_meeting` | Remove a scheduled meeting |
| | `get_meetings` | List upcoming meetings for an employee |
| **Tickets** | `create_ticket` | Log a support or equipment request |
| | `list_tickets` | View tickets with status filtering |
| | `update_ticket_status` | Advance ticket through workflow |
| **Comms** | `send_email` | Send rich HTML or plain text emails |

---

## 🔐 Security & Compliance

- **Encrypted Comms**: All email transmissions use mandatory TLS encryption.
- **Environment Isolation**: Sensitive credentials are never hardcoded, using `.env` or system variables.
- **Validated Inputs**: Robust Pydantic-based validation for all tool inputs.

---

<div align="center">

### ⭐ Star us on GitHub if you like this project!

**[Documentation](./docs)** • **[Report Bug](https://github.com/yourusername/agentic-technologies-assistant/issues)** • **[Request Feature](https://github.com/yourusername/agentic-technologies-assistant/issues)**

**Made with ❤️ by the Agentic Technologies Team**

</div>
