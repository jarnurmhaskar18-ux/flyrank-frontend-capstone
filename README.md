# FlyRank Frontend Engineering Internship Capstone

## Project Status

🚧 This repository is currently being developed as part of the FlyRank Frontend Engineering Internship. New features and project updates will be added throughout the internship.

> **What it is:** This repository contains my capstone project for the FlyRank Frontend Engineering Internship. The project will be a modern, responsive frontend web application built while completing the internship tasks and learning industry-standard frontend development practices.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Built with **HTML**, **CSS**, and **JavaScript** as part of the **FlyRank AI Internship — Front-end AI Engineering** track.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Objectives](#objectives)
- [Technologies Used](#technologies-used)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Git Workflow](#git-workflow)
- [Future Enhancements](#future-enhancements)
- [Author](#author)
- [License](#license)

---

## Project Overview

This capstone is the culminating project of the FlyRank Frontend Engineering Internship. It demonstrates the ability to design, build, and ship a production-quality frontend interface using modern web fundamentals and AI-assisted development workflows.

The application is built as a **static, client-side web project** with no build tooling required. It emphasizes clean markup, maintainable styles, and interactive JavaScript—skills that form the foundation of any frontend engineering role.

> **Capstone focus:** Responsive layout, accessible UI patterns, DOM-driven interactivity, and a polished user experience across desktop and mobile viewports.

---

## Objectives

- **Demonstrate frontend fundamentals** — Build a complete interface using semantic HTML5, modern CSS, and vanilla JavaScript.
- **Deliver a responsive experience** — Ensure the application adapts gracefully to different screen sizes and devices.
- **Apply professional development practices** — Use version control, meaningful commits, and a clear project structure.
- **Leverage AI-assisted workflows** — Use tools such as Cursor or VS Code with AI pair-programming to accelerate development while understanding every line of code.
- **Produce a portfolio-ready artifact** — Create a deployable project suitable for GitHub, LinkedIn, and mentor review as part of the FlyRank capstone submission.

---

## Technologies Used

| Technology | Role |
|------------|------|
| **HTML5** | Semantic structure, accessibility, and page content |
| **CSS3** | Layout (Flexbox / Grid), typography, animations, and responsive design |
| **JavaScript (ES6+)** | DOM manipulation, event handling, and application logic |
| **Git & GitHub** | Version control, collaboration, and portfolio hosting |
| **VS Code / Cursor** | AI-assisted code editing and local development |
| **Live Server** *(optional)* | Local development server with hot reload |

**Deployment options:** GitHub Pages, Netlify, Vercel, or Cloudflare Pages (static hosting).

---

## Project Structure

```
flyrank-frontend-capstone/
├── index.html              # Application entry point
├── css/
│   └── style.css           # Global styles and responsive rules
├── js/
│   └── main.js             # Application logic and interactivity
├── assets/
│   ├── images/             # Images, icons, and media
│   └── fonts/              # Custom web fonts (if applicable)
├── .gitignore              # Ignored files and directories
├── LICENSE                 # MIT License
└── README.md               # Project documentation
```

> Update this tree as you add pages, components, or additional assets during development.

---

## Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Edge, or Safari)
- [Git](https://git-scm.com/) installed on your machine
- A code editor — [VS Code](https://code.visualstudio.com/) or [Cursor](https://cursor.com/) recommended
- *(Optional)* [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) VS Code extension

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/jarnurmhaskar18-ux/flyrank-frontend-capstone.git
   cd flyrank-frontend-capstone
   ```

2. **Open the project in your editor**

   ```bash
   code .
   ```

3. **Launch the application**

   **Option A — Live Server (recommended)**

   - Right-click `index.html` in VS Code
   - Select **Open with Live Server**
   - The app opens at `http://127.0.0.1:5500`

   **Option B — Direct browser open**

   - Double-click `index.html`, or drag it into your browser window

No package manager, build step, or environment variables are required.

---

## Git Workflow

This project follows a simple, professional Git workflow suitable for internship capstone development.

### Branching Strategy

| Branch | Purpose |
|--------|---------|
| `main` | Stable, production-ready code |
| `feature/<name>` | New features or UI sections |
| `fix/<name>` | Bug fixes and corrections |
| `docs/<name>` | Documentation updates |

### Typical Workflow

1. **Create a feature branch from `main`**

   ```bash
   git checkout main
   git pull origin main
   git checkout -b feature/responsive-navbar
   ```

2. **Make changes and commit with clear messages**

   ```bash
   git add .
   git commit -m "feat: add responsive navigation bar"
   ```

3. **Push your branch to GitHub**

   ```bash
   git push -u origin feature/responsive-navbar
   ```

4. **Open a Pull Request** — Merge into `main` after review (self-review or mentor review).

5. **Keep `main` deployable** — Only merge tested, working code.

### Commit Message Convention

Use concise, descriptive prefixes:

| Prefix | Use for |
|--------|---------|
| `feat:` | New features |
| `fix:` | Bug fixes |
| `style:` | CSS / visual changes (no logic change) |
| `refactor:` | Code restructuring |
| `docs:` | README or comment updates |
| `chore:` | Tooling, `.gitignore`, or maintenance |

**Example:**

```bash
git commit -m "feat: implement mobile hamburger menu toggle"
```

---

## Future Enhancements

- [ ] Add dark / light theme toggle
- [ ] Improve accessibility (ARIA labels, focus states, keyboard navigation)
- [ ] Add client-side form validation with user feedback
- [ ] Optimize images and assets for faster load times
- [ ] Add page transitions or micro-interactions
- [ ] Deploy to GitHub Pages or Netlify with a custom domain
- [ ] Add automated linting (ESLint, Stylelint) and formatting (Prettier)
- [ ] Write unit tests for core JavaScript logic

---

## Author

**Jarnur Mhaskar**  
FlyRank AI Internship — Front-end AI Engineering Capstone (2026)

- **GitHub:** [@jarnurmhaskar18-ux](https://github.com/jarnurmhaskar18-ux)
- **Repository:** [flyrank-frontend-capstone](https://github.com/jarnurmhaskar18-ux/flyrank-frontend-capstone)

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
