# Vue Website

A responsive Vue.js website built with Vite, featuring modern UX/UI principles, coherent navigation, and a functional contact form.

## Project Structure

```
vue-website/
├── public/
│   └── favicon.ico
├── src/
│   ├── assets/
│   │   └── main.css          # Global styles with responsive design
│   ├── components/           # Reusable Vue components
│   ├── router/
│   │   └── index.js          # Vue Router configuration
│   ├── views/                # Page components
│   │   ├── HomeView.vue      # Home page with hero and services
│   │   ├── AboutView.vue     # About page with mission and values
│   │   └── ContactView.vue   # Contact page with functional form
│   ├── App.vue               # Main app component with navigation
│   └── main.js               # App entry point
├── index.html                # HTML template
├── package.json              # Project dependencies and scripts
└── vite.config.js            # Vite configuration
```

## Features

- **Responsive Design**: Mobile-first approach with CSS Grid and Flexbox
- **Vue Router**: Client-side routing for navigation
- **UX/UI Principles**:
  - Visual hierarchy with typography and spacing
  - Consistent color scheme (#007bff primary, #333 text)
  - Intuitive navigation and layout
- **Functional Contact Form**: Vue reactive form with validation
- **Organized Code**: Clear folder structure and meaningful comments

## Getting Started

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

## Naming Conventions

- **Files**: PascalCase for Vue components (e.g., HomeView.vue), camelCase for JS files
- **Variables**: camelCase
- **Classes**: kebab-case in templates, camelCase in scripts
- **Comments**: Descriptive comments explaining logic and purpose

## Technologies Used

- Vue 3 (Composition API)
- Vue Router 4
- Vite
- CSS3 with responsive design