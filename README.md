<p align="center">
  <img src="assets/banner.webp" width="100%" alt="Himanshu Yadav: Full-Stack Engineer, Software Engineer, SDE, Software Developer. I build and ship web products for real businesses." />
</p>

<p align="center">
  <a href="mailto:himanshu.work.2325@gmail.com"><img src="https://img.shields.io/badge/Email_me-10243A?style=for-the-badge&logo=gmail&logoColor=white" alt="Email me"/></a>
  <a href="https://www.linkedin.com/in/himanshuyadavwork/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"/></a>
  <a href="https://ai-powered-interview-platform-hywork.vercel.app/"><img src="https://img.shields.io/badge/Try_AI_Interview_Lab-FFE14A?style=for-the-badge" alt="Try AI Interview Lab"/></a>
  <img src="https://komarev.com/ghpvc/?username=Piro-Programmer&style=for-the-badge&color=0e75b6" alt="Profile views"/>
</p>

<p align="center">
  I take web products from an empty database to a live product: schema, API, interface, payments, tests and deployment.<br/>
  <b>Open to full-stack and frontend engineering roles.</b>
</p>

<table align="center">
  <tr>
    <td align="center"><b>3</b><br/><sub>products live<br/>in production</sub></td>
    <td align="center"><b>155</b><br/><sub>merged pull requests across<br/>the four projects below</sub></td>
    <td align="center"><b>302</b><br/><sub>automated tests<br/>on AI Interview Lab</sub></td>
    <td align="center"><b>300+</b><br/><sub>products in the live<br/>Linoleum House catalogue</sub></td>
  </tr>
</table>

## Featured work

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://www.linoleumhouse.com/"><img src="assets/linoleum-house.webp" alt="Linoleum House home page: a bedroom with the headline Make your house feel like home"/></a>
      <h3>Linoleum House</h3>
      <p>Online store and admin panel for a home-furnishing shop trading since 1972.</p>
      <p><a href="https://www.linoleumhouse.com/"><b>Visit the live store</b></a> · <a href="#linoleum-house-1">How it's built</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://metplasts.com/"><img src="assets/metplast.webp" alt="Metplast home page: a catalogue of brass and plastic pipe fittings"/></a>
      <h3>Metplast</h3>
      <p>B2B ordering platform for a pipes and fittings supplier.</p>
      <p><a href="https://metplasts.com/"><b>Visit the live site</b></a> · <a href="#metplast-1">How it's built</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://ai-powered-interview-platform-hywork.vercel.app/"><img src="assets/interview-lab.webp" alt="AI Interview Lab landing page: Every job description is a list of interview questions in disguise"/></a>
      <h3>AI Interview Lab</h3>
      <p>AI interview-prep SaaS with practice feedback and paid plans.</p>
      <p><a href="https://ai-powered-interview-platform-hywork.vercel.app/"><b>Try it live</b></a> · <a href="https://github.com/Piro-Programmer/AI_POWERED_INTERVIEW_PLATFORM"><b>Read the code</b></a> · <a href="#ai-interview-lab-1">How it's built</a></p>
    </td>
    <td width="50%" valign="top">
      <img src="assets/kaws.webp" alt="KAWS, Ayurveda and wellness centre, pre-launch client website"/>
      <h3>KAWS</h3>
      <p>Website for a residential Ayurveda and wellness centre, built in a two-developer team.</p>
      <p><b>Pre-launch</b> · <a href="#kaws-1">What I built</a></p>
    </td>
  </tr>
</table>

<sub>Linoleum House, Metplast and KAWS are client projects, so their code is private. I'm happy to walk through it on a call.</sub>

---

### Linoleum House

<a href="https://www.linoleumhouse.com/"><img align="right" height="22" src="assets/live-store.svg" alt="Live store: linoleumhouse.com"/></a>**Sole developer · 38 merged pull requests**

Customers browse, confirm their mobile number with an SMS code, and place an order that the shop finalises by phone. Staff run products, collections and orders from the admin panel.

- **Catalogue at scale:** an import pipeline turns the client's spreadsheet into reviewed, structured products, now 300+ live across bedding, curtains, carpets, flooring and more
- **Fast images:** every upload is checked by its actual bytes, stripped of metadata, resized to three WebP widths and served from Cloudflare R2
- **Server-checked orders:** price, stock and quantity are checked again on the server, then saved in one database transaction with a snapshot of each product
- **Race-safe SMS codes:** attempts are claimed with atomic updates, so parallel guesses can't slip past the limit
- **Back office:** eight-stage order pipeline, internal notes, negotiated prices and purchase-order PDFs
- **Found by people and AI agents:** live sitemap, structured data, `llms.txt`, OpenAPI and a read-only [MCP](https://modelcontextprotocol.io) server for the catalogue

`Next.js 16` `React 19` `TypeScript` `PostgreSQL` `Sequelize` `Tailwind CSS 4` `Zod` `Cloudflare R2` `Railway` `GitHub Actions`

---

### Metplast

<a href="https://metplasts.com/"><img align="right" height="22" src="assets/live-site.svg" alt="Live site: metplasts.com"/></a>**Built end to end · 68 merged pull requests**

Contractors and dealers fill an order book and send a quote request. The Metplast team agrees prices and moves each order through to delivery.

- **Storefront:** searchable catalogue, per-product quantity rules, a persistent order book, and accounts with order history and reordering
- **Phone-first sign-in:** SMS one-time codes with rate limiting, and no passwords for customers to remember
- **Admin dashboard:** pipeline value and conversion rate, product management with image uploads, negotiated pricing and an append-only notes history
- **Purchase orders:** PDFs generated on the server from the agreed prices
- **Agent-ready:** an MCP server lets AI assistants search the catalogue, and product and blog pages are also served as Markdown
- **Hardened:** Content Security Policy, cross-origin isolation headers and rate limits

`Next.js 16` `React 19` `TypeScript` `PostgreSQL` `Sequelize` `Tailwind CSS 4` `shadcn/ui` `Zustand` `Cloudflare R2` `Railway`

---

### AI Interview Lab

<a href="https://ai-powered-interview-platform-hywork.vercel.app/"><img align="right" height="22" src="assets/live-app.svg" alt="Live app: AI Interview Lab"/></a><a href="https://github.com/Piro-Programmer/AI_POWERED_INTERVIEW_PLATFORM"><img align="right" height="22" src="assets/source-code.svg" alt="Source code on GitHub"/></a>**Solo project · 40 merged pull requests** · <a href="https://github.com/Piro-Programmer/AI_POWERED_INTERVIEW_PLATFORM/actions/workflows/ci-cd.yml"><img align="absmiddle" src="https://github.com/Piro-Programmer/AI_POWERED_INTERVIEW_PLATFORM/actions/workflows/ci-cd.yml/badge.svg" alt="CI/CD status"/></a>

Paste a job description and get a match score, likely questions, your skill gaps and a five-day plan. Then practise out loud and get scored feedback on every answer.

- **Reliable AI output:** every response is validated against a Zod schema with automatic retries, and the model provider (Groq or Gemini) can be switched by configuration
- **Live streaming:** report sections appear as the model writes them, over server-sent events
- **Practice mode:** speak or type on a two-minute clock, get a 0–10 score on four criteria and a stronger version of your answer
- **Real subscriptions:** Razorpay monthly plans with upgrades, downgrades and cancellation, signed webhooks, and safe handling of duplicate or out-of-order events
- **Cost control:** AI allowances are reserved atomically per user, with site-wide request and token caps
- **Accounts:** Google sign-in, password reset by email, and an admin dashboard with an audit log

`React` `Vite` `Node.js` `Express 5` `MongoDB` `Groq` `Razorpay` `Vitest` `Playwright` `Vercel` `Render`

<details>
<summary><b>See the CI/CD pipeline and its 302 automated tests</b></summary>
<br/>

```mermaid
flowchart LR
  A["Pull request"] --> B["Backend<br/>189 tests"]
  A --> F["Frontend<br/>lint, 101 tests, build"]
  A --> E["End to end<br/>12 Playwright journeys"]
  B & F & E --> G["Merge to main"]
  G --> R["Deploy API<br/>Render"]
  R --> H["Health check reports<br/>the tested commit"]
  H --> V["Deploy UI<br/>Vercel"]
  V --> S["Smoke-test<br/>the live site"]
```

- Only the parts that changed are tested, so runs stay quick
- The API ships before the interface, so a new frontend never talks to an old backend
- Automatic host deploys are off: only a commit that passed its tests can go live

</details>

---

### KAWS

<a href="#kaws-1"><img align="right" height="22" src="assets/pre-launch.svg" alt="Pre-launch"/></a>**Two-developer team · 9 merged pull requests**

I joined my teammate's Next.js build and delivered these parts of the site:

- **Temple section:** a new page with visiting hours, FAQs and structured data, linked through the menu, footer and sitemap
- **Publishing safeguard:** the build fails if the temple page is approved while a required detail is missing, so incomplete information can't reach visitors
- **Accessible video testimonials:** a click-to-play player with captions, transcripts, keyboard focus handling and error recovery. Nothing but the poster loads until someone presses play
- **Real photography:** replaced stock images across the Senior Living, Gaushala, Treatments and About pages

`Next.js 16` `React 19` `JavaScript` `CSS Modules` `Motion` `Cloudflare R2` `Vercel`

---

## Tech stack

| | |
|---|---|
| **Frontend** | <img src="https://skillicons.dev/icons?i=ts,js,react,nextjs,vite,tailwind,sass" height="36" alt="TypeScript, JavaScript, React, Next.js, Vite, Tailwind CSS, Sass"/> |
| **Backend and data** | <img src="https://skillicons.dev/icons?i=nodejs,express,postgres,mongodb,sequelize,python,fastapi" height="36" alt="Node.js, Express, PostgreSQL, MongoDB, Sequelize, Python, FastAPI"/> |
| **Testing and delivery** | <img src="https://skillicons.dev/icons?i=vitest,githubactions,vercel,cloudflare,git" height="36" alt="Vitest, GitHub Actions, Vercel, Cloudflare, Git"/> |
| **Also** | Playwright · Zod · Razorpay · Groq · MCP · Railway · Render · shadcn/ui |

## More I've built

| Project | What it does | Stack |
|---|---|---|
| [**SeatDesk**](https://github.com/Piro-Programmer/seatdesk-intercity) | Seat booking for intercity buses, with passenger, operator and conductor roles and refunds | Python · FastAPI · SQLAlchemy |
| [**SecondSelf**](https://github.com/Piro-Programmer/Second_AI-Brain_Agent) | AI second brain that links your notes, URLs and PDFs into a knowledge graph and answers questions from them | Python · Groq · RAG · Streamlit |
| [**EdgeDash**](https://github.com/Piro-Programmer/Edgedash-AI) | Scheduled agent that finds job listings, scores the fit and shows which skills to learn next | Python · LLM agents |
| [**AI Resume Analyzer**](https://github.com/Piro-Programmer/ai_resume_analyzer) | Scores a resume against a job description and suggests fixes | JavaScript · Serverless |

## Let's talk

Hiring for a full-stack or frontend role, or have a product that needs building? Email me at **[himanshu.work.2325@gmail.com](mailto:himanshu.work.2325@gmail.com)** or message me on **[LinkedIn](https://www.linkedin.com/in/himanshuyadavwork/)**.

<sub>Project figures as of December 2026.</sub>
