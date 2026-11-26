# showcase-astro-cv

> A fast static curriculum vitae and personal portfolio website powered by the Astro 5 web framework, Tailwind CSS 3, and component-driven static site generation (SSG).

**Inception (First Commit):** `2022-11-25` • **Batch / Horizon:** `batch-2021-2022` • **Architecture Domain:** `Static Site Generation / Astro & Vercel`

---

## 📌 Architecture & Overview

`astro-cv` is a performance-optimized curriculum vitae static website engineered with Astro 5 and Tailwind CSS. Leveraging Astro's zero-JavaScript-by-default architecture, the application compiles all presentation components down to pure static HTML and CSS at build time, yielding near-perfect Core Web Vitals and instant first contentful paint (FCP).

The project is structured into atomic layout and presentation components isolating distinct professional resume sections: contact information, work experience, academic education, spoken languages, soft skills, technical proficiencies, and legal clauses.

```
+-------------------------------------------------------------------------+
|                               astro-cv                                  |
|                                                                         |
|  [ User Browser / Search Engine ]                                       |
|         |                                                               |
|         | HTTP GET / (Static HTML/CSS - 0kb JS)                         |
|         v                                                               |
|  +--------------------+                                                 |
|  | src/pages/index.astro                                                |
|  +---------+----------+                                                 |
|            |                                                            |
|            v                                                            |
|  +--------------------+                                                 |
|  | Layout.astro       | (Root HTML5 Shell & Metadata)                   |
|  +---------+----------+                                                 |
|            |                                                            |
|            +-----------------------+-----------------------+            |
|            |                       |                       |            |
|            v                       v                       v            |
|  +--------------------+  +--------------------+  +--------------------+ |
|  | Info.astro         |  | Work.astro         |  | School.astro       | |
|  | (Contact & Links)  |  | (Employment Hist.) |  | (Degrees & MIT)    | |
|  +--------------------+  +--------------------+  +--------------------+ |
|            |                       |                       |            |
|            v                       v                       v            |
|  +--------------------+  +--------------------+  +--------------------+ |
|  | Language.astro     |  | Soft.astro         |  | It.astro           | |
|  | (Spoken Langs)     |  | (Soft Skills)      |  | (Tech Proficiencies| |
|  +--------------------+  +--------------------+  +--------------------+ |
+-------------------------------------------------------------------------+
```

* **Context:** Personal developer resume and online portfolio crafted to demonstrate modern Static Site Generation (SSG), atomic component decomposition, and zero-runtime overhead styling.
* **Key Patterns:**
  * **Zero-JS Island Architecture:** Complete generation of static semantic HTML with zero clientside JavaScript execution.
  * **Componentized Resume Schema:** Modular division of CV domains across dedicated `.astro` files.
  * **Atomic Tailwind Integration:** Global CSS utility orchestration powered by `@astrojs/tailwind`.

---

## 🛠 Tech Stack

* **SSG Engine & Framework:** Astro ^5.16.7
* **CSS Framework:** Tailwind CSS ^3.4.1, `@astrojs/tailwind` ^6.0.2
* **Runtime & Package Management:** Node.js (>= 18), npm
* **Deployment Target:** Vercel / Cloudflare Pages / GitHub Pages

---

## ✨ Features & Endpoints

* **Lightning-Fast Static Delivery:** Sub-second page loads with zero hydration penalty.
* **Responsive Visual Hierarchy:** Tailored grid and flexbox layouts optimized for mobile, tablet, and widescreen viewports.
* **Modular CV Sections:** Granular components covering Work Experience, Academic Background, Spoken Languages, and Technical Competencies.
* **SEO & Social Sharing Tags:** OpenGraph and Twitter card meta tag configurations in `Layout.astro`.

### Resume Component Structure

| Component | Path | Description |
|---|---|---|
| `Layout` | `src/layouts/Layout.astro` | Root HTML shell, favicon, SEO meta tags, and global fonts. |
| `Info` | `src/components/Info.astro` | Personal bio, location, contact coordinates, and social handles. |
| `Work` | `src/components/Work.astro` | Chronological professional work history and responsibilities. |
| `School` | `src/components/School.astro` | Academic milestones, degrees, and certifications. |
| `Language` | `src/components/Language.astro` | Spoken language proficiencies and CEFR levels. |
| `Soft` | `src/components/Soft.astro` | Interpersonal and organizational soft skill badges. |
| `It` | `src/components/It.astro` | Technical skill matrices, frameworks, and tooling. |
| `Legal` | `src/components/Legal.astro` | Data processing consent clauses (GDPR compliance). |

---

## 🚀 Getting Started

### Prerequisites

* Node.js `>= 18.14.0`
* npm `>= 9.0.0`

### Installation

```bash
# Clone the repository
git clone https://github.com/fabogit/showcase-astro-cv.git
cd showcase-astro-cv

# Install dependencies
npm install
```

### Running the Application

```bash
# Start Astro local development server (default port: 4321)
npm run dev

# Build production static bundle (outputs to dist/)
npm run build

# Preview production build locally
npm run preview
```

Open [http://localhost:4321](http://localhost:4321) in your browser to inspect the CV.

---

## 📄 License & Author

Developed by [@fabogit](https://github.com/fabogit).
