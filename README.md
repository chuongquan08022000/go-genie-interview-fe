# Frontend Framework Test (Vue or React)

## Objective

Build a small component to demonstrate your front-end skills in logic, component interaction, and layout styling.

---

## Requirements

Create a component named **`UserDashboard`** with the following features:

1. **Display a list of users**
   - Use sample data with fields: `id`, `name`, `email`, `total`, `status`.
   - Each user should appear as a **card** showing:
     - Avatar (placeholder image)
     - Name
     - Email
     - A **"View Profile"** button

2. **User Selection**
   - When a user card is clicked, display the selected user’s name above the list.  
     _Example: “Selected: Jane Doe”_

3. **Order Summary**
   - Calculate and display:
     - The number of orders with `status === 'completed'`
     - The total sum of `total` for these completed orders

4. **UI Styling**
   - Arrange the cards in a clean, responsive layout.  
   - Add simple hover effects to make the UI feel interactive.  
   - Ensure the layout remains readable and well-spaced.  

---

💡 Tip: You can use mock data or fetch from a simple static JSON file.
