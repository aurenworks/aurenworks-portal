# AurenWorks Portal

End-user portal/runtime for deployed Auren apps.

## Quickstart

### Prerequisites

- Node.js 20.19.0 or higher
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone https://github.com/aurenworks/aurenworks-portal.git
cd aurenworks-portal
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open your browser and navigate to `http://localhost:5173`

### Features

- **Authentication**: Login form with JWT token storage
- **Protected Routes**: Automatic redirect to login on unauthorized access
- **Modern UI**: Built with React, TypeScript, Tailwind CSS, and shadcn/ui
- **Responsive Layout**: Header with sidebar navigation and user menu
- **Toast Notifications**: User feedback for actions

### Tech Stack

- React 18 with TypeScript
- Vite for build tooling
- Tailwind CSS for styling
- shadcn/ui for UI components
- React Router for navigation
- Sonner for toast notifications

### Development

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint
