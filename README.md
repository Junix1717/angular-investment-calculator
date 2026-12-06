# Angular Investment Calculator

A web application built with Angular and TypeScript that calculates
and visualizes investment growth over time based on user-defined
financial parameters.

## Overview

The application allows users to estimate the future value of an
investment by considering an initial investment, annual contributions,
expected annual return, and investment duration.

Results are displayed in a year-by-year table, providing a clear
breakdown of investment growth and accumulated interest.

## Application Preview

![Investment Calculator](docs/preview.png)

## Features

- Interactive investment calculator.
- Custom initial and annual investment amounts.
- Configurable expected annual return.
- Custom investment duration.
- Year-by-year financial projections.
- Annual and accumulated interest calculations.
- Invested capital tracking.
- Currency formatting.
- Dark-themed user interface.

## Technologies

- Angular
- TypeScript
- HTML5
- CSS3
- Angular Signals
- Angular CLI
- Git and GitHub

## Technical Highlights

- Standalone Angular components.
- Reactive state management using computed signals.
- Dependency injection using Angular's inject() function.
- Separation of business logic through services.
- Type-safe data models.
- Currency formatting using Angular's CurrencyPipe.
- Component-based application architecture.

## Project Structure

```text
src/
├── app/
│   ├── header/
│   ├── investment-results/
│   ├── user-input/
│   ├── app.component.ts
│   ├── app.component.html
│   ├── investment-input.model.ts
│   └── investment.service.ts
├── index.html
├── main.ts
└── styles.css
```

## Getting Started

### Prerequisites

- Node.js
- npm

### Installation

Clone the repository:

```bash
git clone https://github.com/Junix1717/angular-investment-calculator.git
```

Navigate to the project directory:

```bash
cd angular-investment-calculator
```

Install dependencies:

```bash
npm ci
```

Start the development server:

```bash
npm start
```

Open http://localhost:4200 in your browser.

## Build

Generate a production build:

```bash
npm run build
```

The build output will be available in the `dist/` directory.

## Learning Objectives

This project was developed as a hands-on learning exercise to
strengthen practical knowledge of Angular, component-based
architecture, reactive programming, and front-end development.

## Author

Developed by [Junix1717](https://github.com/Junix1717).

## Disclaimer

This application is intended for educational purposes.
Investment projections are hypothetical and do not guarantee
future financial returns.
