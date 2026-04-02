# Nova Shop — E-commerce Website Project

A complete responsive ecommerce website built with HTML, CSS, and JavaScript. The project simulates online store functionality using dynamic product data and localStorage for cart persistence.

## Features

- Home page with hero section and featured products
- Products page with grid display, product cards, and add-to-cart buttons
- Product details page with dynamic content and add-to-cart action
- Shopping cart page with quantity editing, removal, and total calculation
- Checkout page with customer form and order summary
- About Us and Contact Us pages
- Fully responsive layout for mobile, tablet, and desktop
- JavaScript interactivity: cart, form handling, mobile navigation

## Folder structure

- `index.html` — Home page
- `products.html` — Product listing
- `product.html` — Product detail page
- `cart.html` — Shopping cart page
- `checkout.html` — Checkout workflow
- `about.html` — About page
- `contact.html` — Contact page
- `css/style.css` — Main stylesheet
- `js/app.js` — JavaScript logic and localStorage cart

## How to run locally

1. Place this project in your web server folder (for example `c:\xampp\htdocs\fainal`).
2. Open a browser and visit `http://localhost/fainal/index.html`.
3. Browse products, add items to the cart, and complete checkout.

## Deployment

This site can be deployed as a static website on GitHub Pages, Netlify, Vercel, or any free hosting platform that serves HTML/CSS/JS.

## Notes

- Product data is defined in `js/app.js`.
- Cart state is stored in `localStorage` using the key `novaCart`.
- No real payment gateway is used; checkout is simulated.
