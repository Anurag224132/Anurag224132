<h1 align="center">Hi 👋, I'm Anurag Pandey</h1>
<h3 align="center">Backend Developer · Java & Spring Boot · Scalable, Observable Systems</h3>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&duration=3000&pause=1000&center=true&vCenter=true&width=700&lines=Java+%7C+Spring+Boot+%7C+Microservices;ML+service+latency+cut+88%25+(800ms+%E2%86%92+95ms);40%2B+REST+APIs+built;650%2B+DSA+problems+solved" alt="Java, Spring Boot and microservices. 88% latency reduction, 40+ REST APIs, 650+ DSA problems" />
</p>

<p align="center">
  <a href="https://linkedin.com/in/anurag224132"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:1pandeyanurag1@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://leetcode.com/Anurag224132"><img src="https://img.shields.io/badge/LeetCode-650%2B-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode" /></a>
  <img src="https://komarev.com/ghpvc/?username=Anurag224132&style=for-the-badge&color=0e75b6&label=VIEWS" alt="Profile views" />
</p>

---

## 🚀 About Me

- 🎓 **B.Tech CSE**, Lovely Professional University (2022–2026) · CGPA 8.54 · Dean's Top 10%
- 💼 **Former Backend Developer Intern** at [FloBiz / myBillBook](https://mybillbook.in), a Series B fintech with ~1M users
- 🔭 Building **SkillSpark**, an AI-powered recruitment platform
- 🌱 Learning system design, distributed systems, Kubernetes and AWS / GCP

## 💡 Impact at a Glance

| Area | Result |
|------|--------|
| 🚀 ML service latency (SkillSpark) | p99 ~800ms → ~95ms (**88% lower**) with Redis caching + Gunicorn tuning |
| 💰 External API calls (Currency Wallet) | **~90% fewer** with TTL-based Redis caching |
| ⚙️ API surface (SkillSpark) | **40+ REST APIs** |
| 🏗️ Ops automation (FloBiz) | ~**4 hours/day** saved |
| ⚡ Load testing (Currency Wallet) | **10,000+ TPS** with ACID transactions |

---

## 🛠️ Tech Stack

**Languages** (strong: Java, SQL, Python · familiar: JavaScript, TypeScript, Ruby)<br/>
<img src="https://skillicons.dev/icons?i=java,python,js,ts,ruby" alt="Java, Python, JavaScript, TypeScript, Ruby" />

**Backend**<br/>
<img src="https://skillicons.dev/icons?i=spring,nodejs,express,rails,flask" alt="Spring, Node.js, Express, Rails, Flask" />

**Data**<br/>
<img src="https://skillicons.dev/icons?i=postgres,mysql,mongodb,redis" alt="PostgreSQL, MySQL, MongoDB, Redis" />

**DevOps & Observability**<br/>
<img src="https://skillicons.dev/icons?i=docker,git,maven,githubactions,grafana,postman" alt="Docker, Git, Maven, GitHub Actions, Grafana, Postman" />

**Frontend**<br/>
<img src="https://skillicons.dev/icons?i=react,tailwind,html,css" alt="React, Tailwind, HTML, CSS" />

**Security:** JWT · RBAC · TOTP 2FA · Spring Security · OAuth2 basics · Refresh token rotation<br/>
**Architecture:** Microservices · Event-driven · Resilience4j · Spring Cloud Gateway<br/>
**AI / ML:** spaCy (NER) · TF-IDF · Cosine similarity

---

## 💼 Experience

### Backend Developer Intern · FloBiz (myBillBook)
*Dec 2025 – Mar 2026 · Remote · Java 17, Spring Boot 3, PostgreSQL, Maven*

- Built **8+ REST endpoints** for MyCashFlo payment tracking, with state-machine status transitions (`PENDING → CONFIRMED → RECONCILED`) handling **10,000+ daily transactions**.
- Designed an **event-driven payment reminder pipeline** with Spring Events, removing manual follow-ups and saving ~4 hours/day.
- Agreed API contracts with a 3-person frontend team and delivered all commitments over 4 sprints.

---

## 🚀 Featured Projects

### 💼 SkillSpark · AI-Powered Job Matching
*Oct 2025 – Present*

[Backend](https://github.com/Anurag224132/Job-Recommendation-backend-spring-boot) · [Frontend](https://github.com/Anurag224132/skill-spark-frontend-springboot-version) · [ML Service](https://github.com/Anurag224132/Job-Recommendation-ML)

`Spring Boot 3` `React` `PostgreSQL` `Redis` `Flask` `spaCy` `Docker` `Grafana`

```mermaid
flowchart LR
  UI[React] --> GW[Spring Cloud Gateway] --> API[Spring Boot API]
  API --> DB[(PostgreSQL)]
  API --> R[(Redis)]
  API --> ML[Flask ML service]
```

<details>
<summary><b>Highlights</b></summary>

- Role-based access for Students, Recruiters and Admins with JWT and refresh token rotation
- Resume parsing and job matching with spaCy NER, TF-IDF and cosine similarity (**~78% relevance** on test resumes)
- p99 latency cut from ~800ms to ~95ms; handles ~200 concurrent requests
- Rate limiting and a Resilience4j circuit breaker, with keyword-match fallback if the ML service fails
- Grafana + Actuator dashboards for JVM, latency and connection pool metrics

</details>

### 💰 Currency Wallet · Multi-Currency P2P Payments
*Apr 2026* · [Repository](https://github.com/Anurag224132/CurrencyExchangeProject)

`Spring Boot` `PostgreSQL` `Redis` `Docker` `TOTP`

<details>
<summary><b>Highlights</b></summary>

- Real-time FX conversion with rates refreshed every 5 minutes and cached in Redis
- TOTP 2FA for transfers above ₹10,000, on top of JWT
- Normalized schema with composite indexes, constraints and audit logs
- **10,000+ TPS** in load testing with ACID guarantees

</details>

---

## 📊 GitHub Activity

<p align="center">
  <img height="170" src="https://github-stats-extended.vercel.app/api?username=Anurag224132&show_icons=true&theme=tokyonight&hide_border=true" alt="GitHub stats" />
  <img height="170" src="https://github-stats-extended.vercel.app/api/top-langs/?username=Anurag224132&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=Anurag224132&theme=tokyonight&hide_border=true" alt="GitHub streak" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=Anurag224132&theme=tokyo-night&area=true&hide_border=true" alt="Contribution graph" />
</p>

<p align="center">
  <img src="https://leetcard.jacoblin.cool/Anurag224132?theme=dark&font=Nunito&ext=contest&border=0&radius=10" alt="LeetCode stats" />
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Anurag224132/Anurag224132/output/github-contribution-grid-snake-dark.svg" alt="Contribution snake" />
</p>

---

## 📜 Certifications

- ☁️ Cloud Computing, NPTEL (Oct 2024)
- 🧩 DSA with C++, Board Infinity (Jun 2024)
- 🌐 Web Development, LinkedIn Learning (Feb 2023)

<p align="center"><i>⚡ I get genuinely excited about reducing API latency. Let's connect!</i></p>
