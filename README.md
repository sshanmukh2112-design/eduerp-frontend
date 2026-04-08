EDUERP Frontend

We built this frontend for an Educational ERP platform to deliver a smooth, responsive, and role-based user experience using React.

Overview

This frontend acts as the user interface for students, teachers, and administrators, integrating with a Spring Boot backend for authentication and data handling.

Key Features
Role-Based Landing Page
Dynamic role cards guide users into their respective portals.
Interactive background built using HTML5 canvas for enhanced UI experience.
Authentication System
Login and registration connected to backend APIs.
Role validation ensures users access only authorized dashboards.
Dashboard Layout
Modular layout with sidebar and topbar.
Navigation changes dynamically based on user role.
Interactive Pages
Dashboards display real-time data like assignments and performance.
Uses React state management for dynamic updates.
Tech Stack
React (Vite)
Tailwind CSS
Lucide React Icons
Folder Structure
src/
 ├── components/
 ├── pages/
 ├── context/
 ├── layouts/
 └── assets/
Setup Instructions
npm install
npm run dev
Environment Variables

Create a .env file:

VITE_API_URL=http://localhost:8080
Notes
.env is ignored for security reasons.
Backend must be running for full functionality.
Future Improvements
Add real-time notifications
Improve analytics dashboards
Mobile responsiveness enhancements
