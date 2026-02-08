To Do Application

Project Overview
This is a Next.js-based Todo Application — a full-featured task management tool that allows users to create, edit, and delete todo items in a web interface. It's a React-based application demonstrating fundamental CRUD operations and state management.

Tech Stack
Framework: Next.js 16.1.6 (React framework)
UI Library: React 19.2.3
Styling: Inline CSS (for styling, no CSS-in-JS libraries)
Development: Node.js with npm scripts
Code Quality: ESLint for linting
Config: JavaScript module system (jsconfig.json for path aliasing)

Key Features
Create: Users can add new todo items via an input field and "ADD" button
Read: Display all todos in a list with proper formatting
Update: Edit existing todos by clicking the "Edit" button and updating the item
Delete: Remove todos from the list with a "Delete" button
Dynamic Placeholders: Input field shows different text based on whether editing or adding
Technical Implementation
State Management:

Uses React useState hook to manage three pieces of state:
userInput: stores the current input value
list: stores array of todo items (each with id and value)
editIndex: tracks which item is being edited

Core Functionality:

updateInput(): Handles input field changes
handleAction(): Toggles between adding new items and editing existing ones
deleteItem(): Removes items by filtering based on unique ID
startEdit(): Prepares an item for editing by populating input and setting edit mode
Key Implementation Details:

Uses Math.random() for unique IDs (note: could be improved with UUID library for production)
Filters list by ID for deletion, not index (better practice)
Uses array mapping for updates to preserve immutability
Inline styling for responsive UI
Conditional rendering for empty state message
Interview Talking Points
State Management: "I used React hooks to manage component state, keeping the application logic simple and maintainable"
CRUD Operations: "Demonstrates all four CRUD operations efficiently"

Best Practices: "Used unique IDs instead of indexes for stability, and spread operators for immutable state updates"

Potential Improvements: "In production, I'd:

Add localStorage persistence
Replace Math.random() with UUID
Extract components (TodoItem, TodoInput)
Add TypeScript for type safety
Implement proper styling system (CSS modules or styled-components)
Add form validation
Separate concerns with custom hooks"
Learning Context: "This project helped me understand React fundamentals like hooks, state management, conditional rendering, and event handling in a real-world CRUD application"