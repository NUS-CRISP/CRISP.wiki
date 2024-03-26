## Getting Started

Welcome to the CRISP (Classroom Repository Interaction and Status Platform) developer guide. We appreciate your interest in contributing to our project! This guide will help you get started with setting up the project, making changes, and submitting those changes for review.

## Requirements

Before you begin, make sure you have the following installed:

- **Git**: For version control
- **Node.js**: JavaScript runtime (use Node 18 LTS or later)
- **npm** or **Yarn**: Package manager to install dependencies
- **MongoDB**: Our chosen database

Familiarize yourself with the technologies we use:

- **Git** and **GitHub**
- **Node.js**
- **TypeScript**
- **MongoDB**
- **Next.js (TypeScript)**

## Repo Structure

The CRISP repo is structured as follows:

- **/multi-git-dashboard**: Contains the source code for the CRISP web application.
- **/backend**: Contains the server-side code that provides APIs and interacts with databases.

## Environment Setup

Setup the env files for both the [backend](https://github.com/NUS-CRISP/CRISP/blob/main/multi-git-dashboard/.env.example) and the [frontend](https://github.com/NUS-CRISP/CRISP/blob/main/backend/.env.example).

### Frontend:

- **GITHUB_APP_ID**: Steps [Here](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/authenticating-as-a-github-app-installation)
- **GITHUB_APP_PRIVATE_KEY**: Same as **GITHUB_APP_ID**
- **GITHUB_APP_INSTALLATION_ID**: Same as **GITHUB_APP_ID**
- **MONGODB_URI**: URI of mongodb server
- **PORT**: Port number
- **RUN_JOB_NOW**: 
- **NEXTAUTH_SECRET**: 
- **NEXTAUTH_TOKEN_HEADER**: 
- **GOOGLE_CLIENT_EMAIL**: 
- **GOOGLE_PRIVATE_KEY**: 

