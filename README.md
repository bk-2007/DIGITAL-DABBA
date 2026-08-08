Digital Dabba 🍱

Digital Dabba is a modern food-ordering web application concept for fresh, home-style Indian meals. It is designed around direct kitchen ordering, affordable meals, zero delivery fees, and EV-powered delivery.

Authentic Indian Meals. ₹0 Delivery Fee Forever.

✨ Features

🍱 Browse North Indian and South Indian meals

🔎 Search meals by name or description

🥗 Veg-only filtering

⚡ Filter meals under ₹99

🛒 Add meals to a cart and update quantities

💰 Automatic subtotal, 5% GST, and total calculation

🚚 Zero delivery fee

💳 Checkout with UPI or Cash/Scan on Delivery options

📍 Delivery details and time-slot selection

📦 Automatic order tracking code generation

🚴 EV relay delivery tracking interface

💬 WhatsApp update link for order notifications

🔔 Toast notifications for cart actions

📱 Responsive design for desktop and mobile

🧩 Project Overview

Digital Dabba provides a simple customer journey:

Open Website
     ↓
Browse / Search Meals
     ↓
Filter by Category or Veg
     ↓
Add Dabba to Cart
     ↓
Review Cart & Price
     ↓
Enter Delivery Details
     ↓
Select Payment Method
     ↓
Confirm Order
     ↓
Generate Dabba Tracking Code
     ↓
Track EV Delivery

The current prototype is implemented as a single HTML application with JavaScript-driven menu, cart, checkout, and tracking interactions.

🛠️ Technologies Used

HTML5 — application structure

Tailwind CSS — responsive UI and styling

JavaScript — application logic and state management

Font Awesome — icons

Google Fonts (Inter) — typography

Unsplash — food imagery

The project loads Tailwind CSS, Font Awesome, and Inter through external CDNs. The source file defines the responsive layout, brand colors, menu data, cart logic, checkout UI, and order tracking flow. fileciteturn0file0L1-L18 fileciteturn0file0L107-L120

📂 Project Structure

digital-dabba/
│
├── digital_dabba_platform.html
└── README.md

🚀 Getting Started

1. Clone or download the project

git clone <your-repository-url>
cd digital-dabba

2. Run the application

Because this prototype is a standalone HTML application, you can open:

digital_dabba_platform.html

directly in a browser.

For a local development server, you can also use:

python -m http.server 8000

Then open:

http://localhost:8000/digital_dabba_platform.html

🍛 Menu

The prototype currently contains 9 sample meal items, covering North Indian and South Indian categories, with several meals marked as quick/under-₹99 options. The menu data includes price, original price, vegetarian status, rating, image, and description. fileciteturn0file0L505-L617

Example categories:

North Indian

South Indian

Under ₹99 Meals

All Dabbas

🛒 Cart & Pricing

The cart supports:

Adding products

Increasing/decreasing quantity

Removing items by reducing quantity to zero

Live cart item count

Subtotal calculation

5% GST calculation

₹0 delivery fee

₹0 platform fee

Final payable amount

The current implementation calculates tax as 5% of the subtotal and sets the grand total as subtotal plus tax. fileciteturn0file0L792-L842

💳 Checkout

Customers can provide:

Full name

WhatsApp mobile number

Delivery address / office desk

Delivery time slot

Available payment choices in the prototype:

Instant UPI

Pay on Delivery

These options and the delivery form are implemented in the checkout modal. fileciteturn0file0L295-L390

🚴 Order Tracking

After checkout, the application generates a Dabbawala-style tracking code such as:

DD-HUB2-EV89

The tracking interface displays:

Kitchen Preparation

EV Scooter Dispatch

Last-Mile Doorstep Delivery

It also provides a WhatsApp action for requesting rider GPS updates. fileciteturn0file0L395-L498

🔔 Notifications

The application includes toast notifications for actions such as adding an item to the cart. WhatsApp updates are opened through a generated WhatsApp URL using the customer's entered phone number. fileciteturn0file0L927-L949

⚠️ Current Prototype Limitations

This repository currently represents a frontend prototype, not a production-ready food delivery backend.

The current implementation does not include:

User authentication

Kitchen-owner accounts

Database persistence

Real payment gateway integration

Real-time order database

Real GPS/rider tracking

Real kitchen management dashboard

Inventory management

Real order history

Server-side GST/payment validation

Production-grade WhatsApp API integration

Admin dashboard

Actual EV fleet management

Cart and order state currently exist in browser JavaScript memory, so refreshing the page resets the application state. fileciteturn0file0L618-L628

🔮 Future Development

The prototype can be extended into a complete Digital Dabba platform with:

Customer Platform

Account registration/login

Saved addresses

Order history

Subscription-based meal plans

Live order tracking

Ratings and reviews

Wallet/referral system

Notifications

Cloud Kitchen Platform

Kitchen registration and subscription

Menu management

Incoming order dashboard

Order preparation status

Inventory management

Daily sales analytics

Kitchen performance metrics

Delivery Platform

Rider accounts

EV fleet management

Route optimization

Live GPS tracking

Delivery assignment

Hub-to-hub relay management

Backend

A production version could use:

Frontend
   ↓
REST API / Backend
   ↓
Authentication
   ↓
Database
   ↓
Payment Gateway
   ↓
Order Management
   ↓
Kitchen Dashboard
   ↓
Delivery & Tracking System

🎨 UI & Design

The interface uses a green, amber, white, and slate visual system to reinforce the food, freshness, affordability, and sustainability themes. The navigation includes order tracking and a cart labelled My Dabba, while the hero section highlights zero delivery fees, affordable meals, and EV delivery. fileciteturn0file0L57-L105

📌 Project Status

Status: Frontend Prototype / MVP Concept

The current version demonstrates the core customer ordering experience from meal discovery through checkout and simulated delivery tracking.

📄 License

Add your preferred license here, for example:

MIT License

If this project is intended for commercial use, replace this section with the actual license and ownership terms.

Built for a simpler, affordable, and sustainable Indian meal-delivery experience. 🍱⚡
