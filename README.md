<!-- ===== ANIMATED HEADER ===== -->
<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=30&duration=2800&pause=900&color=0EA5E9&center=true&vCenter=true&width=1000&lines=Hi%2C+I'm+Himanshu+Yadav+%F0%9F%91%8B;Full-Stack+Engineer;I+ship+production+apps+from+scratch;Next.js+%C2%B7+React+%C2%B7+TypeScript+%C2%B7+PostgreSQL" alt="Himanshu Yadav" />
</p>

<p align="center">
  <a href="mailto:himanshu.work.2325@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://www.linkedin.com/in/himanshuyadavwork/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <img src="https://komarev.com/ghpvc/?username=Piro-Programmer&style=for-the-badge&color=0e75b6" alt="Profile views"/>
</p>

<p align="center">
  I build <b>complete, production-grade web applications from scratch</b> — owning the full lifecycle from database schema to pixel-perfect UI to cloud deploy.<br/>
  💬 Open to <b>Full-Stack / Frontend Engineering</b> opportunities — let's talk.
</p>

<!-- ===== TECH STACK — MAIN FOCUS ===== -->
<h2 align="center">🚀 My Tech Stack</h2>

<p align="center"><i>The tools I use to take ideas all the way to production</i></p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=ts,js,react,nextjs,tailwind&perline=5" alt="Frontend stack" />
</p>
<p align="center"><b>Frontend</b> — TypeScript · React 19 · Next.js 16 · Tailwind v4 · shadcn/ui · Zustand</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=nodejs,postgres,sequelize,html&perline=5" alt="Backend stack" />
</p>
<p align="center"><b>Backend &amp; Data</b> — Node.js · PostgreSQL · Sequelize ORM · JWT (jose) · REST APIs</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=cloudflare,git,github,vscode&perline=5" alt="Cloud & tooling" />
</p>
<p align="center"><b>Cloud &amp; Tooling</b> — Cloudflare R2 · Railway · Git · GitHub · ESLint</p>

<p align="center">
  <img src="https://img.shields.io/badge/shadcn/ui-000000?style=for-the-badge&logo=shadcnui&logoColor=white" alt="shadcn/ui"/>
  <img src="https://img.shields.io/badge/Zustand-443E38?style=for-the-badge&logo=react&logoColor=white" alt="Zustand"/>
  <img src="https://img.shields.io/badge/Railway-0B0D0E?style=for-the-badge&logo=railway&logoColor=white" alt="Railway"/>
  <img src="https://img.shields.io/badge/MCP-7C3AED?style=for-the-badge&logo=anthropic&logoColor=white" alt="MCP"/>
</p>

<br/>

---

<!-- ===== FEATURED PROJECT ===== -->
### 🛠️ Featured Project — Metplast

> **A full-fledged B2B e-commerce platform built entirely from scratch** for a plastics & piping manufacturer — storefront, customer accounts, admin dashboard, and a complete order pipeline. Production-deployed and serving real customers.

**Built with:** Next.js 16 (App Router) · React 19 · TypeScript · Tailwind v4 · shadcn/ui · PostgreSQL · Sequelize · Cloudflare R2 · Railway

#### What's inside

🛒 **Customer Storefront**
- Server-rendered product catalog with category filtering & live search
- Cart with persisted state (Zustand) and a frictionless WhatsApp + PDF checkout flow
- **Phone + OTP** customer authentication and a self-serve account / order-history area
- MDX-powered blog with content negotiation

🧑‍💼 **Admin Dashboard**
- Secure JWT-authenticated admin panel (bcrypt-hashed credentials)
- Full product CRUD with **Cloudflare R2** image uploads (cloud object storage)
- Order management pipeline with status stages and an **append-only notes history**
- Data tables powered by TanStack Table, stats dashboard

📄 **Order Engine**
- Auto-generated **Purchase Order PDFs** (pdf-lib) customers can download or send over WhatsApp
- Relational data model: Products → Orders → Order Items, with real SQL migrations

🤖 **Agentic Commerce (the cutting-edge part)**
- A **Model Context Protocol (MCP) server** exposing the catalog as tools AI agents can call
- `llms.txt`, `llms-full.txt`, `openapi.json` and dedicated **agent-discovery endpoints** so LLMs and autonomous agents can find and shop the catalog
- Markdown content negotiation — every product & blog page is machine-readable

🔒 **Production hardening & SEO**
- Content-Security-Policy + COOP/CORP security headers, request rate limiting
- JSON-LD structured data, dynamic sitemap & robots, Google Search Console verified
- Deployed on Railway with managed PostgreSQL and CI via GitHub PR workflow

---

<!-- ===== AI INTERVIEW PREP PLATFORM ===== -->
### 🤖 Featured AI Project — Interview Lab

> **An AI-powered interview preparation platform** that helps candidates prepare for specific job roles using their job description, resume, and personal background.

🔗 **[View Repository](https://github.com/Piro-Programmer/AI_POWERED_INTERVIEW_PLATFORM)**  
🚀 **[Try the Live Demo](https://ai-powered-interview-platform-hywork.vercel.app/)**

Interview Lab transforms a job description into a structured, role-specific interview preparation report instead of generic interview advice.

**Built with:** React · Vite · Node.js · Express.js · MongoDB · Groq API · Gemini fallback · JWT · Zod · Vercel · Render

#### What it does

- Analyzes a job description against the candidate's profile and optional resume
- Generates an AI-powered match score
- Produces technical and behavioral interview questions
- Explains the intent behind each interview question
- Provides suggested answers and answer guidance
- Identifies skill gaps with severity levels
- Creates a personalized five-day preparation plan
- Highlights skill gaps directly inside the job description
- Provides a practice mode with typing or browser speech-to-text answers
- Scores practice answers from 0–10 across structure, specificity, relevance, and clarity
- Supports STAR-focused evaluation for behavioral questions
- Saves reports, preparation progress, and practice attempts to MongoDB
- Includes report history with search, sorting, filtering, and progress tracking

#### Engineering highlights

- Full-stack MERN application with a React and Vite frontend
- Express REST API with protected routes and HTTP-only JWT cookies
- Optional PDF resume upload and text extraction
- Structured AI responses validated with Zod schemas
- Automatic AI response retry handling
- Atomic per-user daily AI quotas in MongoDB
- Rate limiting, input validation, security headers, and request limits
- Automated backend and frontend testing
- CI/CD pipeline that tests changes before deployment
- Frontend deployed on Vercel and backend deployed on Render

---

### 📊 GitHub Stats

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=Piro-Programmer&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" alt="GitHub Stats"/>
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Piro-Programmer&layout=compact&theme=tokyonight&hide_border=true&langs_count=8&hide=css,scss,dockerfile" alt="Top Languages"/>
</p>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=Piro-Programmer&theme=tokyonight&hide_border=true" alt="GitHub Streak"/>
</p>

---

### 📫 Let's Connect

I'm actively open to **full-stack and frontend engineering roles**. If you're a recruiter, hiring manager, or fellow engineer who likes what you see — reach out, I'd love to chat.

<p align="center">
  <a href="mailto:himanshu.work.2325@gmail.com"><img src="https://img.shields.io/badge/Email_Me-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://www.linkedin.com/in/himanshuyadavwork/"><img src="https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
</p>

<p align="center"><i>⭐️ Thanks for visiting — feel free to explore my pinned repositories!</i></p>
