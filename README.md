# Carlos Barreiro

<img src="https://komarev.com/ghpvc/?username=BarreiroReSird&color=grey&style=flat" alt="Profile views" />

Junior Software Developer based in Braga, Portugal, with a focus on full-stack development. I mainly work with C#/.NET, SQL Server, JavaScript and modern frontend frameworks, while also exploring new languages, technologies and tools. Currently looking for my first full-time software development role.

- LinkedIn: [linkedin.com/in/barreirocarlos](https://www.linkedin.com/in/barreirocarlos/)
- Email: barreiro3carlos@gmail.com

## Background

I graduated in Computer Systems Engineering from Universidade Politécnica do Cávado e do Ave (UPCA) in 2026. My most recent internship was at UPCA, where I built a system to import and analyse data from the Concurso Nacional de Acesso, Portugal's national higher education admission process. That meant a .NET and Entity Framework Core backend, a migration from Microsoft Access to SQL Server, T-SQL stored procedures for the institutional statistics, and an administration dashboard in Vue.js, with GitHub Actions running the tests.

Before that I did frontend internships at PARTTEAM & OEMKIOSKS, AFA Cycles and E.Leclerc, working with HTML, CSS, JavaScript and PHP.

## Ambitious Project: Kora

**Kora**: Open-source (AGPLv3) personal health tracker designed as a zero-cost, real-time, multi-device monorepo running entirely on Cloudflare's free tier: Vue 3 + TypeScript + Tailwind PWA on the frontend, and Cloudflare Workers (Hono), Durable Objects (WebSockets) and D1 (SQLite) on the backend, with JWT auth and a bilingual pt-PT/en UI. The goal is strict per-user data isolation for metrics such as weight, sleep, vitals and clinical notes, plus CSV/JSON import/export.

Currently at day zero: the architecture and alpha scope are defined in docs, and implementation is just starting.

Link: https://github.com/GRUS-HQ/Kora

## Projects

### Personal

**The Mean Machine**: Bilingual (EN/PT) React 19 + Vite + Tailwind CSS 4 website I built for the amateur engineering team from Portugal that won Red Bull Soapbox in 2018 and took part in Red Bull Flugtag in 2024, with photo galleries for each event. Deployed on Cloudflare Workers.

Link: https://themeanmachine.grushq.workers.dev/

**FindByName**: A dependency-free Windows tool (PowerShell 3.0+ with a Batch fallback for older systems) that searches every drive by file or folder name and creates a timestamped folder of `.lnk` shortcuts on the Desktop, so you can inspect leftovers from uninstalled programs safely, since it never moves or deletes anything. Fully bilingual (PT/EN), documented for non-technical users, released under GPL-3.0.

Link: https://github.com/BarreiroReSird/FindByName

**JobApplicationTracker**: A WPF desktop app in C#/.NET and SQLite for tracking job applications, status changes, interview dates and basic response metrics, with a dashboard and reports. Built after managing applications in a spreadsheet got unwieldy.

Status: public but still in alpha. The app is functional, but some features may change and parts of the UI are still being refined.

Link: https://github.com/BarreiroReSird/JobApplicationTracker

**EarthFate**: A browser RPG where you create a character, train its stats and fight random opponents. The Angular 11 client talks to a rebuilt Node.js and Express API persisted on Google Sheets, with JWT authentication, bcrypt password hashing, rate limiting and a Jest test suite. Rewritten after the original backend went offline.

Status: functional but far from complete. The API is rebuilt and has its own tests, but the game and API have not been tested together yet.

Link (game): https://github.com/BarreiroReSird/EarthFateGame  
Link (API): https://github.com/BarreiroReSird/EarthFateApi

**DevBible**: A collection of developer references, including commands, snippets and quick guides covering architecture, distributed systems, languages, databases, security, web, practices, platforms and career topics. Initiated by GRUS HQ, licensed CC BY-SA 4.0 and open to contributions.

Link: https://github.com/GRUS-HQ/DevBible

I am also building The Fantasy Grid, a Formula 1 team management game in C#/.NET (WPF and SQLite, with a simulation engine covered by xUnit tests), and Togetherly, an Android app in Kotlin and Jetpack Compose.

### Academic

**PDS Project**: Condominium management system built as a group project for a module. Node.js/Express 5 + Knex API backed by PostgreSQL, with Passport JWT auth (bcrypt), role-based access for residents, workers and admins, Knex migrations, and Jest/Supertest tests covering routes and BPMN-modeled business flows. Angular 18 frontend with RxJS.

Link: https://github.com/BarreiroReSird/PDS-Project

**Loja Social IPCA**: Android app built with Kotlin, Jetpack Compose and Material 3 (MVVM + Hilt) to modernize IPCA's social store. Dedicated portals for employees (inventory with ML Kit barcode scanning and CameraX, beneficiary and campaign management, analytics) and beneficiaries (aid applications, stock browsing, pickup requests), backed by a Node.js/Express API with Firebase Auth/Firestore and FCM notifications, plus a Next.js community website. Group project developed for two modules.

Link: https://github.com/Basiiii/LojaSocial-IPCA

## Technologies & Tools

The technologies listed below are the ones I use most often across my projects and practical experience. I also enjoy exploring new languages, frameworks and tools, learning how they work and finding new ways to use them.

**Backend:** C#, .NET, Entity Framework Core, SQL Server, PostgreSQL, T-SQL, Node.js, Express.

**Frontend:** JavaScript, TypeScript, Angular, Vue.js, React, Tailwind CSS.

**Other:** Kotlin, Python, Git, GitHub Actions, Jest, Vitest, xUnit.