<div align="center">

# ✨ Smart Folio
### *Premium Antigravity-Themed Personal Portfolio & Content Management System*

**A complete, production-grade personal portfolio — mesmerize visitors with zero-gravity floating text, antigravity particle physics, a walking character preloader, and an editorial design. Manage your content via a secure admin dashboard without touching code.**

<br/>

[![Live Site](https://img.shields.io/badge/🌐%20Live%20Site-Coming%20Soon-gold?style=for-the-badge)](#)
[![Backend API](https://img.shields.io/badge/⚙️%20Backend%20API-Express.js-blueviolet?style=for-the-badge)](#)
[![Tech](https://img.shields.io/badge/React%20+%20GSAP-Full%20Stack-orange?style=for-the-badge)](#-tech-stack)
[![DB](https://img.shields.io/badge/MongoDB-Local/Atlas-green?style=for-the-badge)](#)

</div>

---

## 📸 Screenshots

<table>
  <tr>
    <td align="center"><b>🚶 Walking Character Preloader</b></td>
    <td align="center"><b>🌌 Antigravity Hero</b></td>
  </tr>
  <tr>
    <td><img src="assets/screenshots/Loading_page.png" width="480" alt="Walking Character Preloader"/></td>
    <td><img src="assets/screenshots/Home_Page.png" width="480" alt="Antigravity Hero with Floating Text & Particle Trails"/></td>
  </tr>
  <tr>
    <td align="center"><b>✨ About Section</b></td>
    <td align="center"><b>💼 Experience Timeline</b></td>
  </tr>
  <tr>
    <td><img src="assets/screenshots/About_Page.png" width="480" alt="About Section Profile & Bio"/></td>
    <td><img src="assets/screenshots/Experience_page.png" width="480" alt="Interactive Experience Timeline"/></td>
  </tr>
  <tr>
    <td align="center"><b>🚀 Horizontal Pin-Scroll Skills</b></td>
    <td align="center"><b>📂 Dynamic Projects Panel</b></td>
  </tr>
  <tr>
    <td><img src="assets/screenshots/Skills_Page.png" width="480" alt="Horizontal Pin Scroll Skills"/></td>
    <td><img src="assets/screenshots/Projects_page.png" width="480" alt="Interactive Projects Preview"/></td>
  </tr>
  <tr>
    <td align="center"><b>📬 Contact</b></td>
    <td align="center"><b>🔐 Secure Admin Login</b></td>
  </tr>
  <tr>
    <td><img src="assets/screenshots/Contact_page.png" width="480" alt="Contact Form & Live IST Clock"/></td>
    <td><img src="assets/screenshots/login.png" width="480" alt="JWT Admin Login"/></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><b>🎛️ CMS Dashboard</b></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><img src="assets/screenshots/dashboard.png" width="480" alt="Manage Projects, Skills, Timeline"/></td>
  </tr>
</table>

---

## 🤔 What Is This?

Think of this as a **digital business card on steroids**:

- 🌍 **Visitors** get to experience a premium, antigravity-themed website with floating text animations, upward-drifting particle physics, interactive cursor effects, a walking character preloader, and buttery smooth scrolling.
- 🔐 **You (the owner)** can log into a hidden dashboard with a password to manage projects, update skills, edit your bio, and view your timeline.
- ☁️ **Everything is dynamic** — no need to redeploy or touch the code when you finish a new project or learn a new skill. Just update it from the dashboard and it instantly reflects on the live site!

---

## ✨ Features

### For Visitors (Public Portfolio)
| Feature | Description |
|---------|-------------|
| 🚶 **Walking Character Preloader** | `fromanother.love`-inspired cream loader (`#fff3e6` background): a CSS-animated SVG figure in true profile view with natural bipedal gait (arm swing opposite to legs, head bob, foot contact, ground shadow pulsing), a welcome message, a GSAP percentage counter (0→100%), and a thin warm-gradient progress bar — all fading away to reveal the portfolio. |
| 🪐 **Antigravity Hero Section** | Character-level floating text (`AntigravityText`) with independent per-character drift physics; word-level gradient headings (`FloatingHeading`) that bob in zero-gravity with shimmer; cursor-following spotlight; upward-shooting antigravity particle trail (Canvas 2D); ambient `GravityDebris` particles rising from below; parallax orbs; magnetic `MagneticBtn` with idle gravity float; a vertical "SAMI" watermark; and `SketchDivider` SVG editorial wave breaks. |
| 🖱️ **Dual-Ring Custom Cursor** | Glowing accent dot + lagging outer ring (custom `CursorDot`) with the global antigravity particle trail canvas (particles always float **up**). |
| 🌊 **Smooth Scrolling** | Studio-grade fluid scrolling powered by `@studio-freight/lenis` integrated with GSAP ScrollTrigger via a `scrollerProxy`. |
| ✨ **Cinematic Animations** | Blur-to-clear entrance animations and scroll-triggered reveals powered by GSAP ScrollTrigger. |
| 📂 **Interactive Projects** | Dynamic project cards fetched live from the CMS with hover effects and gradient backgrounds. |
| 🚀 **Horizontal Pin Scroll** | Unique scrolling mechanics for the Skills section with expanding active cards and Devicon-powered tech stack pills. |
| 📢 **Marquee Ticker** | Auto-scrolling ticker strip for visual flair between sections. |
| 💡 **CTA Banner** | Scroll-animated call-to-action section with glassmorphism styling. |
| ⏱️ **Live IST Clock** | A ticking, real-time precise clock embedded in the footer. |
| 🌗 **Dark / Light Theme** | Full theme toggle with persistent preference stored in `localStorage`, applied from the preloader through every section. |

### For the Owner (Admin Dashboard)
| Feature | Description |
|---------|-------------|
| 🔐 **Secure Login** | Password-protected admin dashboard at `/admin/login` with encrypted authentication and rate limiting. |
| 📊 **Overview Dashboard** | At-a-glance summary of all portfolio content. |
| 📦 **Manage Projects** | Add, edit, delete, reorder (drag-and-drop via `dnd-kit`), and toggle visibility of portfolio projects. |
| 🛠️ **Update Skills** | Add new technologies, proficiency levels, categories, and toggle visibility. |
| 📖 **Edit Bio & Timeline** | Keep your journey and experience completely up-to-date with drag-and-drop reordering. |
| 🎨 **Hero Editor** | Customize hero section content directly from the dashboard. |
| 🔗 **Social Links Editor** | Manage all your social media links in one place. |
| ⚡ **Instant Sync** | Changes made in the dashboard instantly update the public-facing portfolio via the live API. |

### Backend Architecture & Security
| Feature | Description |
|---------|-------------|
| 🔐 **Two-Token JWT Auth** | Stateless, highly secure authentication using short-lived Access Tokens (in memory) and long-lived `HttpOnly` Refresh Tokens (cookies). |
| 🛡️ **XSS & CSRF Protection** | Tokens stored properly — access token in memory, refresh token in a strictly scoped `HttpOnly` cookie. |
| 🔑 **Password Hashing** | `bcryptjs` with 12 salt rounds ensures maximum database security. |
| ⏱️ **Rate Limiting** | Login endpoint limited to 5 attempts per 15 minutes per IP via `express-rate-limit`. |
| ✅ **Input Validation** | All POST/PUT endpoints validated with `express-validator` (type, length, format checks). |
| 🪖 **HTTP Security Headers** | `Helmet.js` sets 11+ security headers (HSTS, X-Frame-Options, CSP, etc.). |
| 📋 **Request Logging** | HTTP request logging in development via `morgan`. |
| 📁 **File Uploads** | Image & document (PDF/DOC/DOCX) uploads up to 15MB via `multer`, served statically at `/uploads`. |
| 🗄️ **MongoDB Database** | Fast, flexible NoSQL schema using `Mongoose` ORM (with automatic `mongodb-memory-server` fallback in dev when `MONGO_URI` is unconfigured). |

---

## 🧠 System Architecture & Workflow

> Here is how data flows through **Smart Folio** to serve visitors and the administrator.

```mermaid
flowchart TD
    A([🌍 Public Visitor / 👤 Admin]) --> B[React Frontend\nVite]

    B -->|HTTP API Request| C[Express.js Backend\nNode.js]

    C --> D{Request Type?}

    D -->|Fetch Portfolio Data| E[(MongoDB\nProjects, Skills, Bio)]
    D -->|Admin Login| H{bcrypt\nPassword Check}
    D -->|CMS Update Action| JWT{JWT Auth\nValidation}

    JWT -->|✅ Valid Token| ADM[Execute Database Update]
    JWT -->|❌ Invalid Token| J([🚫 401 Unauthorized])

    H -->|✅ Valid| I[Return JWT Access & Refresh Tokens]
    H -->|❌ Invalid| J

    E --> M[JSON Response]
    ADM --> M
    I --> M

    M -->|Rendered via React + GSAP| N([🖥️ Antigravity UI shown to User])
```

---

### ⚙️ How It Works — Step by Step

1. **Visitor opens the website** → A cinematic walking character preloader plays: a welcome message fades in first, then a profile-view CSS-animated SVG figure walks with natural limb gait on a warm cream background (`#fff3e6`), a percentage counter ticks 0→100% in sync with a warm-gradient progress bar — then everything fades away.
2. **Homepage appears** → The React frontend loads with antigravity-themed GSAP animations: character-level floating text (`AntigravityText`), ambient gravity debris rising upward (`GravityDebris`), upward-shooting antigravity particle trails (Canvas 2D), and smooth scrolling via Lenis.
3. **Data is fetched** → The frontend requests the latest bio, projects, and skills from the Express backend via Axios (with automatic token-refresh interceptors).
4. **Backend queries the database** → Express talks to MongoDB to retrieve all visible data.
5. **Antigravity UI is rendered** → GSAP handles entrance animations with zero-gravity physics, and Lenis + ScrollTrigger take over for fluid motion.
6. **You (Admin) log in** → You go to `/admin/login`. Your password is verified against the bcrypt hash in the database.
7. **Tokens are issued** → You receive a short-lived Access Token in memory and a secure `HttpOnly` Refresh Token in your browser cookies.
8. **You manage content** → Every time you add a project or edit a skill, the backend verifies your Access Token before making the change in MongoDB. Drag-and-drop reordering is powered by `@dnd-kit`.

---

## 🛠️ Tech Stack

| Layer | Technology | Why? |
|-------|-----------|------|
| **Frontend Framework** | React.js (Vite 5) | Lightning-fast HMR and component-based UI |
| **Styling** | Tailwind CSS v3 + CSS Custom Properties | Utility-first with CSS variables for theme system |
| **Animations** | GSAP 3 + ScrollTrigger + CSS Keyframes | Industry-standard scroll, entrance & antigravity float animations |
| **Particle Effects** | Canvas 2D API | High-performance cursor-following antigravity particle trail system |
| **3D / WebGL** | Three.js | Global 3D instanced wave particle constellation (`ThreeBackground`) |
| **File Uploads** | Multer | Image and resume (PDF/DOC/DOCX) upload handling |
| **Smooth Scroll** | `@studio-freight/lenis` | Buttery smooth, lightweight scroll hijacking |
| **Drag & Drop** | `@dnd-kit/core` + `@dnd-kit/sortable` | Accessible, performant drag-and-drop reordering for admin CMS |
| **Icons** | Lucide React + Devicons | Consistent icon library + colored tech stack icons |
| **HTTP Client** | Axios | API calls with automatic JWT refresh interceptor |
| **Input Validation** | `express-validator` | Server-side validation and sanitization for all API endpoints |
| **Backend** | Node.js + Express | Fast, JavaScript-native REST API |
| **Request Logging** | Morgan | HTTP request logging for development debugging |
| **Database** | MongoDB + Mongoose | Flexible NoSQL document storage perfectly suited for a CMS |
| **Auth** | JWT (`jsonwebtoken`) + `bcryptjs` | Bulletproof, stateless secure authentication |
| **Security Headers** | `Helmet.js` | Automatic HTTP security headers (HSTS, CSP, XSS filter, etc.) |
| **Rate Limiting** | `express-rate-limit` | Brute-force protection on auth endpoints |
| **Notifications** | `react-hot-toast` | Elegant toast notifications for admin actions |
| **Routing** | `react-router-dom` v6 | Declarative, nested routing with protected routes |

---

## 📂 Project Structure

```
smart-folio/
│
├── 📁 backend/
│   ├── 📁 config/
│   │   ├── db.js               ← MongoDB connection setup (Atlas + dev in-memory fallback)
│   │   └── jwt.js              ← JWT token configuration & helpers
│   ├── 📁 controllers/
│   │   ├── auth.controller.js  ← Login, refresh, logout, session check
│   │   ├── portfolio.controller.js ← Bio & social links CRUD
│   │   ├── projects.controller.js  ← Projects CRUD + reorder + visibility
│   │   ├── skills.controller.js    ← Skills CRUD + visibility toggle
│   │   └── timeline.controller.js  ← Timeline CRUD + reorder
│   ├── 📁 middleware/
│   │   ├── auth.js             ← JWT verification middleware
│   │   ├── errorHandler.js     ← Global error handler
│   │   ├── rateLimiter.js      ← Login rate limiting (5 req / 15 min)
│   │   └── validate.js         ← express-validator rules for all endpoints
│   ├── 📁 models/
│   │   ├── Admin.model.js      ← Admin user schema
│   │   ├── Portfolio.model.js  ← Bio, social links schema
│   │   ├── Project.model.js    ← Project schema (order, visibility)
│   │   ├── Skill.model.js      ← Skill schema (category, proficiency)
│   │   └── Timeline.model.js   ← Timeline entry schema (order)
│   ├── 📁 routes/
│   │   ├── auth.routes.js      ← /api/auth/*
│   │   ├── portfolio.routes.js ← /api/portfolio
│   │   ├── projects.routes.js  ← /api/projects/*
│   │   ├── skills.routes.js    ← /api/skills/*
│   │   ├── timeline.routes.js  ← /api/timeline/*
│   │   └── upload.routes.js    ← /api/upload (Multer file & image uploads)
│   ├── 📁 scripts/
│   │   └── seed.js             ← Populates DB with initial admin & demo data
│   ├── 📁 uploads/             ← Uploaded images & resumes (served at /uploads)
│   ├── server.js               ← Main Express entry point (morgan + helmet + cors)
│   ├── .env                    ← Secret keys & DB URI (git-ignored)
│   └── .env.example            ← Example environment configuration
│
├── 📁 frontend/
│   ├── 📁 public/              ← Static assets & fallback project images
│   ├── 📁 src/
│   │   ├── 📁 admin/
│   │   │   ├── AdminLayout.jsx      ← Dashboard shell with sidebar navigation
│   │   │   ├── AdminLogin.jsx       ← Secure login page
│   │   │   ├── ProtectedRoute.jsx   ← Auth guard wrapper
│   │   │   └── 📁 pages/
│   │   │       ├── DashboardOverview.jsx ← At-a-glance content summary
│   │   │       ├── ProjectsManager.jsx   ← Projects CRUD + dnd-kit reorder
│   │   │       ├── SkillsManager.jsx     ← Skills CRUD + visibility toggle
│   │   │       ├── TimelineManager.jsx   ← Timeline CRUD + dnd-kit reorder
│   │   │       ├── AboutEditor.jsx       ← Bio text editor
│   │   │       ├── HeroEditor.jsx        ← Hero section content editor
│   │   │       └── SocialEditor.jsx      ← Social links manager
│   │   ├── 📁 api/
│   │   │   ├── axiosInstance.js     ← Axios config with silent token-refresh interceptor
│   │   │   ├── auth.api.js          ← Auth API calls
│   │   │   ├── portfolio.api.js     ← Portfolio API calls
│   │   │   ├── projects.api.js      ← Projects API calls
│   │   │   ├── skills.api.js        ← Skills API calls
│   │   │   └── timeline.api.js      ← Timeline API calls
│   │   ├── 📁 context/
│   │   │   ├── AuthContext.jsx      ← JWT auth state & token management
│   │   │   ├── PortfolioContext.jsx ← Global portfolio data provider
│   │   │   └── ThemeContext.jsx     ← Dark/light theme with localStorage
│   │   ├── 📁 portfolio/
│   │   │   ├── 📁 components/
│   │   │   │   ├── IntroScreen.jsx     ← Walking character preloader (CSS-animated SVG, cream bg, GSAP timeline)
│   │   │   │   ├── Navbar.jsx          ← Sticky nav with icon tabs & active section tracking
│   │   │   │   ├── Footer.jsx          ← Live IST clock + attribution
│   │   │   │   ├── CustomCursor.jsx    ← Global custom cursor provider (CursorProvider)
│   │   │   │   ├── MarqueeTicker.jsx   ← Auto-scrolling text ticker
│   │   │   │   ├── ThemeToggle.jsx     ← Dark/light mode switch
│   │   │   │   └── ThreeBackground.jsx ← Global 3D instanced wave particle background
│   │   │   ├── 📁 sections/
│   │   │   │   ├── HeroSection.jsx      ← Full antigravity hero: AntigravityText, FloatingHeading,
│   │   │   │   │                           MagneticBtn (idle float + magnetic pull), ParticleTrail (Canvas),
│   │   │   │   │                           GravityDebris, SketchDivider, CursorDot (dot + ring),
│   │   │   │   │                           spotlight orbs, SAMI watermark, stats bar
│   │   │   │   ├── AboutSection.jsx     ← Bio, stats, and journey overview
│   │   │   │   ├── SkillsSection.jsx    ← Horizontal pin-scroll skill cards
│   │   │   │   ├── ProjectsSection.jsx  ← Dynamic project showcase
│   │   │   │   ├── TimelineSection.jsx  ← Experience & education timeline
│   │   │   │   ├── CTABannerSection.jsx ← Call-to-action with glassmorphism
│   │   │   │   └── ContactSection.jsx   ← Contact form
│   │   │   └── 📁 data/
│   │   │       └── projects.js          ← FALLBACK_PROJECTS — static data when API is unavailable
│   │   ├── App.jsx               ← Main routing, GSAP/Lenis setup, IntroScreen orchestration
│   │   ├── main.jsx              ← React DOM entry point
│   │   └── index.css             ← Tailwind directives, CSS variables & custom scrollbar
│   │
│   ├── .env                    ← Frontend API URL config (git-ignored)
│   ├── .env.example            ← Example frontend environment configuration
│   ├── index.html                ← Entry HTML with Google Fonts
│   ├── vite.config.js            ← Vite bundler config
│   ├── tailwind.config.js        ← Tailwind theme extension
│   ├── postcss.config.js         ← PostCSS plugin config
│   └── package.json              ← Frontend dependencies
│
├── 📁 assets/
│   └── 📁 screenshots/           ← README screenshots
│
├── .gitignore
└── README.md                     ← You are here!
```

---

## 🚀 Getting Started (Local Setup)

> **Prerequisites**: You need [Node.js](https://nodejs.org/) (v18+) and a [MongoDB Atlas](https://www.mongodb.com/atlas) URI (or local MongoDB). In development mode, if `MONGO_URI` still contains `<username>` or `<password>`, the backend automatically falls back to `mongodb-memory-server`.

### Step 1 — Clone the Project
```bash
git clone https://github.com/abdulsami-S/smart-folio.git
cd smart-folio
```

### Step 2 — Set Up the Backend
```bash
cd backend
npm install
```

Copy the provided example environment file to create your own `.env` file:
```bash
# Linux / macOS
cp .env.example .env

# Windows (PowerShell)
Copy-Item .env.example .env
```

Open `backend/.env` and configure:
```env
MONGO_URI=mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/sami_portfolio?retryWrites=true&w=majority
JWT_SECRET=<generate-a-random-64-byte-hex>
REFRESH_SECRET=<generate-a-different-random-64-byte-hex>
JWT_EXPIRES_IN=15m
REFRESH_EXPIRES_IN=7d
ADMIN_USERNAME=sami
ADMIN_PASSWORD=your_secure_password
CLIENT_URL=http://localhost:5173
PORT=5001
```

> 💡 **Tip**: Generate secure JWT secrets with:
> ```bash
> node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
> ```

Seed the database with initial data:
```bash
npm run seed
# or: node scripts/seed.js
```

Start the backend server:
```bash
npm run dev
# API running at http://localhost:5001
```

### Step 3 — Set Up the Frontend
Open a new terminal window:
```bash
cd frontend
npm install
```

Copy the example environment file (`frontend/.env` defaults to `VITE_API_BASE_URL=http://localhost:5001/api`):
```bash
# Linux / macOS
cp .env.example .env

# Windows (PowerShell)
Copy-Item .env.example .env
```

Start the frontend development server:
```bash
npm run dev
# Website running at http://localhost:5173
```

---

## 📡 Key API Endpoints

| Method | Endpoint | What it does | Protected |
|--------|----------|--------------|-----------|
| `GET`  | `/`      | API health check | ❌ |
| `POST` | `/api/auth/login` | Authenticate admin & generate tokens | ❌ |
| `POST` | `/api/auth/refresh`| Rotate access token via HttpOnly cookie | ❌ |
| `POST` | `/api/auth/logout` | Clear refresh token cookie | ❌ |
| `GET`  | `/api/auth/me`   | Verify session and get admin profile | ✅ |
| `GET`  | `/api/portfolio` | Get main bio and social links | ❌ |
| `PUT`  | `/api/portfolio` | Update main bio and social links | ✅ |
| `GET`  | `/api/projects` | Get all visible projects | ❌ |
| `POST` | `/api/projects` | Add a new project | ✅ |
| `PUT`  | `/api/projects/:id` | Update an existing project | ✅ |
| `DELETE`| `/api/projects/:id` | Delete a project | ✅ |
| `PATCH`| `/api/projects/reorder` | Reorder projects | ✅ |
| `PATCH`| `/api/projects/:id/visibility` | Toggle project visibility | ✅ |
| `GET`  | `/api/skills` | Get all skills | ❌ |
| `POST` | `/api/skills` | Add a new skill | ✅ |
| `PUT`  | `/api/skills/:id` | Update an existing skill | ✅ |
| `DELETE`| `/api/skills/:id` | Delete a skill | ✅ |
| `PATCH`| `/api/skills/:id/visibility` | Toggle skill visibility | ✅ |
| `GET`  | `/api/timeline` | Get journey/timeline items | ❌ |
| `POST` | `/api/timeline` | Add a new timeline entry | ✅ |
| `PUT`  | `/api/timeline/:id` | Update a timeline entry | ✅ |
| `DELETE`| `/api/timeline/:id` | Delete a timeline entry | ✅ |
| `PATCH`| `/api/timeline/reorder` | Reorder timeline entries | ✅ |
| `POST` | `/api/upload` | Upload image or document (up to 15MB) | ❌ |

---

## ☁️ Deployment Architecture (Recommended)

| Service | Platform | Purpose |
|---------|----------|---------|
| Frontend | Vercel | Hosts the React/Vite UI with global edge caching |
| Backend | Render / Railway | Hosts the Express.js REST API |
| Database | MongoDB Atlas | Cloud-hosted NoSQL database |

> **Note**: Set `CLIENT_URL` in your backend `.env` to your Vercel deployment URL for CORS, and set `VITE_API_BASE_URL` in your Vercel frontend environment variables to your deployed backend URL (e.g., `https://your-api.onrender.com/api`).

---

## 🧠 What I Learned Building This

- ✅ How to build **character-level antigravity animations** with GSAP (`AntigravityText`) — each character drifts independently with randomized float distance, lateral drift, and rotation in zero gravity.
- ✅ How to build **word-level floating gradient headings** (`FloatingHeading`) with per-word `WebkitBackgroundClip: 'text'` gradients that bob independently — a technique used on premium editorial sites.
- ✅ How to create **CSS-animated SVG walking figures** in true profile view with natural bipedal gait: arm swing opposite to legs, head bob, foot contact, and ground shadow pulsing.
- ✅ How to build **upward-shooting antigravity particle trail systems** using the Canvas 2D API with reversed gravity physics (`vy` always negative) and radial glow gradients.
- ✅ How to construct robust, high-performance scroll animations using **GSAP ScrollTrigger** and **Lenis**, including horizontal pin-scroll sections and `scrollerProxy` integration.
- ✅ How to build a custom Content Management System (**CMS**) from scratch with **drag-and-drop reordering** (`@dnd-kit`) to completely decouple content from code.
- ✅ How to implement highly secure authentication using **HTTP-only cookies** and a dual-token (Access + Refresh) architecture with silent token refresh via Axios interceptors.
- ✅ How to design a complete **dark/light theme system** with CSS custom properties and React context that extends from the preloader through every section.
- ✅ How to compose multiple canvas-based effects (particle trail, dual-ring cursor dot) alongside GSAP animations without performance conflicts.

---

## 🎯 Purpose

This project was built to elevate my personal brand by showcasing an absolute mastery of modern web technologies. Instead of a standard static website, I aimed to build an agency-quality, full-stack platform that acts as both a visual centerpiece and a functional, scalable application — with a distinctive **antigravity** design language that sets it apart from every other portfolio on the internet.

---

## 👨‍💻 Author

<div align="center">

**Shaik Abdul Sami**

</div>

---

<div align="center">

## ⭐ If You Like This Project

**Give it a star on GitHub — it really helps!** ⭐

</div>
