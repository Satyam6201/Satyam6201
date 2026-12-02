<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=2500&pause=900&color=2563EB&center=true&vCenter=true&width=720&lines=Satyam+Kumar+Mishra+%E2%80%94+Full+Stack+Engineer;MERN+%2B+Next.js+%7C+Distributed+Caching+%7C+Generative+AI;10%2C000%2B+req%2Fmin+Systems+%7C+1%2C100%2B+DSA+Problems+Solved" alt="Typing SVG" />

<p>
  <img src="https://komarev.com/ghpvc/?username=Satyam6201&label=PROFILE+VIEWS&color=0f172a&style=for-the-badge" alt="Profile Views" />
  <img src="https://img.shields.io/github/followers/Satyam6201?style=for-the-badge&color=2563eb&label=Followers&logo=github" alt="Followers" />
  <img src="https://img.shields.io/badge/Status-Full%20Stack%20Developer%20%40%20Linkapi%20Tech-22C55E?style=for-the-badge" alt="Current Role" />
</p>

<p>
  <a href="mailto:satyamkmishraa@gmail.com"><img src="https://img.shields.io/badge/Email-satyamkmishraa%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://www.linkedin.com/in/satyam-kumar-mishra-dev/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://satyam-devfolio.vercel.app"><img src="https://img.shields.io/badge/Portfolio-Visit-111827?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://leetcode.com/u/SatyamMIshra62"><img src="https://img.shields.io/badge/LeetCode-1100%2B%20Solved-FFA116?style=for-the-badge&logo=leetcode&logoColor=white" alt="LeetCode" /></a>
</p>

</div>

---

## Summary

Full Stack Software Engineer (`B.Tech CSE, 2022–2026`) specializing in **MERN Stack, Next.js, TypeScript, Redis, and Generative AI (RAG, LangChain, LLM Pipelines)**. Currently building production fintech modules at **Linkapi Tech Pvt Ltd** for **ICICI Bank**. Focused on high-concurrency backend architecture, sub-50ms API performance, strict security boundaries (JWT, RBAC, OAuth, rate limiting), and automated CI/CD delivery.

| Engineering Metric | Impact |
| :--- | :--- |
| **Throughput & Latency** | Engineered Node.js clustered backends sustaining **10,000+ req/min** at **<45ms** API latency |
| **Database Optimization** | Reduced DB load by **68%** via Redis caching and cut query latency by **35–40%** via compound indexing & aggregation pipelines |
| **Real-Time Scale** | Sustained **5,000+ simultaneous WebSocket connections** (Socket.IO + Redis Pub/Sub) and **10,000+ concurrent users** |
| **Quality & Delivery** | **85%+ Jest/Postman test coverage** and **40% faster** release cycles via Docker + GitHub Actions CI/CD |
| **Problem Solving** | **1,100+ DSA problems** solved in Java on LeetCode with a **400+ day** streak |

---

## Professional Experience

### Full Stack Trainee Developer — Linkapi Tech Pvt Ltd (New Delhi, On-site)
`Sep 2026 – Present`
- Developed a production banking plugin for **ICICI Bank** using **React.js, Next.js, Node.js, and Express.js**, serving **1,000+ customers**.
- Built secure RESTful APIs with **JWT authentication and Role-Based Access Control (RBAC)** to protect sensitive customer financial data.
- Optimized **MongoDB** queries and API response paths, reducing latency by **40%** under high user traffic.

### Full Stack Developer (Intern) — Code Innovative Technologies (Remote)
`Feb 2026 – Aug 2026`
- Engineered production-facing modules using **Next.js, React.js, Node.js, and MongoDB**, driving core business workflows.
- Architected **15+ secure RESTful APIs** with **JWT authentication and RBAC**, enforcing strict tenant/data isolation.
- Automated **CI/CD pipelines via GitHub Actions and Docker**, cutting deployment cycle times by **40%** with zero-downtime releases.

### Software Development Intern — Software Beatz (Remote)
`Oct 2025 – Feb 2026`
- Developed full-stack web applications using **React.js, Node.js, Express.js, and MongoDB** following modular MVC architecture.
- Optimized high-traffic MongoDB queries using **compound indexing and aggregation pipelines**, slashing API latency by **35%**.
- Authored **Jest unit tests** and automated **Postman test suites**, achieving **85%+ test coverage** and preventing production regressions.

---

## System Architecture Blueprint

A high-level pattern I apply across production real-time and AI-powered systems:

```mermaid
flowchart LR
    Client["Client (Next.js / React 19)"] -->|"HTTPS / WSS"| Gateway["API Gateway + Redis Sliding-Window Rate Limiter"]
    Gateway -->|"JWT / RBAC Auth"| Cluster["Node.js Clustered Workers (Express + Socket.IO)"]
    Cluster -->|"Cache Hit (<5ms) & Pub/Sub"| Redis[("Redis Cluster")]
    Cluster -->|"Indexed Queries / Aggregations"| DB[("MongoDB / PostgreSQL + Prisma")]
    Cluster -->|"RAG + Streaming Prompts"| LLM["LangChain / OpenRouter / OpenAI / Vapi AI"]
```

---

## Technical Skills

| Domain | Technologies & Concepts |
| :--- | :--- |
| **Languages** | Java, JavaScript (ES6+), TypeScript, SQL, HTML5, CSS3, Python (fundamentals) |
| **Frontend** | React.js, Next.js, Redux, Zustand, TanStack Query, Tailwind CSS, Shadcn UI, DaisyUI, Bootstrap, Responsive Design |
| **Backend & Security** | Node.js, Express.js, REST APIs, MVC Architecture, Microservices (fundamentals), Socket.IO, WebRTC, JWT, RBAC, OAuth, API Security |
| **Databases & Caching** | MongoDB, PostgreSQL, MySQL, Prisma ORM, Firebase, Redis (Caching & Pub/Sub), Indexing & Query Optimization |
| **Generative AI** | OpenAI API, LangChain, LangGraph, Prompt Engineering, LLM Integration, RAG (fundamentals), AI Chatbot Development, Vapi AI |
| **Testing & DevOps** | Jest, Postman, Git, GitHub, GitHub Actions (CI/CD), Docker (fundamentals), Vercel, Render, AWS (IAM, EC2, S3), Agile/Scrum |
| **CS Fundamentals** | Data Structures & Algorithms, OOP, DBMS, Operating Systems, System Design, SDLC |

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,js,ts,react,nextjs,redux,tailwind,nodejs,express,mongodb,postgresql,prisma,redis,docker,githubactions,aws,jest,postman" alt="Tech Stack Icons" />
</p>

---

## Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### [MockMate AI](https://github.com/Satyam6201/MockMate-AI)
**AI Interview & ATS Resume Architect**

`React.js` `Node.js` `Express.js` `MongoDB` `Redis` `Socket.IO` `LangChain` `OpenRouter` `Firebase Auth` `Stripe` `Docker` `CI/CD`

- Architected a high-concurrency platform using **Node clustering**, processing **10,000+ req/min** at **<45ms** API latency.
- Engineered a **distributed Redis caching layer** cutting database load by **68%** and sustaining **5,000+ simultaneous WebSocket connections** via Socket.IO Pub/Sub.
- Built a **RAG resume-parsing pipeline** with OpenRouter LLMs achieving **98.4% contextual question accuracy** and **75% faster** mock evaluation.
- Developed an ATS Resume Builder with real-time scoring (**99% ATS compatibility**), atomic credit deduction, and vector PDF export (**2,500+ exports/hr**).

</td>
<td width="50%" valign="top">

### [Connectify](https://github.com/Satyam6201/Connectify)
**Real-Time Chat & Video Platform**

`React 19` `Node.js` `Express.js` `MongoDB` `Redis` `Stream SDK (WebRTC)` `Zustand` `TanStack Query` `Tailwind CSS` `JWT` `Docker`

- Architected a real-time chat and HD video platform integrating **Stream WebRTC/Chat SDK** for sub-second communication.
- Engineered high-throughput backend infrastructure supporting **10,000+ concurrent users** and **1,000+ req/sec**.
- Cut database query latency by **45%** via **distributed Redis caching**.
- Secured and containerized services with **JWT/HTTP-only cookies**, **Redis sliding-window rate limiting (100 req/min)**, and **Docker Compose** for zero-downtime deployment.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [DentAIva](https://github.com/Satyam6201/DentAIva)
**AI-Powered Dental SaaS Platform**

`Next.js` `TypeScript` `PostgreSQL` `Prisma` `Clerk` `OpenAI API` `LangChain` `Vapi AI` `Tailwind CSS`

- Integrated an **AI voice assistant** (Vapi AI + OpenAI) for automated appointment booking and patient triage.
- Designed a normalized **PostgreSQL + Prisma** schema covering patients, appointments, doctors, and billing.
- Implemented **Clerk authentication** with role-scoped views for patients and clinic administrators.

</td>
<td width="50%" valign="top">

### [Grocerin](https://github.com/Satyam6201/Grocerin)
**Full-Stack E-Commerce Platform**

`React.js` `Node.js` `Express.js` `MongoDB` `Stripe API` `Cloudinary` `Redux Toolkit`

- Built **Stripe checkout** workflows alongside cart, wishlist, and order management REST APIs.
- Implemented separate **Admin and Seller dashboards** protected by JWT authentication and RBAC.
- Deployed on Vercel with a **GitHub Actions CI pipeline** and **Cloudinary** media optimization.

</td>
</tr>
</table>

> **More repositories:** [github.com/Satyam6201?tab=repositories](https://github.com/Satyam6201?tab=repositories)

---

## Education & Achievements

### Education
| Qualification | Institution | Score | Duration |
| :--- | :--- | :--- | :--- |
| **B.Tech, Computer Science & Engineering** | Radharaman Institute of Technology & Science | CGPA 8.17 / 10 | 2022 – 2026 |
| **Senior Secondary (XII)** | S.N.B.N. Watson +2, Madhubani, Bihar | 71.4% | 2021 – 2022 |

### Achievements & Certifications
- **Winner, Innovative Project Award** — College Tech Expo 2025.
- **1,100+ DSA Problems Solved** on LeetCode (Java), maintaining a **400+ day coding streak**.
- **Technical Mentorship** — Mentored **250+ engineering students** through hands-on Java and Full-Stack workshops.
- **Certifications**: Full Stack Development (`Code Innovative Technologies`), Software Development Internship (`Software Beatz`), Java Programming Masterclass (`Apna College`), Web Development (`Apna College`).

---

## GitHub Achievements, Analytics & Contribution Snake

<div align="center">

<a href="https://github.com/ryo-ma/github-profile-trophy">
  <img src="https://github-profile-trophy.vercel.app/?username=Satyam6201&theme=tokyonight&no-frame=true&no-bg=true&margin-w=10&column=7" alt="GitHub Trophies" />
</a>

<br/><br/>

<img src="https://github-readme-stats.vercel.app/api?username=Satyam6201&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true&count_private=true" height="165" alt="GitHub Stats" />
<img src="https://streak-stats.demolab.com?user=Satyam6201&theme=tokyonight&hide_border=true&date_format=M%20j%5B%2C%20Y%5D" height="165" alt="GitHub Streak" />

<br/>

<img src="https://leetcard.jacoblin.cool/SatyamMIshra62?theme=dark&font=JetBrains%20Mono&ext=heatmap" height="175" alt="LeetCode Stats" />

<br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=Satyam6201&theme=tokyo-night&hide_border=true&area=true" width="100%" alt="GitHub Activity Graph" />

<br/>

<!-- Animated Contribution Snake Game -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Satyam6201/Satyam6201/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Satyam6201/Satyam6201/output/github-contribution-grid-snake.svg" />
  <img alt="github contribution grid snake animation" src="https://raw.githubusercontent.com/Satyam6201/Satyam6201/output/github-contribution-grid-snake-dark.svg" />
</picture>

</div>

---

<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=14&duration=2200&pause=900&color=2563EB&center=true&vCenter=true&width=520&lines=%24+git+status+%E2%80%94+building+scalable+systems;%24+echo+%22Open+to+engineering+discussions+%26+collaborations%22" alt="Footer Terminal" />
</div>
