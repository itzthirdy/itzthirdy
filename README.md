# Cesar S. Jondiz III

**BS Computer Science (Machine Learning)** · National University — Manila *(Expected May 2028)*  
Full-Stack Builder · Aspiring **Cloud & AI Security Engineer**  

[LinkedIn](https://www.linkedin.com/in/cesarjondiziii/) · [Email](mailto:cjondziii@gmail.com) · [Projects](#selected-projects) · [Skills](#technical-competencies) · [Roadmap](#certifications--roadmap)

> [!NOTE]
> **Current Focus:** Building strong foundations in **Linux administration, networking, cybersecurity, and Python automation** before transitioning into **AWS architecture, Terraform, and Cloud/AI Security**. Targeting 2028 internships in **Cybersecurity, Cloud Engineering, or DevOps** in Metro Manila *(open to remote & relocation)*.

---

### System Snapshot — Flagship Architecture (`TrackMe`)

*Hover the diagram below to pan, zoom, or inspect the system flow of my full-stack application:*

```mermaid
flowchart LR
  UI["Next.js 16 + React 19<br/>Tailwind v4 Pixel HUD"] -->|HTTPS + JWT| API["Bun + Express 5 API"]
  API --> DB[("MongoDB Atlas<br/>+ In-Memory Fallback")]
  API --> AI["Gemini API Cascade<br/>AiUsageLog + Spend Kill-Switch"]
```

---

### Selected Projects

| Project | Domain | Summary | Link |
| :--- | :--- | :--- | :--- |
| **TrackMe** | Full-Stack & App Security | End-to-end routine, habit, finance, and workout/macro platform with JWT auth and AI spend/cost guardrails. | [Repository](https://github.com/itzthirdy/Personal_Tracker) |
| **Computer Shop LAN** | Networking | Small-business Cisco Packet Tracer topology (1 router, 1 server, 6 hosts) with VLANs, DHCP, static routing, and DNS/HTTP. | *(Repo In Progress)* |

<details>
<summary><b>🔍 Expand Engineering Internals & Lab Breakdowns</b></summary>
<br/>

#### 1. TrackMe (`Personal_Tracker`)
- **Stack:** Next.js 16 (App Router, Turbopack), React 19, TypeScript, Tailwind CSS v4 (custom pixel primitives + shadcn/ui), Bun, Express 5, and MongoDB Atlas (Mongoose).
- **Resilience:** Built an automatic **in-memory database fallback** so the application boots cleanly for local testing and demos without external DB setup.
- **Security & AI Guardrails:** Implemented **JWT authentication** and integrated the Google Gemini API with an `AiUsageLog` telemetry layer, a spend **kill-switch**, and deterministic fallbacks for safe-to-spend budgeting and workout/macro coaching.

#### 2. Computer Shop LAN Architecture
- **Environment:** Cisco Packet Tracer.
- **Core Services:** IPv4 addressing scheme, **VLAN** segmentation, **DHCP** address pools, **static routing**, and dedicated **DNS / HTTP** server validation across 6 client workstations.

</details>

---

### Technical Competencies

| Domain | Shipped & Practical Experience |
| :--- | :--- |
| **Full-Stack & Backend** | TypeScript, JavaScript, Next.js (App Router), React, Tailwind CSS, Bun, Node.js, Express, REST APIs, JWT Auth |
| **Databases & APIs** | MongoDB Atlas (Mongoose), Supabase, Convex, Google Gemini API |
| **OS, Networking & Security** *(Active Grind)* | Fedora Linux (daily driver, Bash CLI), TCP/IP & Subnetting, VLANs, Cisco Packet Tracer, Security Fundamentals, Python (scripting fundamentals), Git & GitHub |
| **Hardware & Systems** | Custom PC Assembly, Component Upgrades (CPU, RAM, M.2 SSD), Thermal Maintenance, RJ45 Ethernet Termination |

---

### Certifications & Roadmap

- **Current (Dec 2026 – Mid 2027):** Cybersecurity Fundamentals *(Security+ syllabus prep)*, Networking Core *(TCP/IP, VLANs, ACLs, NAT, DNS)*, Fedora Linux hardening, Python scripting, and Docker/Podman containerization.

<details>
<summary><b>🗺️ Expand 2026–2028 Cloud & AI Security Roadmap</b></summary>
<br/>

| Phase | Domain | Planned Deliverables on GitHub |
| :--- | :--- | :--- |
| **Phase 1 (Now – Mid 2027)** | **Security, Networking & Linux** | Packet Tracer topologies, Fedora Bash/Python security utilities, containerized `TrackMe` + GitHub Actions CI, and virtual **OPNsense + Wazuh SIEM** desktop lab write-ups |
| **Phase 2 (Mid – Late 2027)** | **AWS & Infrastructure as Code** | **AWS CLF-C02 → SAA-C03**, AWS CLI / Python (`boto3`) automation, and reusable **Terraform** modules (hardened VPCs, least-privilege IAM, encrypted S3) |
| **Phase 3 (2028)** | **AI in Cloud Security & OJT** | BSCS-ML thesis on Cloud/AI Security (CloudTrail/GuardDuty anomaly detection or hardened RAG architecture) + **Cybersecurity / Cloud / DevOps Internship** |

</details>
