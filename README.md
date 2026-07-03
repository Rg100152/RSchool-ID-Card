# RSchool-ID-Card
# 🎓 RSchool ID Card – Class 9 Student Digital Identity Generator

A premium, dark-themed school ID card generation portal built with **HTML5, CSS3, and Vanilla JavaScript**. RSchool ID Card lets Class 9 students register, upload their photo, fill academic details, preview a real-time ID card, and generate a printable, professional PVC‑style identity card complete with QR code and barcode placeholders.

![GitHub repo size](https://img.shields.io/github/repo-size/yourusername/rschool-id-card)
![GitHub last commit](https://img.shields.io/github/last-commit/yourusername/rschool-id-card)
![License](https://img.shields.io/badge/license-MIT-green)

> **Live Demo:** [https://yourusername.github.io/rschool-id-card](https://yourusername.github.io/rschool-id-card) *(replace with your deployed link)*

---

## 📌 Overview

**RSchool ID Card** replaces traditional paper‑based student ID creation with a modern, secure digital portal. The platform guides students through a simple workflow: registration → fill personal/academic details → upload photo → live preview → generate a flip‑animated, printable ID card. It features a luxurious education‑inspired dark UI with glassmorphism, neon gradients, and smooth animations.

Perfect for school projects, UI/UX portfolios, or as a foundation for a full‑stack student management system.

---

## 🎯 Project Vision

> **“Modern Identity. Smart Students.”**

Empower every student with a professional digital identity card that is easy to create, update, and print – all within a sleek, user‑friendly interface.

---

## 🎨 Design Philosophy

- **Premium Dark Theme** – Deep space‑blue background (`#050816`) with vibrant blue, purple, and cyan accents.
- **Education‑Inspired UI** – Uses school‑friendly colors (blue `#2563EB`, purple `#7C3AED`, teal `#06B6D4`) for a trustworthy, modern feel.
- **Glassmorphism** – Semi‑transparent, blurred cards that float over the background.
- **3D Flip Animation** – The ID card flips between front and back with a smooth CSS `rotateY` transition.
- **Soft Glow & Neon Effects** – Buttons, borders, and active elements glow softly to highlight interactions.
- **Live Preview** – Every change in the form updates the mini ID card in real time.

---

## 🎨 Color Palette

| Role          | Hex Code  | Usage                                   |
|---------------|-----------|-----------------------------------------|
| Primary       | `#2563EB` | Buttons, active states, card borders    |
| Secondary     | `#7C3AED` | Gradients, highlights, back card design |
| Accent        | `#06B6D4` | Counters, accent buttons                |
| Success       | `#22C55E` | Status indicators (optional)            |
| Background    | `#050816` | Main background                         |
| Card          | `#111827` | Glass‑morphism base                     |
| Text          | `#FFFFFF` | Primary text                            |

**Typography:** `Montserrat` (headings), `Poppins` (body), `Inter` (UI elements)

---

## 🛠️ Technology Stack

| Category         | Technology                                |
|------------------|-------------------------------------------|
| **Frontend**     | HTML5, CSS3, Vanilla JavaScript           |
| **Animations**   | CSS Keyframes, CSS transitions, `requestAnimationFrame` (particles) |
| **3D Effects**   | CSS `perspective`, `transform-style: preserve-3d`, flip card |
| **Particles**    | Canvas API (floating colored particles)   |
| **No frameworks**| Pure vanilla – no Bootstrap, Tailwind, or React |

---

## ✨ Key Features

- **10+ Interconnected Pages** – Home, Login, Register, Dashboard, Student Form (with live preview), Full ID Card, Profile, About Developer, Contact.
- **Complete Student Workflow** – Register/Login → Fill details → Upload photo & signature → Live preview → Generate flip‑animated ID card → Print or download.
- **Real‑Time ID Card Preview** – As the student fills the form, a mini ID card updates instantly.
- **Flip Animation** – Click the ID card (front/back) to see details and emergency contact.
- **Photo & Signature Upload** – Live preview of the student’s passport photo and signature.
- **QR Code Placeholder** – Dynamically generated 6×6 grid simulating a QR code.
- **Barcode Placeholder** – CSS‑generated barcode for a realistic PVC‑card feel.
- **Print‑Ready** – Click “Print ID Card” to open the browser’s print dialog; the layout is optimized for printing.
- **Download as PDF** – UI button ready for future PDF generation integration.
- **Glassmorphism UI** – Consistent across all cards, navbar, and modals.
- **Particle Background** – Floating school‑colored particles (blue, purple, cyan) add depth.
- **Responsive Design** – Fully adapts to desktop, tablet, and mobile.
- **Animated Counters** – Statistics on the home page (1500+ students, etc.).
- **Timeline & FAQ** – Step‑by‑step process and expandable FAQ accordion.
- **Developer Section** – Professional profile of Raj Gautam.

---

## 📄 Pages & Sections

| Page                | Description |
|---------------------|-------------|
| **Home**            | Hero banner, stats, “How It Works” timeline, FAQ accordion |
| **Login**           | Student ID and password (demo) |
| **Register**        | Full registration form with class pre‑filled to IX |
| **Dashboard**       | Quick‑access cards: Fill Details, Preview ID Card, My Profile, Notices |
| **Student Form**    | Split‑screen layout: left form (personal, academic, photo upload), right live mini preview |
| **Full ID Card**    | Flip‑animated PVC‑style card with front (student details, QR, barcode) and back (school info, emergency contact). Print & PDF buttons. |
| **Profile**         | Static demo of student profile |
| **About Developer** | Raj Gautam’s bio, skills, and education |
| **Contact**         | Contact form (static) |

---

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Edge)
- No server or build tools required.

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/rschool-id-card.git
   cd rschool-id-card