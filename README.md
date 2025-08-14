# React + Vite (Manual Setup)

This project is a manually created **React** application powered by **Vite**, without using `npm create vite@latest`.  
Instead, every file and configuration was created from scratch to replicate the default Vite React template.

## 📂 Project Structure
```
react/
├── index.html
├── package.json
├── vite.config.js
├── eslint.config.js
├── README.md
├── .gitignore
├── public/
│   └── vite.svg
└── src/
    ├── App.css
    ├── App.jsx
    ├── index.css
    ├── main.jsx
    └── assets/
        └── react.svg
```

## ⚙️ How It Was Created
1. Created folders and files manually using `mkdir` and `touch`.
2. Wrote boilerplate for:
   - **HTML entry** (`index.html`)
   - **React components** (`App.jsx`, `main.jsx`)
   - **CSS styling** (`App.css`, `index.css`)
   - **Vite config** (`vite.config.js`)
   - **ESLint config** (`eslint.config.js`)
3. Installed dependencies:
   ```bash
   npm install react react-dom
   npm install -D vite @vitejs/plugin-react eslint @eslint/js eslint-plugin-react-hooks eslint-plugin-react-refresh globals
   ```
4. Added `.gitignore` for node_modules, dist, and IDE configs.

## 🚀 Getting Started
1. Install dependencies:
   ```bash
   npm install
   ```
2. Run development server:
   ```bash
   npm run dev
   ```
3. Build for production:
   ```bash
   npm run build
   ```
4. Preview production build:
   ```bash
   npm run preview
   ```

## 📝 Notes
- This is essentially what `npm create vite@latest` would generate for a React template, but **built completely manually**.
- Doing this manually is useful for learning project structure, dependencies, and Vite configuration from the ground up.
