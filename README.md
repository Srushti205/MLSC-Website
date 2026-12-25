# MLSC Club Website

Official website repository of the **Microsoft Learn Student Club (MLSC), Cummins College of Engineering for Women, Pune – 2025–26**.

This project aims to establish a central digital platform for the club, showcasing its activities, events, technical initiatives, and opportunities for student participation.

## Overview

The website is built using a frontend-first architecture, with a React-based frontend and an Express backend scaffold designed for future expansion.

It is structured to support collaborative development, making it easier for club members to contribute, maintain, and extend the platform.

## Tech Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| Vite | Development server and build tool |
| Tailwind CSS | Styling and responsive UI |
| React Router | Client-side routing |
| Node.js | JavaScript runtime |
| Express.js | Backend scaffold |

## Project Structure

```text
mlsc-website/
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── package.json
│   └── ...
│
├── setup.sh
├── setup.ps1
├── run.sh
├── run.ps1
└── README.md
```

## Getting Started

Follow these steps to set up the project locally.

### Prerequisites

Make sure you have installed:

- Node.js (LTS version recommended)
- npm
- Git

### 1. Clone the repository

```bash
git clone <repository-url>
cd <repository-folder>
```

### 2. Run the setup script

**macOS / Linux**

```bash
chmod +x setup.sh
./setup.sh
```

**Windows PowerShell**

```powershell
.\setup.ps1
```

### 3. Start the development environment

After completing the setup:

**macOS / Linux**

```bash
./run.sh
```

**Windows PowerShell**

```powershell
.\run.ps1
```

The scripts handle dependency installation, environment placeholder creation, and starting the available development servers.

## Environment Configuration

Environment files are created automatically if they do not already exist.

If additional configuration is required, refer to the respective `.env` files in the frontend and backend directories.

**Note:** Never commit API keys, passwords, tokens, or other sensitive credentials.

## Contributing

Contributions from MLSC members are welcome!

To contribute:

1. Fork the repository or create a branch from the main development branch.
2. Make your changes.
3. Test your changes locally.
4. Commit your changes with a descriptive commit message.
5. Open a Pull Request explaining your contribution.

For major changes, open an issue first to discuss the proposed implementation.

## Development Guidelines

- Follow the existing project structure.
- Write clean, readable, and reusable code.
- Maintain consistent UI styling.
- Test changes before submitting a Pull Request.
- Avoid committing unnecessary files or sensitive information.

## Acknowledgements

Developed and maintained by the **MLSC Web Development Team, Cummins College of Engineering for Women, Pune**.

Built collaboratively by students to strengthen the club's digital presence and technical community.
