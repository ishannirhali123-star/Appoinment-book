# AI-Powered Appointment Booking Automation

An n8n-based appointment booking automation that integrates Google Calendar, Supabase, and WhatsApp to streamline appointment management and customer communication.

Built by **Gamma Digital Solutions**.

## Overview

Managing appointments manually can lead to missed bookings, scheduling conflicts, delayed confirmations, and inefficient communication.

This workflow aims to automate the appointment management process by connecting different services into a single automated system.

## Features

- **Availability Checking:** Checks calendar availability before scheduling appointments.
- **Appointment Booking:** Creates appointments in Google Calendar.
- **Booking Management:** Retrieves existing bookings.
- **Rescheduling:** Handles requests to change appointment timings.
- **Cancellation:** Supports appointment cancellation.
- **Customer Management:** Stores and retrieves customer information using Supabase.
- **WhatsApp Notifications:** Sends booking-related messages through the WhatsApp Business API.
- **Call Logging:** Stores relevant call and interaction information.

## Technology Stack

| Technology          | Purpose                               |
| ------------------- | ------------------------------------- |
| n8n                 | Workflow automation and orchestration |
| Google Calendar API | Appointment scheduling                |
| Supabase            | Database and customer records         |
| WhatsApp Cloud API  | Customer notifications                |

## Workflow Architecture

The automation connects the following services:

1. Incoming request or webhook trigger.
2. Customer information processing.
3. Appointment availability verification.
4. Booking, rescheduling, or cancellation processing.
5. Google Calendar synchronization.
6. Customer data management in Supabase.
7. WhatsApp communication and interaction logging.

## Repository Structure

```text
gamma-appointment-automation/
│
├── workflows/
│   └── appointment-booking.json
│
├── documentation/
│   └── setup-guide.md
│
├── screenshots/
│   └── workflow-overview.png
│
├── .env.example
├── .gitignore
├── LICENSE
└── README.md
```

## Getting Started

### Prerequisites

Before importing the workflow, you need:

- An n8n instance.
- A Google Cloud project with Google Calendar API access.
- A Supabase project.
- A Meta Developer account with WhatsApp Cloud API access.

### Installation

1. Clone or download this repository.
2. Open your n8n instance.
3. Import the workflow JSON file.
4. Configure the required credentials.
5. Update the placeholder configuration values.
6. Configure your Supabase database and required tables.
7. Set up your WhatsApp Cloud API credentials.
8. Configure the incoming webhook and test the workflow.

**Important:** The exported workflow does not replace the need to configure your own API credentials and service connections.

## Configuration

Replace the placeholder values in the workflow with your own configuration:

- Google Calendar ID
- Supabase project URL
- Supabase tenant ID
- WhatsApp Phone Number ID
- Required n8n credentials

Never commit API keys, access tokens, passwords, private URLs, or customer information to a public repository.

## Security Notice

**Development status: Experimental**

This project is still under development.

Before using it in a multi-tenant production environment, tenant isolation and authorization must be properly implemented and tested.

In particular:

- Database queries must enforce tenant-level access restrictions.
- Tenant identity must come from a trusted and verified source.
- Customer and appointment operations must verify authorization.
- Credentials must be stored securely in n8n.

Do not use this workflow with real customer data in a production environment until these security requirements have been addressed.

## Limitations

- Requires individual configuration of external services.
- Requires valid API credentials and permissions.
- Has not been independently security-audited.
- Production readiness has not been established.

## Contributing

Contributions, suggestions, and improvements are welcome.

If you find an issue or have an idea to improve the workflow, feel free to open an issue or submit a pull request.

## License

See the [LICENSE](LICENSE) file for licensing information.

## Developed By

**Gamma Digital Solutions**

Building automation systems that help businesses streamline operations and improve efficiency.

GitHub: [https://github.com/ishannirhali123-star](https://github.com/ishannirhali123-star)
