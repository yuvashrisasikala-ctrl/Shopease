# ShopEase – E-Commerce Web Application

ShopEase is a single-page shopping website developed with **React** and **Vite**. It lets users look through a range of products, check the details of any item, and manage a shopping cart by adding products, adjusting quantities and deleting items they don't need.

---

## Project Overview

This project brings the main features of an online store to the browser, without a backend. The key learning goals were:

- Breaking the interface into small React components that can be reused
- Handling cart data with React state and hooks
- Sharing data from parent to child components using props
- Building layouts that work on any screen size with CSS
- Using Vite to speed up development and create optimised builds

---

## Key Features

| Feature | What It Does |
|---------|--------------|
| Product listing | Displays all products in a grid of cards with image, title and price |
| Product details | Shows complete information for the selected product |
| Add to cart | Saves a selected product to the cart |
| Update quantity | Increase or decrease the number of units of each item |
| Delete from cart | Takes an item out of the cart |
| Order total | Calculates the full cart amount automatically |
| Mobile-friendly design | Fits neatly on phones, tablets and laptops |

---

## Tech Stack

| Technology | Role in the Project |
|------------|---------------------|
| React | Building the user interface with components |
| Vite | Fast local server with live reload, and build tool |
| JavaScript (ES6+) | Logic and interactivity |
| HTML5 | Page layout and structure |
| CSS3 | Styling and responsive design |
| ESLint | Code quality checks |
| Node.js and npm | Running tools and managing packages |
| Git and GitHub | Tracking changes and hosting the code |

---

## Folder Layout

```
shopease/
├── public/                 # Files served directly to the browser
├── src/
│   ├── assets/             # Images, logos and icons
│   ├── components/         # Shared UI building blocks
│   │   ├── Header.jsx
│   │   ├── ProductItem.jsx
│   │   └── CartRow.jsx
│   ├── pages/              # Main screens of the app
│   │   ├── HomePage.jsx
│   │   ├── DetailsPage.jsx
│   │   └── Cart.jsx
│   ├── data/
│   │   └── productList.js  # Product information used in the app
│   ├── App.jsx             # Main component
│   ├── App.css             # Component styles
│   ├── index.css           # Base styles
│   └── main.jsx            # Starting point of the app
├── index.html
├── vite.config.js
├── eslint.config.js
├── package.json
└── README.md
```

> This layout reflects the intended structure. Adjust it as new files and folders are added.

---

## Installation

### Requirements

Make sure these are installed on your system:

- [Node.js](https://nodejs.org/) 20.19 or later (includes npm)
- [Git](https://git-scm.com/)

### Steps to Run Locally

1. **Download the code**
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   ```
2. **Open the project directory**
   ```bash
   cd <repo-name>
   ```
3. **Install all dependencies**
   ```bash
   npm install
   ```
4. **Launch the app**
   ```bash
   npm run dev
   ```
5. **View it in the browser.** Go to **http://localhost:5173**.
   The terminal must stay open while the app is running.

### npm Scripts

| Script | Purpose |
|--------|---------|
| `npm run dev` | Runs the app locally with live updates |
| `npm run build` | Builds the final optimised version into `dist/` |
| `npm run preview` | Lets you test the production build on your machine |
| `npm run lint` | Scans the code for errors and style issues |

---

## Application Preview

Images of the app will be included after the main screens are built.

| Home Page | Product Page | Cart Page |
|-----------|--------------|-----------|
| `screenshots/home.png` | `screenshots/details.png` | `screenshots/cart.png` |

---

## Upcoming Features

- Product search and filter by category
- Save items to a wishlist
- User registration and login
- Checkout with online payment
- View past orders and track deliveries
- Light and dark theme toggle

---

## License

This project is built for practice and portfolio use. Feel free to refer to it for learning.
