# NyayaSaathi AI

A legal assistance application built with React, Vite, Express, and Google's Gemini AI.

## Getting Started Locally

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or higher)
- [npm](https://www.npmjs.com/)

### Installation

1. Clone or download the repository.
2. In the project root, install dependencies:
   ```bash
   npm install
   ```

### Setup Environment Variables

1. Create a `.env` file in the root directory by copying `.env.example`:
   ```bash
   cp .env.example .env
   ```
2. Open the `.env` file and set your `GEMINI_API_KEY`. You can get an API key from [Google AI Studio](https://aistudio.google.com/).

### Running the App

To start the development server:
```bash
npm run dev
```

The app will be available at `http://localhost:3000`.

## Scripts

- `npm run dev`: Starts the application in development mode.
- `npm run build`: Builds the application for production.
- `npm run lint`: Runs the linter.
- `npm run start`: Starts the production build (requires `npm run build` first).
