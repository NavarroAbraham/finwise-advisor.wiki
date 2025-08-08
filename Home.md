FinWise – Software Requirements Specification (SRS)

    Course: Proyecto Integrador 1 – ST0251-2025-2
    Team: Team 10
    Members: Abraham Navarro
    University: Universidad EAFIT – Ingeniería de Sistemas
    Version: 1.0
    Last update: 2025-08-08

1. Introduction
1.1 Product perspective
FinWise is a stand-alone web application that aggregates and analyzes personal financial data from multiple external banking APIs (via OFX-2.2).
The system is browser-based; no native mobile app is required, but push notifications are delivered through Progressive Web App (PWA) technology.

System context diagram

| Interface                     | Description                                                  |
| ----------------------------- | ------------------------------------------------------------ |
| **System interfaces**         | REST endpoints exposed by the backend (FastAPI).             |
| **User interfaces**           | Responsive web UI (React + PWA).                             |
| **Hardware interfaces**       | Standard x86-64 server (Linux) or Windows server.            |
| **Software interfaces**       | Python 3.11, Node 20+, PostgreSQL 15, Redis (caching).       |
| **Communications interfaces** | HTTPS (TLS 1.3), Web Push protocol for notifications.        |
| **Memory**                    | Minimum 2 GB RAM per container; auto-scale in K8s.           |
| **Operations**                | Docker containers orchestrated via GitHub Actions → AWS ECS. |
| **Site adaptation**           | Environment variables for bank endpoints & SMTP settings.    |

1.2 Product functions

    Secure user authentication (OAuth2 / magic-link).
    Automatic import & categorization of bank transactions.
    Real-time budget tracking with configurable categories.
    Smart savings goal planner (weekly contribution calculator).
    Bill-due reminders sent 3 days in advance.
    Conversational financial coaching (chatbot).
    Responsive dashboard (desktop, tablet, mobile).
    Data export (CSV, PDF).

1.3 User characteristics
| Persona                 | Age   | Tech level | Pain points                                              |
| ----------------------- | ----- | ---------- | -------------------------------------------------------- |
| Young professionals     | 25-35 | Medium     | “I don’t know where my money goes.”                      |
| Young couples           | 25-35 | Medium     | “We want to save but always fall short.”                 |
| Freelancers / creatives | 22-40 | High       | “Investing scares me; I need guidance without judgment.” |

Accessibility: WCAG 2.1 AA compliant; supports screen readers and keyboard navigation.
