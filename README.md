# Rahul Nune

Business Analyst at Chemwatch in Melbourne, with a Master's in Data Science. By day I work on SDS acquisition projects and reporting. The rest of the time I build self hosted tools and automations that run on my own hardware.

## Nune's Home

My favourite build right now: **[Nune's Home](https://home.nunerahul.com)**, a private home server portal I designed and self host on a PC at my house in Melbourne. One calm glass dashboard for my house, my Tesla, my server, my work timesheet and my payslips.

- Live status for 24 Docker containers, with per container health, CPU and memory, and restart controls
- Tesla battery, range and charging at a glance, fed by TeslaMate, with controls through the Tesla Fleet API
- Sign in with Google, plus an approvals system: guests request access, and approved visitors get view only rights with personal pages greyed out
- Payslips arrive by email and are read automatically, so my annual and sick leave balances are always current
- My work timesheet fills itself in from my car's drives to the office, with phone location as a fallback, and a one click Excel export in my employer's exact format
- Every drive in the house browsable from one Files page, including uploads, downloads and zip bundles

**See it live: [home.nunerahul.com](https://home.nunerahul.com)** · More detail in the [nunes-home](https://github.com/nunerahul/nunes-home) repo.

![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat&logo=n8n&logoColor=white)
![Home Assistant](https://img.shields.io/badge/Home%20Assistant-41BDF5?style=flat&logo=homeassistant&logoColor=white)

<details>
<summary><b>How it fits together</b></summary>

<br>

The portal is a React front end on a small Python server, running in Docker on an Alienware laptop that stays on at home. Cloudflare Tunnel makes it reachable from anywhere without opening ports. Home Assistant and TeslaMate feed it live data over MQTT and their APIs. n8n workflows watch my Gmail for payslips, parse the PDFs, and keep the leave balances in PostgreSQL up to date. The timesheet engine reads TeslaMate drives against the Chemwatch geofence, rounds to the nearest five minutes, and writes the fortnight into Notion and a downloadable Excel file.

</details>

## What I build

| Project | What it does |
| --- | --- |
| [Nune's Home](https://github.com/nunerahul/nunes-home) | Self hosted home portal: house, Tesla, server, timesheet and payslips in one dashboard |
| [AppSmith](https://github.com/nunerahul/AppSmith) | Timesheet dashboard on Appsmith and PostgreSQL: 14 day cycles, PAYG withholding, take home pay and leave |
| [whoop-proxy](https://github.com/nunerahul/whoop-proxy) | Small Node.js proxy for the WHOOP API, handling OAuth and the recovery, sleep and cycle endpoints |
| [freescout-to-notion](https://github.com/nunerahul/freescout-to-notion) | Syncs FreeScout tickets into Notion, built on Cloudflare Workflows |
| [tesla-key](https://github.com/nunerahul/tesla-key) | Hosts the Tesla Fleet API public key for my Home Assistant vehicle integration |
| [Health Dashboard](https://github.com/nunerahul/health-dashboard) | Apple Health dashboard with charts and trends (the public version uses demo data) |

## Reach out

- Website: [home.nunerahul.com](https://home.nunerahul.com)
- LinkedIn: [rahul-reddy-427469143](https://www.linkedin.com/in/rahul-reddy-427469143/)
- Instagram: [@nunerahul](https://www.instagram.com/nunerahul)
- Book a call: [cal.com/rahul-nune-qvdyxd/nunerahul](https://cal.com/rahul-nune-qvdyxd/nunerahul)
- Email: nunerahul@gmail.com
