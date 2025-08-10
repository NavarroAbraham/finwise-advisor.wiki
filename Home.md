FinWise – Software Requirements Specification (SRS)

    Course: Proyecto Integrador 1 – ST0251-2025-2
    Team: Team 10
    Members: Abraham Navarro
    University: Universidad EAFIT – Ingeniería de Sistemas
    Version: 1.0
    Last update: 2025-08-09

1. Introduction

1.1 Product perspective

FinWise is a stand-alone web application that aggregates and analyzes personal financial data from multiple external banking APIs (via OFX-2.2).
The system is browser-based; no native mobile app is required, but push notifications are delivered through Progressive Web App (PWA) technology.

System context diagram

<img width="2660" height="2328" alt="image" src="https://github.com/user-attachments/assets/20ae4781-03e7-4207-b912-4d103d8686b7" />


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

1.4 Limitations

    Regulatory policies: PCI-DSS for card data, GDPR for EU users.
    Hardware limitations: 2 vCPU / 2 GB RAM baseline per container.
    Interfaces: Only banks exposing OFX-2.2 or PSD2-compliant APIs.
    Audit functions: All transactions immutable after 24 h.
    Security: All data encrypted at rest (AES-256) and in transit (TLS 1.3).
    Safety: No medical or investment advice—pure informational.

2. References

    ISO/IEC/IEEE 29148:2018 – Systems and software engineering—Life cycle processes—Requirements engineering.
    OFX 2.2 Specification – Open Financial Exchange.
    OWASP Top 10 2021 – Security guidelines.
    WCAG 2.1 – Web Content Accessibility Guidelines.

3. Specific requirements

3.1 Functional requirements

| ID       | Requirement                                                                                |
| -------- | ------------------------------------------------------------------------------------------ |
| **FR01** | The system SHALL allow a user to register with email & password.                           |
| **FR02** | The system SHALL authenticate users via OAuth2 within 5 s under normal load.               |
| **FR03** | The system SHALL import transaction records from linked banks using OFX-2.2.               |
| **FR04** | The system SHALL classify each imported transaction into a default category within 3 s.    |
| **FR05** | The system SHALL let users create, edit, and delete monthly budgets per category.          |
| **FR06** | The system SHALL track spend against each category in real time.                           |
| **FR07** | IF spend ≥ 80 % of budget THEN the system SHALL send a push notification within 5 min.     |
| **FR08** | The system SHALL allow users to create savings goals specifying amount & target date.      |
| **FR09** | After goal creation, the system SHALL compute the required weekly contribution within 1 s. |
| **FR10** | The system SHALL display goal progress as a percentage within 2 s of page load.            |
| **FR11** | The system SHALL autonomously monitor upcoming bill-due dates.                             |
| **FR12** | IF bill due ≤ 3 days THEN the system SHALL send a reminder within 1 h.                     |
| **FR13** | The user SHALL be able to snooze any reminder within 1 s.                                  |
| **FR14** | The system SHALL export transaction or budget data to CSV or PDF.                          |
| **FR15** | The system SHALL allow users to manually add or edit transactions.                         |
| **FR16** | The system SHALL provide a conversational chatbot to explain financial concepts.           |
| **FR17** | The system SHALL support multi-currency accounts.                                          |
| **FR18** | The system SHALL enforce role-based access control (user vs. admin).                       |
| **FR19** | The system SHALL log all authentication events for auditing.                               |
| **FR20** | The system SHALL support dark/light mode toggle.                                           |

3.2 Usability requirements

| ID       | Requirement                                                                                 |
| -------- | ------------------------------------------------------------------------------------------- |
| **UR01** | 90 % of first-time users SHALL complete onboarding in ≤ 5 minutes (measured via analytics). |
| **UR02** | The interface SHALL be navigable using only the keyboard (WCAG 2.1).                        |
| **UR03** | All text SHALL be readable at 200 % zoom without horizontal scrolling.                      |
| **UR04** | The system SHALL provide contextual help tooltips for every form field.                     |
| **UR05** | The average task-completion time for “create a budget” SHALL be ≤ 30 s (usability testing). |

3.3 Logical database requirements

| ID        | Requirement                                                                                                |
| --------- | ---------------------------------------------------------------------------------------------------------- |
| **DBR01** | Transaction records SHALL include: id, user\_id, amount, currency, date, merchant, category\_id, bank\_id. |
| **DBR02** | Budget records SHALL include: id, user\_id, category\_id, month, limit\_amount, spent\_amount.             |
| **DBR03** | Savings-goal records SHALL include: id, user\_id, title, target\_amount, current\_amount, target\_date.    |
| **DBR04** | All monetary fields SHALL use DECIMAL(13,2) to avoid floating-point errors.                                |
| **DBR05** | Referential integrity: ON DELETE CASCADE from user → transactions, budgets, goals.                         |

3.4 Constraints

| ID       | Constraint                                                                                        |
| -------- | ------------------------------------------------------------------------------------------------- |
| **CR01** | The backend SHALL be deployable as a Docker container ≤ 200 MB.                                   |
| **CR02** | The system SHALL support only banks exposing OFX-2.2 or PSD2 APIs.                                |
| **CR03** | Maximum page load time SHALL be ≤ 2 s on 3G networks (performance budget).                        |
| **CR04** | All user passwords SHALL comply with NIST SP-800-63B guidelines (≥8 chars, no composition rules). |
| **CR05** | The system SHALL operate 99.5 % of the time each month (SLA).                                     |
