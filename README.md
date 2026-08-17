# 🧴 Glowcare Skincare E-Commerce React Application

A modern and responsive **Glowcare Skincare E-Commerce Web Application** built using **React.js**. The application provides users with an interactive shopping experience where they can browse skincare products, view product details, add products to a shopping cart, manage quantities, and proceed to checkout.

This project demonstrates the development of a frontend e-commerce application using **React, React Router, JavaScript, CSS, and Local Storage** for cart management.

---

## 📌 Project Overview

The **Glowcare Skincare E-Commerce React Application** is designed to provide a simple and user-friendly online shopping platform for skincare products.

Users can:

* Browse available skincare products
* View product details
* View product price and description
* Add products to the shopping cart
* Increase or decrease product quantity
* Remove products from the cart
* View product subtotal
* View total cart amount
* Navigate between pages using React Router
* Proceed to checkout

The application uses **Local Storage** to persist cart data in the browser, ensuring data remains available after page refresh.

---

## 🏗️ Architecture

The application follows a **component-based client-side architecture** using React.js, ensuring modularity, reusability, and scalability.

---

### 🔷 1. Presentation Layer (UI Components)

Responsible for rendering the user interface.

* Product listing components
* Product detail components
* Cart components
* Navigation components

Each UI element is implemented as a reusable React component.

---

### 🔷 2. Routing Layer

Managed using **React Router DOM**, enabling navigation between pages without full page reloads.

Routes include:

* Home
* Products
* Product Details
* Cart
* Checkout

This provides a **Single Page Application (SPA)** experience.

---

### 🔷 3. State Management Layer

Handled using **React Hooks (useState, useEffect)**.

State is used for:

* Cart items
* Product selection
* Quantity updates
* UI rendering updates

---

### 🔷 4. Data Persistence Layer

Cart data is stored using:

* **Browser Local Storage**

This ensures:

* Cart persistence after refresh
* No backend dependency
* Simple client-side storage

---

### 🔷 5. Event Communication Layer

A custom event is used:

```javascript
cartUpdated
```

This ensures all components stay synchronized when cart data changes.

---

### 🔷 6. Data Flow Architecture

```text
User Action
   ↓
React Component (UI)
   ↓
State Update (useState / useEffect)
   ↓
Local Storage Update
   ↓
cartUpdated Event Triggered
   ↓
Components Re-render
   ↓
Updated UI Displayed
```

---

### 🔷 7. System Architecture

```text
Browser (Client)
   ↓
React Application (SPA)
   ↓
Components
   ↓
State Management (Hooks)
   ↓
Local Storage
   ↓
UI Rendering
```

---

## ✨ Features

### 🛍️ Product Browsing

* View list of skincare products in grid layout
* Each product includes name, image, price, and description

---

### 🔎 Product Details

* View detailed product information
* Add product to cart

---

### 🛒 Shopping Cart

* Add products to cart
* Update quantity
* Remove products
* View subtotal per product
* View total cart amount

If a product already exists in the cart, its quantity is increased instead of duplicating the entry.

---

### 💾 Local Storage Management

Cart is stored using:

```text
cart
```

Custom event:

```javascript
cartUpdated
```

---

### 💰 Price Calculation

Formula:

```text
Subtotal = Price × Quantity
```

Total:

```javascript
cart.reduce((sum, item) => sum + item.price * item.qty, 0);
```

---

### 🧭 Routing

* Implemented using React Router DOM
* Enables smooth navigation without page reload

---

### 📱 Responsive UI

* Fully responsive design using CSS
* Works across mobile, tablet, and desktop

---

## 🛠️ Technologies Used

### Frontend

* React.js
* JavaScript (ES6+)
* HTML5
* CSS3

### Libraries

* React Router DOM
* React Scripts

### Storage

* Local Storage API

### Tools

* Node.js
* npm
* VS Code
* Git & GitHub

---

## 📂 Project Structure

```text
skincare-ecommerce-react/
│
├── public/
├── src/
│   ├── components/
│   ├── data/
│   ├── pages/
│   ├── styles/
│   ├── App.js
│   ├── index.js
│
├── package.json
├── README.md
└── .gitignore
```

---

# 🚀 Getting Started

## 1. Prerequisites

* Node.js
* npm
* Git
* VS Code

Check versions:

```bash
node -v
npm -v
```

---

## 2. Clone Repository

```bash
git clone https://github.com/aishwarya23s/skincare-ecommerce-react.git
cd skincare-ecommerce-react
```

---

## 3. Install Dependencies

```bash
npm install
```

---

## 4. Run Application

```bash
npm start
```

Open:

```text
http://localhost:3000
```

---

# 🖥️ Run in VS Code

1. Open folder in VS Code
2. Open terminal
3. Run:

```bash
npm install
npm start
```

---

## 🛒 Cart Workflow

```text
Select Product
   ↓
Product Page
   ↓
Add to Cart
   ↓
Local Storage Update
   ↓
cartUpdated Event
   ↓
Cart Page Update
   ↓
Quantity Management
   ↓
Total Calculation
```

---

## 💾 Cart Data Structure

```javascript
{
  id: 1,
  name: "Glowcare Product",
  price: 500,
  image: "/images/product.jpg",
  qty: 2
}
```

---

## 💵 Total Calculation

```javascript
cart.reduce((sum, item) => sum + item.price * item.qty, 0);
```

---

## 🔗 Navigation Flow

```text
Home → Products → Product Details → Cart → Checkout
```

---

## 🎨 UI Features

* Product cards
* Clean layout
* Responsive design
* Cart interface
* Quantity controls

---

## 🧪 Testing

* Add products
* Update quantity
* Remove items
* Refresh page (check persistence)

---

# 🔐 Security Notes

For production:

* Do not store sensitive data in Local Storage
* Use secure authentication
* Use backend validation
* Use HTTPS
* Store secrets in environment variables

---

# 📦 Available Scripts

### Start

```bash
npm start
```

### Build

```bash
npm run build
```

### Test

```bash
npm test
```

---

# 🌐 Deployment

Supported platforms:

* Vercel
* Netlify
* Firebase
* GitHub Pages

Build:

```bash
npm run build
```

---

# 👩‍💻 Project Purpose

This project demonstrates:

* React development
* Component-based architecture
* State management
* Routing
* Local Storage usage
* E-commerce UI logic

---

# 📚 Learning Outcomes

* React components
* Hooks (useState, useEffect)
* Routing
* Cart system design
* State persistence
* UI development

---

# 👩‍💻 Author

**Iswarya S**
GitHub: https://github.com/aishwarya23s

---

# 📄 License

For educational and portfolio use only.

---

## ⭐ Conclusion

The **Glowcare Skincare E-Commerce React Application** is a fully functional frontend e-commerce project demonstrating product browsing, cart management, routing, and state handling using React. It can be extended into a full-stack application by adding backend services,and payment integration.









# Getting Started with Create React App

This project was bootstrapped with [Create React App](https://github.com/facebook/create-react-app).

## Available Scripts

In the project directory, you can run:

### `npm start`

Runs the app in the development mode.\
Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

The page will reload when you make changes.\
You may also see any lint errors in the console.

### `npm test`

Launches the test runner in the interactive watch mode.\
See the section about [running tests](https://facebook.github.io/create-react-app/docs/running-tests) for more information.

### `npm run build`

Builds the app for production to the `build` folder.\
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.\
Your app is ready to be deployed!

See the section about [deployment](https://facebook.github.io/create-react-app/docs/deployment) for more information.

### `npm run eject`

**Note: this is a one-way operation. Once you `eject`, you can't go back!**

If you aren't satisfied with the build tool and configuration choices, you can `eject` at any time. This command will remove the single build dependency from your project.

Instead, it will copy all the configuration files and the transitive dependencies (webpack, Babel, ESLint, etc) right into your project so you have full control over them. All of the commands except `eject` will still work, but they will point to the copied scripts so you can tweak them. At this point you're on your own.

You don't have to ever use `eject`. The curated feature set is suitable for small and middle deployments, and you shouldn't feel obligated to use this feature. However we understand that this tool wouldn't be useful if you couldn't customize it when you are ready for it.

## Learn More

You can learn more in the [Create React App documentation](https://facebook.github.io/create-react-app/docs/getting-started).

To learn React, check out the [React documentation](https://reactjs.org/).

### Code Splitting

This section has moved here: [https://facebook.github.io/create-react-app/docs/code-splitting](https://facebook.github.io/create-react-app/docs/code-splitting)

### Analyzing the Bundle Size

This section has moved here: [https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size](https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size)

### Making a Progressive Web App

This section has moved here: [https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app](https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app)

### Advanced Configuration

This section has moved here: [https://facebook.github.io/create-react-app/docs/advanced-configuration](https://facebook.github.io/create-react-app/docs/advanced-configuration)

### Deployment

This section has moved here: [https://facebook.github.io/create-react-app/docs/deployment](https://facebook.github.io/create-react-app/docs/deployment)

### `npm run build` fails to minify

This section has moved here: [https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify](https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify)
