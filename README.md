# RentManager: A Property Management System

RentManager is a comprehensive system designed to streamline rental property management for property owners and managers. It replaces cumbersome manual records with a modern, web-based platform, simplifying everything from property listing and rent collection to financial reporting and tenant management.

## Key Features

- **Public Property Listings:** Showcase vacant properties to the public.
- **Admin Interface:** Allow property owners to register and manage their listings.
- **Online Payments:** Collect rent and utility payments (e.g., garbage fees, water bills) seamlessly through Paystack.
- **Lease Management:** Handle leasing agreements and security deposit refunds.
- **Visual Property Dashboard:** View all property units and their real-time payment status at a glance.
- **Automated Reporting:** Generate insightful reports on rent payments, collections, and other key metrics for auditing, tax purposes, or business analysis.
- **Data Visualization:** Visualize statistics on an intuitive dashboard.

## Tech Stack

| Category | Technology |
| :--- | :--- |
| **Backend** | Python (Django) |
| **Frontend** | Next.js (React), Tailwind CSS, shadcn/ui |
| **Database** | PostgreSQL |
| **Authentication** | Supabase |
| **Payments** | Paystack |
| **File Storage** | Cloudinary |

## Development Tools

- **AI Assistance:** Gemini CLI, Trae
- **Code Review:** Code Rabbit

## AI Integration Strategy

This project leverages Large Language Model (LLM) agents to accelerate development. Our strategy includes:

- **Scaffolding & Development:** Using AI to generate the initial project structure, provide code suggestions, debug errors, and implement core features like authentication.
- **Context-Aware Frontend Development:** We generate an OpenAPI specification from the Django backend APIs (using `drf-spectacular`) to provide precise context for building and integrating the frontend.
- **Automation:** We employ AI build agents to write unit tests, seed the database, and maintain documentation.
- **Containerization:** Once the core application is complete, it will be containerized using Docker.