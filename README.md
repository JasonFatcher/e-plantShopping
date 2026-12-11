# e-plantShopping

## Paradise Nursery – Online Plant Shop

**e-plantShopping** is the repository for **Paradise Nursery**, a front-end shopping cart application for an online houseplant store. It is built with React and Redux Toolkit as the final project of the Coursera course *Developing Front-End Apps with React*.

## Features

- **Landing page** with a background image, the company name, a short description of the company and a **Get Started** button that leads to the product listing.
- **Product listing page** with houseplants grouped into categories. Each plant card shows a thumbnail, name, description and price, plus an **Add to Cart** button that is disabled once the plant is in the cart.
- **Navigation bar** on the product and cart pages, with links to Home, Plants and Cart. The cart icon shows the number of items in the cart and updates as you shop.
- **Shopping cart page** that lists each plant in the cart with its thumbnail, name, unit price and subtotal. You can increase or decrease the quantity or remove the plant. The page shows the total number of plants and the total cost, and has **Continue Shopping** and **Checkout** buttons.

## Tech Stack

- [React](https://react.dev/) (function components and hooks)
- [Redux Toolkit](https://redux-toolkit.js.org/) and React Redux for managing the cart state
- [Vite](https://vitejs.dev/) as the build tool
- GitHub Pages for deployment

## Getting Started

```bash
git clone https://github.com/JasonFatcher/e-plantShopping.git
cd e-plantShopping
npm install
npm run dev
```

Then open the local URL that Vite prints in the terminal.
