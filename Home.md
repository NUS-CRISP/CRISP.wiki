## Getting Started

Welcome to the CRISP (Classroom Repository Interaction and Status Platform) developer guide. We appreciate your interest in contributing to our project! This guide will help you get started with setting up the project, making changes, and submitting those changes for review.

## Requirements

Before you begin, make sure you have the following installed:

- **Git**: For version control
- **Node.js**: JavaScript runtime (use Node 18 LTS or later)
- **npm** or **Yarn**: Package manager to install dependencies
- **MongoDB**: Our chosen database
- **Docker**: Container to build and deploy app quickly

Familiarize yourself with the technologies we use:

- **Git** and **GitHub**
- **Node.js**
- **TypeScript**
- **MongoDB**
- **Next.js (TypeScript)**
- **Docker**

## Repo Structure

The CRISP repo is structured as follows:

- **/multi-git-dashboard**: Contains the source code for the CRISP web application.
- **/backend**: Contains the server-side code that provides APIs and interacts with databases.

## Environment Setup

Setup the env files for both the [backend](https://github.com/NUS-CRISP/CRISP/blob/main/multi-git-dashboard/.env.example) and the [frontend](https://github.com/NUS-CRISP/CRISP/blob/main/backend/.env.example).

### Frontend:

- **GITHUB_APP_ID**: Steps [here](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/authenticating-as-a-github-app-installation)
- **GITHUB_APP_PRIVATE_KEY**: Same as **GITHUB_APP_ID**
- **MONGODB_URI**: URI of mongodb server
- **NEXTAUTH_SECRET**: Steps [here](https://next-auth.js.org/configuration/options)
- **NEXTAUTH_URL**: URL of frontend

### Backend:

- **GITHUB_APP_ID**: Steps [here](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/authenticating-as-a-github-app-installation)
- **GITHUB_APP_PRIVATE_KEY**: Same as **GITHUB_APP_ID**
- **GITHUB_APP_INSTALLATION_ID**: Same as **GITHUB_APP_ID**
- **MONGODB_URI**: URI of mongodb server
- **PORT**: Port number
- **RUN_JOB_NOW**: Boolean value to run git hub job
- **NEXTAUTH_SECRET**: Steps [here](https://next-auth.js.org/configuration/options)
- **NEXTAUTH_TOKEN_HEADER**: String for token header, e.g. "next-auth.session-token" 
- **GOOGLE_CLIENT_EMAIL**: Email of service account used to obtain Google Sheets Data
- **GOOGLE_PRIVATE_KEY**: Steps [here](https://cloud.google.com/iam/docs/keys-create-delete)
- **FRONTEND_URI**: URI of frontend (same as **NEXTAUTH_URL** in Frontend env file)
- **CLIENT_ID**: Obtain from creating a OAuth 2.0 application on Atlassian Developer Console
- **CLIENT_SECRET**: Same as **CLIENT_ID**
