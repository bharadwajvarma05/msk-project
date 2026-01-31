# DisasterSafe - Risk Prediction & Early Warning System

A responsive single-page web application for disaster risk prediction and early warning, built with React and Tailwind CSS.

## Features

- **Risk Prediction**: Check disaster risk levels for any location
- **Alerts & Tips**: View safety alerts and preparation tips
- **Resource Planning**: Calculate required resources based on population
- **AI Scenario Simulation**: Simulate disaster scenarios with different parameters

## Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn

### Installation

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm run dev
```

3. Open your browser and navigate to `http://localhost:5173`

### Build for Production

```bash
npm run build
```

The built files will be in the `dist` directory.

## Project Structure

```
├── index.html          # HTML entry point
├── src/
│   ├── App.jsx        # Main React component
│   ├── main.jsx       # React entry point
│   └── index.css      # Tailwind CSS imports
├── package.json        # Dependencies and scripts
├── vite.config.js     # Vite configuration
└── tailwind.config.js # Tailwind CSS configuration
```

## Technologies Used

- **React 18** - UI framework
- **Tailwind CSS** - Styling
- **Vite** - Build tool and dev server

## Notes

- This is a frontend-only application with mock data
- All risk predictions and calculations use simulated logic
- Ready for API integration when backend is available
