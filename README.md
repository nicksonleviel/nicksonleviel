# Hi, I'm Nickson 👋

I care about building reliable software grounded in real-world constraints—from production cloud backends and serverless mobile sync to edge-filtered hardware telemetry. Outside of code, tutoring children, collaborating at Bina Nusantara Computer Club (BNCC), and co-founding the SH1NE youth community at GKY Mangga Besar have shaped how I communicate across teams and ship toward shared goals.

[![LinkedIn](https://custom-icon-badges.demolab.com/badge/LinkedIn-0A66C2?style=flat&logo=linkedin-white&logoColor=white)](https://www.linkedin.com/in/nickson-leviel-hermawan/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:nicksonleviel9@gmail.com)
[![Portfolio](https://custom-icon-badges.demolab.com/badge/Portfolio-000000?style=flat&logo=globe&logoColor=white)](https://nicksonleviel.vercel.app)
[![Resume](https://custom-icon-badges.demolab.com/badge/Resume-2EA44F?style=flat&logo=file&logoColor=white)](https://nicksonleviel.vercel.app/cv)

## Selected Projects

### Internal Order Management System — Internal full-stack platform for supply-chain billing
*Private / Internal Deployment* · [Case Study](https://nicksonleviel.vercel.app/projects/internal-order-management-system)

- **How it works:** Automates an end-to-end order-to-billing lifecycle—from customer purchase orders and monthly tonnage quota tracking to delivery notes, supplier Excel reconciliation, and Indonesian tax invoicing (PPN/DPP).
- **Transactional & document pipeline:** Built with Next.js, Go (`chi`) on Cloud Run, and Firestore with server-only security rules and transactional counters. Parses messy supplier Excel recaps (`excelize`) to flag weight/plate discrepancies, converts workbooks to PDF via headless LibreOffice, and auto-closes month-end quotas via Cloud Scheduler.
- **Scope:** Production internal tool with RBAC, per-request CSP nonces, immutable audit logs, and Cloud Monitoring uptime alerts.

### NIOT — Focus-first iOS productivity planner
[App Store](https://apps.apple.com/app/id6830220066) · [Case Study](https://nicksonleviel.vercel.app/projects/niot)

- **How it works:** Users capture tasks by typing, speaking, or sharing from Notes/Photos. Tasks are scheduled around existing events, and focus sessions block distractions via Screen Time with Lock Screen and Dynamic Island Live Activities.
- **Serverless reminder sync:** Built zero-cost cross-device sync using CloudKit and a Notification Service Extension that wakes in the background to fetch updates and reschedule local notifications—keeping all user data inside private iCloud.
- **Validation:** Reached **#1 in Paid Productivity Apps** on the App Store; piloted with 5 ADHD-diagnosed users, reviewed by 2 psychologists, and exhibited to 700+ attendees.

### iMango — Real-time IoT monitoring for fruit shipments
[Demo Video](https://drive.google.com/file/d/1BTpN_70cBYPElW0d5DlohhrA-Lvs805d/view?usp=sharing) · [Case Study](https://nicksonleviel.vercel.app/projects/imango)

- **How it works:** An Embedded Swift IoT sensor paired with a Vapor backend and iPad dashboard built for BIKI to track temperature, humidity, shock, and GPS location of fruit shipments in transit.
- **Edge-filtered telemetry:** Evaluates sensor readings locally on the device and publishes over MQTT only on periodic heartbeats or threshold breaches—cutting battery and bandwidth overhead while catching damage events immediately.
- **Validation:** Built from concept to working hardware-to-iPad prototype in under 1 month; showcased to 20+ industry experts, academics, and stakeholders.

### Bach Studio (v2) — Modular iOS melody-matching tool for composers
[GitHub Repo (v2)](https://github.com/nicksonleviel/BachStudio_V2) · [Original Team Repo](https://github.com/GabriellaErlinda/StudioBach · [Case Study](https://nicksonleviel.vercel.app/projects/bach-studio-v2)

- **How it works:** Records a user's melody, uploads it via `multipart/form-data` against a curated song bank, and jumps playback directly to the timestamp of melodic similarity.
- **Modular refactor & compatibility:** Refactored the initial team prototype into isolated modules with automated tests, decoupled `AVFoundation`/`URLSession` audio upload services, and built a compatibility layer supporting iOS 17–26.
- **Validation:** Piloted with 3 beginner composers with feedback from 3 music domain experts.

## Stack

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-F05138?style=flat&logo=swift&logoColor=white)
![SwiftUI](https://img.shields.io/badge/SwiftUI-0066CC?style=flat&logo=swift&logoColor=white)
![Vapor](https://img.shields.io/badge/Vapor-2B2B2B?style=flat&logo=swift&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat&logo=googlecloud&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-DD2C00?style=flat&logo=firebase&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat&logo=mqtt&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)

Thanks for stopping by. Always happy to talk about any of these projects.

All the best,  
Nickson Leviel Hermawan
