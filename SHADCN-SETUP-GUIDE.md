# How to Use shadcn/ui with React (JavaScript - No TypeScript)

This guide walks you through setting up shadcn/ui in a Vite + React project **without TypeScript**.

## Prerequisites

- Node.js installed
- npm (or your preferred package manager)

---

## Step 1: Create a New Vite Project

```bash
npm create vite@latest .
```

When prompted:

- **Select a framework:** React
- **Select a variant:** JavaScript
- **Use rolldown-vite (Experimental):** No
- **Install with npm and start now:** Yes

---

## Step 2: Install Tailwind CSS

Install Tailwind CSS v3 along with PostCSS and Autoprefixer:

```bash
npm install -D tailwindcss@3 postcss autoprefixer
```

Initialize Tailwind CSS configuration:

```bash
npx tailwindcss init -p
```

This creates two files:

- `tailwind.config.js`
- `postcss.config.js`

---

## Step 3: Configure Tailwind CSS

Update `tailwind.config.js` with the following content:

```javascript
/** @type {import('tailwindcss').Config} */
export default {
  content: ["./index.html", "./src/**/*.{js,ts,jsx,tsx}"],
  theme: {
    extend: {},
  },
  plugins: [],
};
```

---

## Step 4: Add Tailwind Directives to CSS

Replace the contents of `src/index.css` with:

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

---

## Step 5: Create jsconfig.json

Create a `jsconfig.json` file in the root of your project:

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

This enables the `@/` import alias for your source files.

---

## Step 6: Configure Vite Path Alias

First, install the Node.js types (needed for path resolution):

```bash
npm install -D @types/node
```

Update `vite.config.js` to include the path alias:

```javascript
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import path from "path";

// https://vite.dev/config/
export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: {
      "@": path.resolve(__dirname, "./src"),
    },
  },
});
```

---

## Step 7: Initialize shadcn/ui

Run the shadcn init command:

```bash
npx shadcn@latest init
```

When prompted:

- **Which style would you like to use?** Default (or your preference)
- **Which color would you like to use as the base color?** Slate (or your preference)

This will:

- Create `components.json`
- Update `tailwind.config.js` with shadcn configurations
- Update `src/index.css` with CSS variables
- Create `src/lib/utils.js`

---

## Step 8: Add Components

Now you can add shadcn/ui components. For example, to add a button:

```bash
npx shadcn@latest add button
```

This creates the component at `src/components/ui/button.jsx`.

---

## Step 9: Use the Component

Import and use the component in your React app:

```jsx
import { Button } from "@/components/ui/button";

function App() {
  return (
    <div className="p-4">
      <Button>Click me</Button>
      <Button variant="outline">Outline</Button>
      <Button variant="destructive">Destructive</Button>
    </div>
  );
}

export default App;
```

---

## Step 10: Run the Development Server

```bash
npm run dev
```

Visit `http://localhost:5173/` to see your app with shadcn/ui components!

---

## Adding More Components

To add additional components, use:

```bash
npx shadcn@latest add <component-name>
```

Examples:

```bash
npx shadcn@latest add card
npx shadcn@latest add input
npx shadcn@latest add dialog
npx shadcn@latest add dropdown-menu
```

To see all available components:

```bash
npx shadcn@latest add
```

---

## Project Structure

After setup, your project structure should look like:

```
├── src/
│   ├── components/
│   │   └── ui/
│   │       └── button.jsx
│   ├── lib/
│   │   └── utils.js
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── components.json
├── jsconfig.json
├── tailwind.config.js
├── postcss.config.js
├── vite.config.js
└── package.json
```

---

## Summary of Commands

```bash
# 1. Create Vite project
npm create vite@latest .

# 2. Install Tailwind CSS
npm install -D tailwindcss@3 postcss autoprefixer
npx tailwindcss init -p

# 3. Install @types/node for path alias
npm install -D @types/node

# 4. Initialize shadcn
npx shadcn@latest init

# 5. Add components
npx shadcn@latest add button

# 6. Run dev server
npm run dev
```

---

## Troubleshooting

### Import alias not working

Make sure both `jsconfig.json` and `vite.config.js` have the `@/` alias configured correctly.

### Tailwind styles not applying

Ensure `src/index.css` is imported in `src/main.jsx` and contains the Tailwind directives.

### Component not found

Check that the component was created in `src/components/ui/` and you're importing from the correct path.

---

Happy coding! 🚀
