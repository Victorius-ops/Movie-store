# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.
# 🎬 Movie Store

A modern web application for searching, filtering, and exploring movies, built with React and TypeScript.

🔗 **Live Demo:** [View on Vercel](https://vercel.app)

![App Preview](./screenshots/preview.png)

## ✨ Key Features
- **Movie Search & Filtering:** Real-time search by title and dynamic filtering by categories/genres.
- **API Integration:** Asynchronous data fetching via Axios with centralized error handling.
- **UX Optimization:** Smooth loading states using custom skeleton screens.
- **Reusable UI Kit:** Modular and strictly typed UI components built from scratch.

## 🛠 Tech Stack
- **Core:** React, TypeScript
- **Styling:** CSS Modules, SCSS / SASS
- **Data Fetching:** Axios, REST API
- **Code Quality:** ESLint, Prettier

## 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Victorius-ops/Movie-store.git
   cd movie-store
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Set up environment variables:**
   Create a `.env` file in the root directory and add your API key (if required):
   ```env
   VITE_API_KEY=your_api_key_here
   ```

4. **Run the development server:**
   ```bash
   npm run dev
   ```
