# PROJECT REPORT: ICRTEC 2027 WEB PORTAL
## Modern 3D Interactive Web Application for Academic Conference Management

---

### **Project Metadata**
* **Project Name:** ICRTEC 2027 Official Web Portal (`nie-ieee-conference`)
* **Event:** 2nd International Conference on Recent Trends in Electronics and Communication (ICRTEC 2027)
* **Organizing Institution:** The National Institute of Engineering (NIE), Mysuru, Karnataka, India
* **Technical Co-Sponsors:** IEEE ComSoC Bangalore Chapter, IEEE CAS Bangalore Chapter, IEEE Bangalore Section
* **Conference Dates:** September 16–17, 2027
* **Conference Theme:** *"Artificial Intelligence and Sustainability in Electronics and Communication"*
* **Target Publication:** IEEE Xplore Digital Library
* **Technology Stack:** React 19, Vite 8, Three.js, Framer Motion, Lucide React, Oxlint, Modern CSS3 & HTML5

---

## 1. Executive Summary

The **ICRTEC 2027 Conference Web Portal** is a high-performance, single-page web application engineered to serve as the global digital gateway for the *2nd International Conference on Recent Trends in Electronics and Communication*. Organized by **The National Institute of Engineering (NIE), Mysuru**, in technical co-sponsorship with **IEEE ComSoC** and **IEEE CAS Bangalore Sections**, the portal facilitates paper submissions, delegate registrations, technical program dissemination, committee showcases, and transit navigation for researchers and scholars worldwide.

Unlike conventional academic conference websites which are static and text-heavy, this platform merges **rigorous institutional standards** with **cutting-edge web visual engineering**. It features custom Three.js WebGL particle constellations, an automated 2D Canvas fallback engine, 3D mouse-tracking tilt interactions, real-time dual-currency fee calculations (INR/USD), and a responsive modular architecture.

---

## 2. Problem Statement & Motivation

### 2.1 Challenges in Traditional Academic Portals
1. **Static and Cluttered Information Architecture:** Most conference websites overwhelm prospective authors with dense text, poorly organized committee listings, and unclear track details.
2. **Poor Mobile Responsiveness & Accessibility:** International delegates access event information across smartphones, tablets, and desktops. Many legacy platforms fail to deliver an intuitive mobile experience.
3. **Disjointed Submission & Payment Workflows:** Complex pricing structures (early-bird vs. regular, IEEE member vs. non-member, domestic INR vs. international USD) often lead to confusion during registration.
4. **Lack of Visual Identity:** Modern prestigious academic conferences require an authoritative and engaging digital identity that reflects advanced research domains such as AI, VLSI, 6G, and Sustainable Computing.

### 2.2 Proposed Solution
The ICRTEC 2027 portal addresses these challenges through:
- **Centralized Data Governance:** A single source of truth (`src/data/conferenceData.js`) separating presentation logic from conference data, making updates effortless.
- **Engaging Visual Storytelling:** Immersive 3D visual elements (constellations, orbital node spheres, tilt cards) while maintaining 60 FPS performance.
- **Clear Information Pathways:** Dedicated sections for 10 research tracks, submission deadlines, IEEE Xplore guidelines, multi-currency registration matrices, and local Mysuru transit advice.
- **Fail-Safe Rendering:** A custom Canvas 2D fallback that guarantees seamless rendering even if WebGL is disabled or unsupported on older devices.

---

## 3. Host Institution & Sponsoring Bodies

| Organization | Role | Key Details |
| :--- | :--- | :--- |
| **The National Institute of Engineering (NIE), Mysuru** | Organizing Host | Established in 1946; 2nd oldest engineering college in Karnataka; Autonomous institution under VTU; NAAC 'A' Grade & NBA accredited; 30,000+ global alumni. |
| **IEEE ComSoC Bangalore Chapter** | Technical Co-Sponsor | IEEE Communications Society regional chapter providing technical backing, peer-review oversight, and keynote sponsorship. |
| **IEEE CAS Bangalore Chapter** | Technical Co-Sponsor | IEEE Circuits and Systems Society chapter supporting tracks in microelectronics, VLSI, and integrated systems. |
| **IEEE Bangalore Section** | Technical Co-Sponsor | Regional governing section overseeing IEEE compliance and proceedings pipeline. |
| **IEEE NIE Student Branch (STB16211)** | Host Student Chapter | Active student branch coordinating event logistics, volunteer management, and technical tracks. |

---

## 4. Technical Specifications & Architecture

### 4.1 Technology Stack Overview

```
+-----------------------------------------------------------------------+
|                            USER INTERFACE                             |
|        Google Fonts (Inter / Manrope)  |  Lucide Icons  | CSS3         |
+-----------------------------------------------------------------------+
                                   |
+-----------------------------------------------------------------------+
|                        PRESENTATION LAYER                             |
|  React 19 Components (Functional Components, Custom Hooks, State)     |
|  Animations: Framer Motion (Transitions, Staggered Reveals, Modals)    |
+-----------------------------------------------------------------------+
                                   |
+-----------------------------------------------------------------------+
|                      3D & GRAPHICS ENGINE LAYER                       |
|   Three.js (WebGL Scene, BufferGeometry, Points, Mouse Raycasting)    |
|   Custom 2D Canvas Fallback Engine (Resilient Waveform & Wireframes)  |
|   Tilt3D Engine (Perspective Transforms & Specular Reflection)        |
+-----------------------------------------------------------------------+
                                   |
+-----------------------------------------------------------------------+
|                         DATA & LOGIC LAYER                            |
|        Centralized Conference Data Store (src/data/conferenceData.js) |
+-----------------------------------------------------------------------+
                                   |
+-----------------------------------------------------------------------+
|                    BUILD, LINTING & DEPLOYMENT                        |
|       Vite 8 (ESM Bundler) | Oxlint (Linter) | Vercel Deployment      |
+-----------------------------------------------------------------------+
```

### 4.2 Core Dependencies

| Package | Version | Purpose |
| :--- | :--- | :--- |
| `react` & `react-dom` | `^19.2.8` | Core frontend library for declarative component-based UI rendering. |
| `vite` | `^8.3.0` | Next-generation frontend build tool providing instant Hot Module Replacement (HMR). |
| `three` | `^0.186.0` | WebGL 3D rendering library for background constellation and orbital simulations. |
| `framer-motion` | `^13.2.0` | Production-ready motion and gesture library for scroll-triggered reveals and modals. |
| `lucide-react` | `^1.45.0` | Clean, modular SVG iconography for tracks, actions, and contact elements. |
| `oxlint` | `^1.81.0` | Ultra-fast Rust-based JavaScript/JSX linter ensuring code quality. |

---

## 5. System Modules & Functional Components

The web application is structured into 20 modular sections and 5 shared 3D utilities:

### 5.1 Global Interactive & 3D Components (`src/components/common/`)

1. **`Background3D.jsx` (Ambient WebGL & 2D Fallback Scene):**
   - Renders a floating constellation particle system with undulating cybernetic grid planes.
   - Computes dynamic distances between particles and draws connection lines when vertices approach proximity thresholds.
   - Adapts dynamically to window resizing, mouse coordinates, and scroll velocity.
   - Includes an embedded, zero-dependency **2D Canvas fallback engine** that automatically triggers if WebGL context creation fails.

2. **`Hero3DCanvas.jsx` (3D Interactive Orbiting Sphere):**
   - Renders a mathematical Fibonacci sphere composed of 85 distributed nodes enclosed within an inclined orbital ring.
   - Smoothly follows user cursor movements using inertia and target rotation damping (`rotX += (targetRotX - rotX) * 0.05`).

3. **`Tilt3D.jsx` (Specular 3D Perspective Card Wrapper):**
   - Implements a card hover effect calculating mouse entry vectors, tilt angles, and dynamic specular glare gradients.

4. **`ScrollProgress.jsx`:**
   - Displays a slim, high-contrast gradient reading progress bar fixed to the top viewport edge.

5. **`FloatingFAB.jsx` (Floating Action Button):**
   - Quick-access floating action trigger for immediate paper submission or registration navigation.

---

### 5.2 Application Sections (`src/components/`)

| Section Component | Target Section ID | Description & Functional Capabilities |
| :--- | :--- | :--- |
| **`Navbar.jsx`** | `#top` | Sticky, semi-transparent navigation bar with glassmorphism blur effect, mobile drawer toggle, active link highlights, and instant "Submit Paper" CTA. |
| **`Hero.jsx`** | `#hero` | High-impact visual landing containing conference title, IEEE co-sponsorship credentials, dates, venue, CMT direct submission links, and 3D canvas integration. |
| **`QuickActions.jsx`**| `#quick-actions`| 5 interactive shortcut cards (Submit Paper, Register, Important Dates, Brochure, Contact Desk) with 3D tilt. |
| **`Countdown.jsx`** | `#countdown` | Live time-delta calculation countdown clock targeting September 16, 2027 (Days, Hours, Minutes, Seconds). |
| **`About.jsx`** | `#about` | Comprehensive narrative on conference objectives, IEEE sponsorship, single-blind peer-review policies, and 4 key value propositions. |
| **`NIESection.jsx`** | `#nie` | Dedicated institution profile highlighting NIE’s 1946 foundation, autonomous VTU status, NAAC 'A' grade, and R&D infrastructure. |
| **`Stats.jsx`** | `#stats` | Numerical metric showcase (350+ Papers, 600+ Delegates, 90+ Institutions, 20+ Countries). |
| **`Speakers.jsx`** | `#speakers` | Distinguished keynote speakers showcase (IISc, TUM Germany, Qualcomm 6G R&D, NITK) with detailed bio modals. |
| **`Tracks.jsx`** | `#tracks` | Grid of the **10 Core Technical Research Tracks**; clicking any card opens an in-depth modal listing specific subtopics. |
| **`Publication.jsx`** | `#publication` | IEEE Xplore publishing terms, 6-page IEEE two-column template download links, CrossCheck similarity standards, and Microsoft CMT submission guide. |
| **`Timeline.jsx`** | `#timeline` | Milestone chronological roadmap highlighting status (Completed, Active, Upcoming) for submissions, notifications, and conference dates. |
| **`Awards.jsx`** | `#awards` | Recognition criteria for *Best Research Paper*, *Best Student Research Paper*, and *Best Ph.D. Dissertation Award*. |
| **`Registration.jsx`** | `#registration` | **Dynamic Currency Switcher (INR / USD)** presenting fee structures across 6 delegate categories for Early-Bird vs. Regular deadlines. |
| **`Committee.jsx`** | `#committee` | Comprehensive governance hierarchy: Chief Patrons, Patrons, General Chairs, Organizing Chairs, Oversight Committee, Advisory Board, and Technical Program Committee. |
| **`Venue.jsx`** | `#venue` | Travel and logistics guide to Mysuru (Air via MYQ/BLR, Vande Bharat Rail, Expressway Bus, Local Transit) with embedded map cues. |
| **`Gallery.jsx`** | `#gallery` | High-resolution historical photo gallery of ICRTEC 2023 edition (lamp lighting, VIP dais, keynote sessions, paper presentations). |
| **`Sponsors.jsx`** | `#sponsors` | Categorized sponsor showcase featuring IEEE ComSoC, IEEE CAS, VTU, and industry partners. |
| **`FAQ.jsx`** | `#faq` | Interactive animated accordion answering crucial questions on eligibility, plagiarism, formatting, hybrid presentation options, and receipts. |
| **`Contact.jsx`** | `#contact` | Interactive Secretariat inquiry desk with form state handling, category filtering, and instant validation. |
| **`Footer.jsx`** | `#footer` | Institutional links, IEEE copyright notices, developer attribution, and dynamic site visit counter. |

---

## 6. Technical Tracks Breakdown

The conference spans ten multidisciplinary research tracks:

1. **Track 01:** Intelligent Communication, Electromagnetics and Signal Technologies (5G-Advanced/6G, RIS, Terahertz, MIMO)
2. **Track 02:** Sustainable Electronics, VLSI and Embedded Intelligence (Ultra-Low-Power VLSI, TinyML, Neuromorphic Chips)
3. **Track 03:** Responsible AI, Data Analytics and Sustainable Computing (XAI, Green Data Centers, LLMs, Privacy-Preserving ML)
4. **Track 04:** Smart Energy Systems and Sustainable Mobility (Smart Grids, EV Powertrains, BMS, V2G)
5. **Track 05:** Autonomous Systems and Sustainable Industry (UAVs/UGVs, Digital Twins, Industry 5.0, Swarm Robotics)
6. **Track 06:** Intelligent and Resilient Built Environment (Smart Buildings, BIM, Structural Health Monitoring, GIS)
7. **Track 07:** Computational Science, Advanced Materials and Emerging Technologies (HPC, Quantum Computing, 2D Materials)
8. **Track 08:** Smart Sensing, Instrumentation and Connected Systems (MEMS/NEMS, Metrology, IIoT, Sensor Fusion)
9. **Track 09:** Intelligent Healthcare and Bioelectronic Systems (Bio-signal Processing, Point-of-Care Diagnostics, IoMT)
10. **Track 10:** Digital Technologies for Agriculture, Environment and Sustainable Society (Precision Farming, Drone Remote Sensing)

---

## 7. Registration Matrix & Fee Architecture

The registration engine provides real-time currency conversion between Indian Rupees (₹) and US Dollars ($), incorporating early-bird discounts:

| Delegate Category | Early-Bird (INR) | Regular (INR) | Early-Bird (USD) | Regular (USD) |
| :--- | :---: | :---: | :---: | :---: |
| **IEEE Student Members** | ₹ 5,000 | ₹ 6,000 | $ 80 | $ 100 |
| **Non-IEEE Student Members** | ₹ 6,500 | ₹ 7,500 | $ 110 | $ 130 |
| **IEEE Faculty / Academicians** | ₹ 7,000 | ₹ 8,500 | $ 120 | $ 150 |
| **Non-IEEE Faculty / Academicians** | ₹ 8,500 | ₹ 10,000 | $ 140 | $ 175 |
| **Industry Professionals** | ₹ 10,000 | ₹ 12,500 | $ 180 | $ 220 |
| **Attendee / Delegate (No Paper)** | ₹ 2,000 | ₹ 2,500 | $ 40 | $ 50 |

*Note: All fees are inclusive of 18% GST and grant access to proceedings, keynote sessions, and conference kits.*

---

## 8. Key Implementation Innovations

### 8.1 Resilient 3D Graphics Pipeline
To ensure universal accessibility across diverse devices (from high-end workstations to budget mobile phones):
- The portal attempts to initialize a WebGL context with hardware acceleration.
- If WebGL is blocked, restricted by corporate firewalls, or unsupported, the engine transparently swaps to the **Canvas 2D Waveform Fallback** without crashing or displaying blank screens.

### 8.2 Single Source of Truth (`conferenceData.js`)
Rather than hardcoding dates, names, or fee tiers throughout multiple JSX templates:
- All content is centralized in a structured JavaScript object.
- Any change to submission deadlines or keynote speakers automatically reflects across the Countdown, Timeline, QuickActions, and Footer components simultaneously.

### 8.3 Fluid Responsive Design System
- Built on a modern CSS variable architecture (`--primary`, `--primary-dark`, `--accent-blue`, `--bg-dark`, etc.).
- Responsive breakpoints handle seamless scaling across 4K displays, laptop viewports, tablets, and smartphones.
- Micro-interactions (card hover elevations, button shine effects, and modal backdrops) provide an app-like feel.

---

## 9. Installation, Setup & Deployment

### 9.1 Development Environment Setup
```bash
# Clone the repository
git clone https://github.com/Nchethan12/Conference-website.git
cd Conference_Website

# Install project dependencies
npm install

# Launch development server with HMR
npm run dev
```

### 9.2 Building for Production
```bash
# Execute Oxlint static code analysis
npm run lint

# Build optimized production bundle
npm run build

# Preview production build locally
npm run preview
```

### 9.3 Deployment Configuration (`vercel.json`)
The application includes single-page application routing rewrite configuration:
```json
{
  "rewrites": [
    {
      "source": "/(.*)",
      "destination": "/index.html"
    }
  ]
}
```

---

## 10. Conclusion & Future Scope

The **ICRTEC 2027 Web Portal** demonstrates how modern web standards, lightweight 3D graphics, and responsive UI engineering can elevate academic conference management. It delivers an authoritative, highly aesthetic, and friction-free experience for researchers, reviewers, and attendees.

### Potential Future Enhancements:
1. **Integrated Microsoft CMT / EasyChair API Bridge:** Live submission status checks directly from the portal.
2. **Automated Registration Payment Gateway:** Direct integration with Razorpay / Stripe for instantaneous payment processing and receipt generation.
3. **Live Virtual Stream Room:** Dedicated portal viewports for streaming keynote addresses and parallel hybrid tracks.
4. **Interactive Campus AR/3D Wayfinding:** Interactive 3D map of the NIE campus guiding in-person delegates between auditorium halls and session rooms.

---
*Report generated from project source code and architecture specifications.*
