# Classwork 3: Angular Frontend Client

## Activity: Angular Framework - Frontend for Microservices

This project demonstrates an Angular application consuming Spring Boot microservices.

## Features
- Angular 17+ with Standalone Components
- Bootstrap 5 for styling
- HTTP Client for API integration
- Routing and Navigation
- Customer, Products, and Bills views

## Project Structure
```
angular-client/
â”œâ”€â”€ src/app/
â”‚   â”œâ”€â”€ customers/          # Customer list component
â”‚   â”œâ”€â”€ products/           # Products list component
â”‚   â”œâ”€â”€ bills/              # Bills component
â”‚   â”œâ”€â”€ services/           # HTTP services
â”‚   â”œâ”€â”€ app.routes.ts       # Route definitions
â”‚   â””â”€â”€ app.component.ts    # Root component
â”œâ”€â”€ package.json
â””â”€â”€ angular.json
```

## Prerequisites
- Node.js 18+
- npm 9+

## How to Run
```bash
cd angular-client
npm install
ng serve
```

## Access
Open http://localhost:4200

## API Integration
The frontend connects to microservices via the Gateway at `http://localhost:8888`

## Author
Youssef soukri - EMSI 2025

---

## Proof Screenshots

### Customers List
![Customers View](screenshots/ui-customers.png)

### Products List
![Products View](screenshots/ui-products.png)

### Bills View (Customer Orders)
![Bills View](screenshots/ui-bills.png)



