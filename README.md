# sabat-web
sabat v0
# React Project Installation Guide

This guide explains how to install, run, troubleshoot, and create production builds for this React project.

## Requirements

Before starting, make sure the following are installed:

* **Node.js** (recommended: latest LTS)
* **npm** (included with Node.js)

Verify installation:

```bash
node -v
npm -v
```

If commands are not recognized, install Node.js and reopen your terminal.

---

# 1. Clone the Repository

Clone the project:

```bash
git clone <repository-url>
```

Example:

```bash
git clone https://github.com/your-username/project-name.git
```

Move into the project directory:

```bash
cd project-name
```

---

# 2. Install Dependencies

Install project packages:

```bash
npm install
```

If installation fails because of dependency conflicts, try:

```bash
npm install --force
```

### Alternative (legacy peer dependency handling)

```bash
npm install --legacy-peer-deps
```

Use `--force` only when normal installation fails.

---

# 3. Start Development Server

Run:

```bash
npm run dev
```

The application should become available at:

```text
http://localhost:3000
```

If your project uses a different port, check terminal output.

---

# 4. Build for Production

Create an optimized production build:

```bash
npm run build
```

This generates a production-ready version of the application.

If the build succeeds, start production mode:

```bash
npm run start
```

Production mode enables:

* Optimized bundles
* Faster loading
* Minified assets
* Better runtime performance

---

# 5. Preview Production Build Locally

After building:

```bash
npm run start
```

Open:

```text
http://localhost:3000
```

This lets you verify the production version before deployment.

---

# 6. Troubleshooting

## Delete dependencies and reinstall

Windows:

```bash
rmdir /s /q node_modules
del package-lock.json
npm install
```

Mac/Linux:

```bash
rm -rf node_modules package-lock.json
npm install
```

---

## Port already in use

Change port:

Windows:

```bash
set PORT=3001 && npm run dev
```

Mac/Linux:

```bash
PORT=3001 npm run dev
```

---

## Dependency installation issues

Try:

```bash
npm cache clean --force
npm install
```

Or:

```bash
npm install --force
```

---

# 7. Deployment

Build first:

```bash
npm run build
```

Then deploy the generated production output to your hosting platform.

Examples:

* Vercel
* Netlify
* VPS / Dedicated Server
* Docker
* Cloud providers

---

# Useful Commands

Install dependencies:

```bash
npm install
```

Force install:

```bash
npm install --force
```

Start development:

```bash
npm run dev
```

Build production:

```bash
npm run build
```

Run production:

```bash
npm run start
```

Clean install:

```bash
rm -rf node_modules
npm install
```
