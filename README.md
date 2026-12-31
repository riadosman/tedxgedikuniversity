# TEDxGedik University — Event Management Platform

A web-based event management platform developed for TEDxGedik University to support event operations, attendee registration, ticket management, QR-based check-in, volunteer coordination, and administrative workflows.

The platform brings multiple event operations into one structured system, combining public-facing interfaces with authenticated staff tools and database-backed workflows.

## Project Overview

Organizing an event involves more than publishing an event page and collecting registrations.

It requires coordinating attendees, tickets, admission, volunteers, schedules, operational tasks, communications, and administrative responsibilities.

This project aims to provide a centralized platform for managing these activities through a modular web application.

## Key Features

### Event Management
- Event configuration and publication controls.
- Public event pages and content management.
- Speaker and program information workflows.
- Administrative management of event settings.

### Registration and Ticketing
- Attendee registration.
- Ticket creation and management.
- QR-based ticket validation.
- Admission and check-in workflows.
- Registration and attendance records.

### QR Check-in System
- Browser-based QR scanning.
- Mobile-friendly scanning interface.
- Ticket validation and admission status.
- Controlled check-in operations.

### Volunteer Management
- Volunteer application workflows.
- Volunteer profiles and department assignments.
- Membership and shift management.
- Briefing and attendance coordination.

### Event Operations
- Task management and dependencies.
- Operational comments and updates.
- Incident tracking.
- Runbooks and operational contact management.

### Communication Management
- Targeted announcements.
- Read receipts.
- Editable email templates.
- Notification delivery workflows.

### Administrative Tools
- Authenticated staff interfaces.
- Role-based access and permissions.
- Operational settings and workflows.
- Audit and activity records.

## Application Architecture

The platform follows a modular monolithic architecture built with Django and PostgreSQL.

Its main application modules include:

| Module | Responsibility |
|---|---|
| Core | Authentication, permissions, event settings, and audit |
| Admissions | Registration, tickets, and check-in |
| Team | Volunteer applications, departments, and shifts |
| Program | Speakers, talks, and event schedules |
| Operations | Tasks, incidents, and operational workflows |
| Communications | Announcements and email workflows |
| Documents | Private document management |
| Payments | Payment-related data and provider interface |

The application uses Django ORM, database migrations, server-rendered interfaces, and modular application boundaries.

Detailed architecture documentation:

[Application Architecture](docs/architecture/platform.md)

## Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.11+ | Main programming language |
| Django 5.2 LTS | Web framework |
| PostgreSQL 15+ | Relational database |
| Django ORM | Database access and migrations |
| HTML & CSS | User interface |
| JavaScript | Interactive frontend functionality |
| Gunicorn | Application server |
| WhiteNoise | Static file serving |
| Pytest | Automated testing |
| Playwright | Browser testing |

## Security and Data Handling

The platform incorporates security-oriented design decisions, including:

- Authentication and permission checks for staff workflows.
- Environment-based configuration for sensitive credentials.
- Protected access to private documents.
- Controlled registration and ticket workflows.
- Audit records for important operations.
- Server-side validation and database constraints.

Private organizational documents, user uploads, credentials, and production secrets are not included in this repository.

The repository contains application source code and documentation, not a public copy of private event records.

## Project Status

**Implementation in progress.**

The repository documents the implemented application architecture, development workflow, testing approach, and remaining production-readiness considerations.

Some integrations and operational capabilities remain subject to configuration and further validation.

In particular:
- No live payment provider is currently selected.
- Event publication and registration require explicit configuration and approval.
- Production readiness is evaluated through documented release checks.

See the [implementation status](docs/development/implementation-status.md) and [production readiness checklist](docs/development/production-readiness-checklist.md).

## Getting Started

### Requirements

- Python 3.11 or newer
- PostgreSQL 15 or newer
- `uv` for Python environment and dependency management

### Local Development

Start with the detailed setup guide:

[Local Development Setup](docs/development/local-setup.md)

The general workflow is:

1. Clone the repository.
2. Configure the local environment.
3. Install the pinned dependencies.
4. Configure PostgreSQL.
5. Apply Django database migrations.
6. Import approved event source data.
7. Create an organizer account.
8. Start the Django development server.

For the exact commands and configuration, follow the local setup documentation.

## Testing and Code Quality

The project includes automated quality checks and tests covering important application workflows.

The documented checks include:

- Ruff formatting and linting.
- Mypy type checking.
- Django system checks.
- Migration consistency checks.
- Pytest test suite.
- Playwright browser tests.

See:

[Testing and Code Quality](docs/development/code-quality.md)

## Documentation

The repository includes additional technical and operational documentation:

| Documentation | Description |
|---|---|
| [Platform Setup](platform/README.md) | Application overview and quick start |
| [Local Setup](docs/development/local-setup.md) | Development environment |
| [Architecture](docs/architecture/platform.md) | Application modules and design |
| [Implementation Status](docs/development/implementation-status.md) | Implementation progress |
| [Code Quality](docs/development/code-quality.md) | Testing and quality checks |
| [Production Readiness](docs/development/production-readiness-checklist.md) | Deployment readiness |
| [Admin Guide](docs/operations/admin-guide.md) | Administrative workflows |
| [Event Day Runbook](docs/event-day/runbook.md) | Operational procedures |

## Project Context

This platform was developed in the context of TEDxGedik University event organization.

It represents an effort to translate real event-management requirements into a structured software system, connecting technical development with operational needs.

The project explores how software engineering can reduce fragmented workflows and support coordination across different event responsibilities.

---

**Developed by [Riad Osman](https://github.com/riadosman)**

[Portfolio](https://riadosman.vercel.app) · [GitHub](https://github.com/riadosman)
