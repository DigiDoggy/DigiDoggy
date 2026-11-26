<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=26&duration=3500&pause=800&color=4F9DDE&center=true&vCenter=true&width=600&lines=Hi%2C+I'm+Ilja+%F0%9F%91%8B;Junior+Full-Stack+Developer;Java+%E2%80%A2+Spring+Boot+%E2%80%A2+React+%E2%80%A2+TypeScript;Based+in+Estonia+%F0%9F%87%AA%F0%9F%87%AA" alt="Typing intro" />

<p>
  <a href="https://www.linkedin.com/in/samalea-74868122b/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:ilja.samalea@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <img src="https://img.shields.io/badge/Open%20to%20work-2EA44F?style=for-the-badge&logo=github&logoColor=white" alt="Open to work"/>
</p>

</div>

---

## 🧑‍💻 About me

I'm a **junior full-stack developer** from Estonia who enjoys building complete applications — from the database and secure REST/GraphQL APIs to a responsive React interface.

- 🎓 Graduate of **kood/Jõhvi** and **Software Development Academy**
- ⚙️ Backend focus: **Java, Spring Boot, Spring Security, JWT, PostgreSQL**
- 🧪 Dockerised stacks, **Flyway** migrations and automated tests (**JUnit, Testcontainers, Vitest, Playwright**)
- 🤖 I build with **AI coding assistants** — I define the requirements, review the code and test the result
- 🤝 Team projects with Git flow, code reviews and shared task boards; solo projects from idea to Docker
- 🗣️ Estonian, English, Russian
- 💼 **Open to junior Java / full-stack roles — Tallinn, remote or relocation**

---

## 🛠️ Tech stack

<p align="center">
  <b>Backend</b><br/>
  <img src="https://skillicons.dev/icons?i=java,spring,nodejs,graphql&theme=dark" alt="Backend"/>
</p>
<p align="center">
  <b>Frontend</b><br/>
  <img src="https://skillicons.dev/icons?i=react,ts,js,html,css,bootstrap&theme=dark" alt="Frontend"/>
</p>
<p align="center">
  <b>Databases</b><br/>
  <img src="https://skillicons.dev/icons?i=postgres,mysql,mongodb&theme=dark" alt="Databases"/>
</p>
<p align="center">
  <b>Tools & DevOps</b><br/>
  <img src="https://skillicons.dev/icons?i=git,github,docker,maven,linux,idea,vscode,postman&theme=dark" alt="Tools"/>
</p>

---

## 🚀 Featured projects

### 🛒 [I Love Shopping](https://github.com/DigiDoggy/I-love-shopping) — e-commerce backend (in progress)
<img src="https://img.shields.io/badge/Java_21-ED8B00?style=flat-square&logo=openjdk&logoColor=white"/> <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white"/> <img src="https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white"/> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/> <img src="https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white"/>

A modular Spring Boot backend for an online shop (app / auth / catalog / common modules). Solo project, focused on authentication so far.
- Registration with request/response DTOs, MapStruct, Bean Validation and BCrypt
- JWT authentication, Google and GitHub OAuth2 login, reCAPTCHA v3, two-factor (TOTP) prototype
- Next: catalog API, tests and Flyway-managed schema

---

### 💘 [Match-me](https://github.com/DigiDoggy/social-network) — matchmaking social app (team project)
<img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white"/> <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB"/> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/> <img src="https://img.shields.io/badge/GraphQL-E10098?style=flat-square&logo=graphql&logoColor=white"/> <img src="https://img.shields.io/badge/WebSocket-010101?style=flat-square&logo=socketdotio&logoColor=white"/> <img src="https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white"/>

A web app for meeting new people: recommended profiles, friends, photo uploads and **real-time chat and online status**.
- Authentication and authorization with **Spring Security + JWT**
- Real-time messaging via **WebSockets**
- **GraphQL** alongside a layered REST API (controllers → services → DTOs)
- My part: profile editing in React (custom hook + API layer) and the GraphQL profile mutation

---

### 📚 [KidsVocabulary](https://github.com/DigiDoggy/KidsVocabulary) — word-learning app for children
<img src="https://img.shields.io/badge/Java_21-ED8B00?style=flat-square&logo=openjdk&logoColor=white"/> <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white"/> <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB"/> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>

A family app: a parent prepares weekly word sets, a child practises spelling them and earns points towards a monthly report, plus word games and a "word garden" for review. Solo project, built with an AI coding assistant.
- Domain core (scoring, rounds, monthly reports) separated from services and REST controllers
- JWT access tokens with rotating refresh tokens in httpOnly cookies
- Optional AI word suggestions (Gemini / OpenAI-compatible) with validation and a dictionary fallback
- Tests: JUnit 5 + Testcontainers, Vitest, Playwright end-to-end, accessibility checks
- UI in Estonian, Russian and English; runs with `docker compose up`

---

### 🔦 [Light Hunter](https://github.com/DigiDoggy/Light-Hunter) — multiplayer browser game (team project)
<img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white"/> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black"/> <img src="https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white"/> <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>

A real-time multiplayer game where players compete in a dark maze using flashlights, bonuses and special abilities. Includes a single-player mode with bots.
- My part: the game timer (pause / resume) and passing bot settings from the UI through Node.js to the Python bots

---

<div align="center">

### 📫 Let's connect!
I'm always happy to talk about junior roles, team projects or anything Java & Spring.

<img src="https://komarev.com/ghpvc/?username=DigiDoggy&color=4F9DDE&style=flat-square&label=Profile+views" alt="Profile views"/>

</div>
