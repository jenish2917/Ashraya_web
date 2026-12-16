# Ashraya Architects — Web Build

Early React + Vite web application build for **[Ashraya Architects](https://architects.ashrayacorporation.com/)**, an architectural practice under **[Ashraya Corporation](https://ashrayacorporation.com/)**.

## Live Studio

- **Studio Website:** [architects.ashrayacorporation.com](https://architects.ashrayacorporation.com/)
- **Selected Work:** [architects.ashrayacorporation.com/work](https://architects.ashrayacorporation.com/work)
- **Journal:** [architects.ashrayacorporation.com/journal](https://architects.ashrayacorporation.com/journal)
- **Contact:** [architects.ashrayacorporation.com/contact](https://architects.ashrayacorporation.com/contact)
- **Parent Group:** [Ashraya Corporation](https://ashrayacorporation.com/)

## About This Repository

This repository (`ashraya` in `package.json`) implements a client-side single-page web application using **React 18**, **Vite 6**, **React Router 7**, and **Bootstrap 5**.

### Routes (`src/App.jsx`)

- `/` — Home
- `/Architecture` — Architecture portfolio
- `/singlepage/:id` — Project detail view
- `/About` — Studio overview
- `/News` — Practice news
- `/Careers` — Careers
- `/Contact` — Contact page

### Development

```bash
npm install
npm run dev      # Start Vite dev server
npm run build    # Build production bundle
npm run lint     # Run ESLint
npm run preview  # Preview production build
```