🌐 Varnan Assignment — React + Tailwind CSS + API Integration

This repository contains a fully responsive single-page React application built using Vite + Tailwind CSS.
The project replicates the Home Page UI from the provided Figma Design
,
featuring animations, responsive layouts, and a functional Contact Form integrated with a backend API.

🚀 Tech Stack

Framework: React.js (Vite)

Styling: Tailwind CSS

Animations: Framer Motion

Deployment: Vercel / Netlify

API Integration: Fetch / Axios

🧭 Project Overview

The Varnan Home Page is a modern, single-page responsive web app showcasing:

Pixel-perfect design inspired by the provided Figma reference

Interactive and animated UI using Framer Motion

A fully functional Contact Form with front-end validation and API integration

Responsive layout optimized for mobile, tablet, mini desktop, and desktop screens

✉️ Contact Form API Integration

Endpoint:

POST https://vernanbackend.ezlab.in/api/contact-us/

🔹 Request Body Example
{
  "name": "Test User",
  "email": "testuser123@gmail.com",
  "phone": "908765498",
  "message": "This is a message"
}

🔹 Expected Success Response (200)
{
  "created_at": "2025-11-08T05:27:59.371578Z",
  "email": "testuser@gmail.com",
  "id": 49,
  "message": "This is a message",
  "name": "Test User",
  "phone": "908765498",
  "updated_at": "2025-11-08T05:27:59.371598Z"
}

✅ Form Validation Rules

All fields (Name, Email, Phone, Message) are required

Email format is validated on the front end before submission

Displays "Form Submitted" on successful API response (status 200)

Prevents submission when fields are empty or invalid

Optional enhancements:

Loading indicator during API request

Reset form on success

Success/error message animations

📱 Responsiveness

The layout adapts seamlessly across all screen sizes:

Mobile (≤ 640px) — Optimized stacked layout with fluid spacing

Tablet (641px–1024px) — Balanced design with restructured sections

Mini Desktop (1025px–1366px) — Compact horizontal layout

Desktop (≥ 1367px) — Full-width layout matching Figma structure

✨ Additional Features

Smooth scroll animations and transitions

Hover and motion effects for interactivity

Clean typography and modern color palette

Modular and reusable component structure

🧩 Folder Structure
src/
├── assets/          # Images and icons
├── components/      # Reusable UI components
├── sections/        # Page sections (Hero, About, Contact)
├── hooks/           # Custom hooks (if any)
├── App.jsx          # Main application entry
├── index.css        # Global Tailwind styles
└── main.jsx         # React DOM root

⚙️ Environment Variables

To configure the API endpoint (optional enhancement):

REACT_APP_API_URL=https://vernanbackend.ezlab.in/api/contact-us/

🧪 Running Locally
1️⃣ Clone the repository
git clone https://github.com/rjnabhishek/EZ-Assignment.git
cd varnan-assignment

2️⃣ Install dependencies
npm install

3️⃣ Start development server
npm run dev

4️⃣ Build for production
npm run build
