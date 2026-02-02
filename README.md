# Strapi Local Development Project

This repository contains a local-only Strapi application intended for development and testing. It uses SQLite as the database to keep the setup lightweight, fast, and easy to manage during local development.

---

## Getting Started

Follow the steps below to set up and run the project on your local machine.

---

## Prerequisites

Ensure the following are installed before proceeding:

- **Node.js**: v20.0.0 or higher  
  - Supported versions: v20.x, v22.x, v24.x  
  - Note: The current configuration also works with v25.x
- **npm**: v6.0.0

---

## Installation

### Clone the repository
```bash
git clone <your-repo-url>
cd <project-folder>

## Configuration

The application uses a .env file for environment configuration. A default setup is already provided for local usage.

## Running the Application

Start the development server with hot reload enabled:
```bash
npm run dev

  -Access the application at:

    -Admin Panel: http://localhost:1337/admin