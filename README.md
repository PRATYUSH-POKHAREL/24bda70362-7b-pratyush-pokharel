Aim
Implement Redux for efficient state management in a shopping cart application.

Objectives
Configure a Redux store using Redux Toolkit
Create a cart slice with reducers
Implement cart operations (add, remove, update items)
Connect React components to the Redux store
Persist cart state using localStorage
 
About the Project
This project demonstrates advanced state management in a React application using Redux Toolkit.
It simulates a shopping cart system where users can:
Add products to the cart
Remove items from the cart
Update item quantities
View total cost dynamically
The application also persists cart data in the browser using localStorage, ensuring that the cart remains intact even after refreshing the page.

Tech Stack
Frontend: React (v18+)
State Management: Redux Toolkit (v2.0+)
UI Library: Material UI (v5.14+)
Dev Tools: Redux DevTools Extension

Installation & Setup
Clone the repository:
git clone https://github.com/Malia-Aliraza/24BCY70264-7b-Malika-Aliraza.git
cd redux-shopping-cart
Install dependencies:
npm install
Start the development server:
npm start

Project Structure
src/
│
├── app/
│   └── store.js          # Redux store configuration
│
├── features/
│   └── cart/
│       ├── cartSlice.js  # Cart slice with reducers
│       └── Cart.js       # Cart UI component
│
├── components/           # Reusable components
├── pages/                # Page-level components
├── App.js
└── index.js

Redux Implementation
Store Configuration
Created using configureStore from Redux Toolkit
Integrated with Redux DevTools
Cart Slice

Handles:
addToCart
removeFromCart
updateQuantity
clearCart
Example Reducer
addToCart: (state, action) => {
  const item = action.payload;
  const existingItem = state.items.find(i => i.id === item.id);

  if (existingItem) {
    existingItem.quantity += 1;
  } else {
    state.items.push({ ...item, quantity: 1 });
  }
}

Local Storage Persistence
Cart state is saved to localStorage
Data is rehydrated when the app loads

Example:
store.subscribe(() => {
  localStorage.setItem('cart', JSON.stringify(store.getState().cart));
});

UI Features
Responsive design using Material UI
Interactive cart interface
Real-time updates for total price and quantity

Expected Output
Users can add/remove/update items in the cart
Cart state persists after page refresh
Redux DevTools shows state changes clearly

Learning Outcomes
Understanding Redux Toolkit architecture
Managing global state effectively
Implementing persistent state
Integrating Redux with React components
