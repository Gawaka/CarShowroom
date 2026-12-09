# 🚗 Car Showroom

A responsive car showroom single-page application developed as a technical assessment. The application features a vehicle catalog, search, sorting, detailed vehicle pages, and a user review system.

Built with React, TypeScript, and modern frontend development tools.

## 🔗 Live Demo

[![Live Demo](https://img.shields.io/badge/Live_Demo-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://car-showroom-inky-kappa.vercel.app)

## 📸 Screenshots

### Desktop — Vehicle Catalog

![Vehicle Catalog](./screenshots/desktop.png)

### Desktop — Vehicle Details

![Vehicle Details](./screenshots/vehicle-details-desctop.png)

### Mobile Experience

<p align="center">
  <img src="./screenshots/mobile-home.png" width="30%" alt="Mobile Catalog" />
  <img src="./screenshots/mobile.png" width="30%" alt="Mobile Vehicle Details" />
  <img src="./screenshots/mobile-coments.png" width="30%" alt="Mobile Comments" />
</p>
## 🛠 Tech Stack

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Material UI](https://img.shields.io/badge/Material_UI-007FFF?style=for-the-badge&logo=mui&logoColor=white)
![TanStack Query](https://img.shields.io/badge/TanStack_Query-FF4154?style=for-the-badge&logo=reactquery&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router-CA4245?style=for-the-badge&logo=reactrouter&logoColor=white)
![Axios](https://img.shields.io/badge/Axios-5A29E4?style=for-the-badge&logo=axios&logoColor=white)
![React Final Form](https://img.shields.io/badge/React_Final_Form-444444?style=for-the-badge)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![ESLint](https://img.shields.io/badge/ESLint-4B32C3?style=for-the-badge&logo=eslint&logoColor=white)

## ✨ Key Features

- Vehicle catalog with REST API integration.
- Search by vehicle name and brand.
- Price sorting in ascending and descending order.
- Dynamic vehicle details pages.
- Server-state management and caching with TanStack Query.
- User reviews with localStorage persistence.
- Form validation using React Final Form.
- Loading, error, and empty states.
- Responsive, mobile-first user interface.

## 🏗 Architecture

The project follows a modular, component-based architecture with separation of API requests, UI components, page-level logic, TypeScript models, and utility functions.

```text
src/
├── api/           # API requests
├── components/    # Reusable UI components
├── pages/         # Application pages
├── types/         # TypeScript data models
├── utils/         # Validation and localStorage utilities
├── App.tsx
└── main.tsx
```

## ⚙️ Technical Implementation

- Axios instance for centralized HTTP configuration.
- TanStack Query for asynchronous data fetching and caching.
- TypeScript interfaces for vehicle data and reviews.
- React Router for client-side navigation and dynamic routes.
- Immutable filtering and sorting of vehicle data.
- Material UI for responsive layout and component styling.
- LocalStorage for client-side review persistence.

## 📦 Getting Started

### Clone the repository

```bash
git clone https://github.com/Gawaka/CarShowroom.git
cd CarShowroom
```

### Install dependencies

```bash
npm ci
```

### Start the development server

```bash
npm run dev
```

### Build for production

```bash
npm run build
```

### Preview the production build

```bash
npm run preview
```

### Run ESLint

```bash
npm run lint
```

## 🌐 API

The application uses the [DummyJSON API](https://dummyjson.com/) to retrieve vehicle data.

User-created reviews are stored locally in the browser.

## 👨‍💻 Author

Maksym — Frontend Developer

[![GitHub](https://img.shields.io/badge/GitHub-Gawaka-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Gawaka)
