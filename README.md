EDUERP Frontend 🎓💻

We built this frontend for our Educational ERP platform to deliver a seamless, responsive, and role-based user experience. Our focus was on creating an intuitive UI with smooth interactions while integrating securely with our Spring Boot backend.

🏗️ Key Architecture & Pages
1. Unified Landing Page (Home.jsx & RoleCard.jsx) 🎯
Purpose: We designed this as the main entry point to guide users into their respective portals.
Key Mechanics:
roles.map(...) dynamically renders role-based cards.
Interactive HTML5 <canvas> background enhances UI engagement using animation logic.
2. Authentication Flow (Login.jsx, Register.jsx, AuthContext.jsx) 🔐
Purpose: Handles secure login and registration with strict role validation.
Key Mechanics:
AuthContext.jsx manages global authentication state using login() and register() functions.
Connects to backend APIs (/api/auth/login, /api/auth/signup).
Ensures users can only access authorized dashboards based on roles.
3. Dashboard Layout (DashboardLayout.jsx, Sidebar.jsx, Topbar.jsx) 📊
Purpose: Provides a consistent layout across all internal pages.
Key Mechanics:
getNavItems() dynamically generates navigation based on user role.
Uses Tailwind CSS for a clean, modern, and responsive UI.
4. Custom Portal Views (e.g. StudentDashboard.jsx, Assignments.jsx) 📚
Purpose: Allows users to interact with data like assignments, performance, and updates.
Key Mechanics:
Uses React hooks (useState, useEffect) for dynamic data rendering.
Displays structured data in responsive table formats.
🛠️ Technology Stack
Frontend: React (Vite), Tailwind CSS, Lucide React
Integration: REST APIs with Spring Boot backend
⚙️ Setup & Run
npm install
npm run dev
🔑 Environment Variables

Create a .env file:

VITE_API_URL=http://localhost:8080
📌 Notes
.env file is ignored for security reasons.
Backend server must be running for full functionality.
