# Sonatrach PMT Management – Frontend

[![TypeScript](https://img.shields.io/badge/Language-TypeScript-blue.svg)](https://www.typescriptlang.org/)
[![Next.js](https://img.shields.io/badge/Framework-Next.js-black.svg)](https://nextjs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](#license)

## Overview

This repository provides the **frontend** for the *Sonatrach PMT (Project Management Tool) Management* system, built with **Next.js** and **TypeScript**. The application aims to offer user interfaces for managing project workflows, tracking tasks, and facilitating team collaboration.

**Key technologies:**

- **Next.js** – React-based framework for server-side rendering and static generation  
- **TypeScript** – For type-safe development  
- **CSS Modules or Global CSS** – For styling (depending on usage within `app/`)  
- **Public assets** – Served from the `public/` directory  

## Repository Structure

```
.
├── app/              # Core application source code (pages, components, layouts)
├── public/           # Static assets (images, fonts, etc.)
├── next.config.mjs   # Next.js configuration
├── package.json      # Project metadata and dependencies
├── package-lock.json # Dependency lock file
├── tsconfig.json     # TypeScript configuration
└── .gitignore        # Files and folders to ignore in version control
```

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v16 or higher recommended)  
- [npm](https://www.npmjs.com/) (v8 or higher preferred)  

### Installation

```bash
git clone https://github.com/mohaa2003/sonatrachPmtManagment-frontend.git
cd sonatrachPmtManagment-frontend
npm install
```

### Running in Development Mode

```bash
npm run dev
```

This will start the development server, typically available at `http://localhost:3000`.

### Building for Production

```bash
npm run build
npm start
```

Or, for deployment to platforms like Vercel or Netlify:

```bash
npm run build
npm run start
```

## Configuration

Configuration options can be specified in `next.config.mjs`. Example:

```js
/** @type {import('next').NextConfig} */
const nextConfig = {
  reactStrictMode: true,
  // Add future config settings here, e.g.:
  // env: { SERVER_URL: process.env.SERVER_URL },
  // rewrites, redirects, headers, trailingSlash, etc.
};

export default nextConfig;
```

## Contributing

Contributions are welcome!  

1. Fork the project  
2. Create a branch (`git checkout -b feature/my-feature`)  
3. Commit your changes (`git commit -m "Add feature"`)  
4. Push (`git push origin feature/my-feature`)  
5. Open a Pull Request  

Please follow conventional commit messages and ensure your changes are documented.

## License

Distributed under the **MIT License**. See `LICENSE` file for more details.

---

### Notes

Since this project is still in early development, it’s recommended to expand this README with:

- Project goals and user stories  
- Setup guidelines for environment variables  
- Testing instructions (e.g., Jest, Playwright)  
- Deployment details per environment  

---
