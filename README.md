<div align="center">

![Autonomous HR Assistant Hero](./docs/assets/hero.png)

# 🚀 Autonomous HR Assistant

### **An Intelligent, AI-Powered Human Resources Management System**
*Streamline HR operations at Agentic Technologies with MCP integration and automated workflows.*

[![GitHub Stars](https://img.shields.io/github/stars/Sindhura942/AutonomousHRAssistant?style=for-the-badge)](https://github.com/Sindhura942/AutonomousHRAssistant/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/Sindhura942/AutonomousHRAssistant?style=for-the-badge)](https://github.com/Sindhura942/AutonomousHRAssistant/network/members)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

---

## 📺 Live Demo

![Autonomous HR Demo](./docs/assets/demo.webp)

---

</div>

## 🎯 Overview

**Autonomous HR Assistant** is a state-of-the-art HR management system built using the **Model Context Protocol (MCP)**. Designed for **Agentic Technologies**, it allows AI agents to handle the heavy lifting of HR operations—from onboarding and culture-focused introductory meetings to leave management and support ticketing.

This project demonstrates the power of agentic workflows in transforming enterprise operations into high-efficiency, automated systems.

---

## ✨ Core Features

### 👥 Employee Management
- **Intelligent Onboarding**: Seamlessly register employees and automate manager assignments.
- **Introductory Meetings**: **[NEW]** Automatically schedule sessions between new hires and managers to discuss culture, goals, and expectations.
- **Deep Directory**: Search and retrieve comprehensive employee data instantly.

### 📅 Smart Coordination
- **Meeting Manager**: Schedule, reschedule, or cancel meetings with AI-driven conflict resolution.
- **Leave Self-Service**: Check balances, apply for leaves, and track history in real-time.

### 🎫 Support & Issue Tracking
- **Automated Ticketing**: Raise tickets for equipment (Laptops, IDs) or HR support.
- **Workflow Management**: Update ticket statuses and track resolutions efficiently.

### 📧 Communication Hub
- **Professional Notifications**: Automated HTML/Plain-text emails for all HR events.
- **Secure Integration**: SMTP-ready with mandatory TLS encryption.

---

## 🏗️ Architecture

```mermaid
graph TD
    Client[Claude Desktop / AI Agent] -->|JSON-RPC| MCP[MCP Server]
    MCP -->|Tools| Managers[HR Service Layer]
    Managers -->|Data| DB[(In-Memory Database)]
    Managers -->|Mail| SMTP[Secure SMTP Server]
    
    subgraph "HR Service Layer"
        EM[EmployeeManager]
        LM[LeaveManager]
        MM[MeetingManager]
        TM[TicketManager]
        ES[EmailSender]
    end
```

---

## 🚀 Quick Start

### 1. Prerequisites
- **Python 3.10+**
- **[uv](https://github.com/astral-sh/uv)** (Recommended high-performance package manager)

### 2. Installation
```bash
# Clone the repository
git clone https://github.com/Sindhura942/AutonomousHRAssistant.git
cd AutonomousHRAssistant

# Install dependencies using uv
uv sync
```

### 3. Environment Configuration
Create a `.env` file in the root directory:
```env
CB_EMAIL="your-email@gmail.com"
CB_EMAIL_PWD="your-app-specific-password"
```

---

## 🔌 Connecting to Claude Desktop

Add this configuration to your `claude_desktop_config.json` to start using the assistant:

```json
{
  "mcpServers": {
    "autonomous-hr": {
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

> [!NOTE]
> Ensure the paths are absolute and point to your local installation directory.

---

## 🛠️ Available Tools (13 Core Capabilities)

| Category | Tool | Description |
| :--- | :--- | :--- |
| **Onboarding** | `schedule_introductory_meeting` | **New:** Arrange Culture & Goals session |
| | `add_employee` | Register new hires |
| **Directory** | `get_employee_details` | Search employee profiles |
| **Meetings** | `schedule_meeting` | Create calendar events |
| | `get_meetings` | List upcoming sessions |
| | `cancel_meeting` | Remove scheduled meetings |
| **Leaves** | `apply_leave` | Submit leave requests |
| | `get_employee_leave_balance` | View remaining days |
| | `get_leave_history` | Audit trail of absences |
| **Tickets** | `create_ticket` | Raise support/equipment requests |
| | `list_tickets` | Filter and view tickets |
| | `update_ticket_status` | Manage resolution workflow |
| **Comms** | `send_email` | Send automated notifications |

---

<div align="center">

### ⭐ Support the Project
If you find this project helpful, please give it a star on **[GitHub](https://github.com/Sindhura942/AutonomousHRAssistant)**!

**[Report Issue](https://github.com/Sindhura942/AutonomousHRAssistant/issues)** • **[Request Feature](https://github.com/Sindhura942/AutonomousHRAssistant/issues)**

**Made with ❤️ by Sindhura Mulpuri**

</div>
