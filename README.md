<h1 align="center">Hi, I'm chidakiko 👋</h1>

<p align="center">
  <em>Network infrastructure &amp; backend engineer — I build control planes for networks that route themselves.</em>
</p>

---

### 🛰️ What I do

- **DN42 operator.** I run a multi-node [DN42](https://dn42.dev) network (BGP / OSPF / WireGuard overlay) spanning several regions, driven entirely by a control plane I wrote.
- **Declarative infrastructure.** I like systems where the *desired state* lives in a database and agents reconcile reality toward it — no hand-edited configs, no snowflake servers.
- **Backend under load.** FastAPI + async SQLAlchemy + PostgreSQL + Redis, profiled and tuned for real fleets rather than demos.

### 🧰 Tech I reach for

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![BIRD](https://img.shields.io/badge/BIRD-running?style=flat&logo=linux&logoColor=white&color=333333)
![WireGuard](https://img.shields.io/badge/WireGuard-88171A?style=flat&logo=wireguard&logoColor=white)

### 📌 Featured project

**[dn42-control-backend](https://github.com/chidakiko/dn42-control-backend)** — a control plane for DN42 networks.
A control server (FastAPI) holds the desired state; per-node agents reconcile BGP sessions, WireGuard tunnels, DNS anycast, and RPKI filtering toward it. Postgres + Redis backed, CI-tested against both SQLite and real PostgreSQL.

---

### 📊 GitHub in numbers

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=chidakiko&show_icons=true&hide_border=true&theme=tokyonight" alt="chidakiko's GitHub stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=chidakiko&layout=compact&hide_border=true&theme=tokyonight&langs_count=8" alt="Top languages" />
</p>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=chidakiko&hide_border=true&theme=tokyonight" alt="GitHub streak" />
</p>
