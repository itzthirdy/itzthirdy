<div align="center">

# Cesar S. Jondiz III

<p>
  <code>Cybersecurity &amp; Cloud Security</code> &nbsp;·&nbsp; <code>AI in Security</code> &nbsp;·&nbsp; <code>AI &amp; Automations</code> &nbsp;·&nbsp; <code>BSCS (Machine Learning)</code>
</p>

<p>
  3rd Year @ National University – Manila &nbsp;·&nbsp; Expected May 2028 &nbsp;·&nbsp; Mandaluyong, Metro Manila, Philippines
</p>

<br/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=400&size=15&duration=3500&pause=1500&color=7C8590&center=true&vCenter=true&repeat=true&width=600&height=28&lines=cybersecurity+%26+cloud+security+portfolio;AI+in+security+%E2%80%94+AI+SecOps+%26+cloud+AI+defense;AI+workflow+automations+%26+Linux+homelab+foundations" alt="Typing SVG" />

</div>

---

Third-year BS Computer Science (Machine Learning) student focusing on **Cybersecurity** and **Cloud Security**, with **AI in Security** (`AI SecOps` and `Securing Cloud AI`) as a core focus and **AI &amp; Automations** as a secondary track. Alongside building application and database security controls, I am strengthening core **Linux and networking fundamentals** (TCP/IP, subnetting, VLANs, routing, and server administration) to understand how modern cloud infrastructure behaves under the hood. Baseline hands-on experience includes an **80-hour** municipal PII records immersion and **6+** freelance Windows/Fedora Linux systems troubleshooting engagements.

**How I build (transparent AI-assisted workflow):** I use AI tools (**ChatGPT**, **Google Gemini**, and **Claude**) transparently for code generation and rapid workflow prototyping — I do not hand-code every line of boilerplate from scratch. My ownership centers on **system architecture, threat boundaries, access-control policies, prompt engineering, automated testing, and hands-on Linux lab builds** so every control I ship is verified and interview-defensible.

---

## Security, Cloud Security &amp; AI Automation Projects

<table>
<tr>
<td width="50%" valign="top">

### [Sole Purpose (`CTINASSL_Activity`)](https://github.com/itzthirdy/CTINASSL_Activity)
*Public Repo · Application Security &amp; Information Assurance*

Full-stack storefront coursework engineered with defense-in-depth web and database security controls.

**Key controls:** 6-collection ObjectId-linked Mongoose schema (`users`, `products`, `baskets`, `reviews`, `orders`, `audit_logs`) with an IA audit trail, `helmet` security headers (`CORP: cross-origin`), tiered rate limiters (`25 req/15m` auth, `300 req/15m` API), recursive in-place NoSQL sanitization (`sanitizeMongoPayload` stripping `$` and `.` keys), `HttpOnly` JWT cookies with RBAC (`customer`/`admin`), and strict `multer` upload validation (`.avif`/`.png`/`.jpg`/`.jpeg`/`.webp`, `8 MB` cap, randomized filenames).

<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
<img src="https://img.shields.io/badge/Express_5-000000?style=flat-square&logo=express&logoColor=white" />
<img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" />
<img src="https://img.shields.io/badge/Helmet_%26_RBAC-4A5568?style=flat-square" />
<img src="https://img.shields.io/badge/Audit_Logs-2C3E50?style=flat-square" />

</td>
<td width="50%" valign="top">

### [Hardened Auth API *(WIP)*](https://github.com/itzthirdy/hardened_auth_api)
*Public Repo · Security-First FastAPI Starter*

Sandbox API focused on secure-by-default Python backend hardening rather than feature-first scaffolding.

**Implemented so far:** `slowapi` rate limiting (`30/min` on `/health`), strict HTTP security response headers (`HSTS`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Cache-Control: no-store`), environment-gated OpenAPI docs (disabled outside `development`, ReDoc disabled), and fail-fast `pydantic-settings` secret configuration. Dependencies are ready for Argon2 hashing (`pwdlib`), `PyJWT`, SQLAlchemy, and `pytest`/`httpx` security tests.

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
<img src="https://img.shields.io/badge/HTTP_Headers-4A5568?style=flat-square" />
<img src="https://img.shields.io/badge/Rate_Limiting-2C3E50?style=flat-square" />
<img src="https://img.shields.io/badge/Argon2_%2F_PyJWT-000000?style=flat-square" />

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Financial Tracking (`FARS &amp; Party PWA`)
*Private Project · Cloud DB Isolation &amp; AI OCR Automation*

Offline-first personal and group finance platform combining strict database tenant isolation with AI document extraction.

**Key controls:** **8 Supabase PostgreSQL Row-Level Security (RLS) migrations** with `SECURITY DEFINER` helpers and server-side `set_updated_at()` triggers separating owner vs. collaborator write access, Express 5 Bearer JWT gateway with RBAC and schema validation, integer-cent debt math, a zero-`eval` AST calculator, and **Google Gemini multimodal receipt OCR** verified across **34 automated tests** (`28` UI + `6` backend).

<img src="https://img.shields.io/badge/Supabase_RLS-3FCF8E?style=flat-square&logo=supabase&logoColor=white" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
<img src="https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" />
<img src="https://img.shields.io/badge/Express_5-000000?style=flat-square&logo=express&logoColor=white" />
<img src="https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white" />

</td>
<td width="50%" valign="top">

### TrackMe &amp; HandMeDown
*Private Projects · Cloud IAM, Tokens &amp; AI Cost Governance*

Two cloud-backed platforms exploring identity hardening, token lifecycle controls, and AI API safeguards.

**Key controls:**
- **TrackMe (`v1` → `2.0`):** JWT `tokenVersion` revocation, scoped read-only admin impersonation, **`AiUsageLog` token/cost telemetry with an automated spend kill-switch and deterministic fallbacks**, and offline-first Supabase sync reconciliation (`31` `bun test` + `5` `node --test` suites).
- **HandMeDown:** Layered FastAPI backend with multi-algorithm JWT verification (`HS256` + cached `ES256`/`RS256` JWKS) and symmetric PostgreSQL constraints preventing duplicate relationships.

<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
<img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white" />
<img src="https://img.shields.io/badge/JWT_%2F_JWKS-4A5568?style=flat-square" />
<img src="https://img.shields.io/badge/MongoDB_Atlas-47A248?style=flat-square&logo=mongodb&logoColor=white" />
<img src="https://img.shields.io/badge/AI_Safeguards-6B46C1?style=flat-square" />

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Bare-Metal Homelab (`homelab1`) &amp; Networking Labs
*Active Lab · Linux Systems &amp; Infrastructure Fundamentals*

Hands-on server administration and core networking practice to ground cloud security concepts in real hardware.

**What I've done:** Rebuilt a decommissioned HP Compaq Elite tower (isolated 2 faulty DDR3 sticks down to `14 GB` stable RAM, documented HP BIOS `515` fan-sensor quirks), installed headless **Ubuntu Server `26.04.1 LTS`** with LVM (`97.87 GB` root) and `openssh-server`, and routed internet via Fedora NetworkManager NAT/DHCP sharing. Built a Cisco Packet Tracer LAN (`1` router, `1` server, `6` clients) with VLANs, DHCP pools/exclusions, static routing, and DNS/HTTP.

**Next (Phase 2):** Docker + **Wazuh SIEM/EDR** + **OPNsense** + `n8n` AI alert-triage lab.

<img src="https://img.shields.io/badge/Ubuntu_Server-E95420?style=flat-square&logo=ubuntu&logoColor=white" />
<img src="https://img.shields.io/badge/Fedora_Linux-51A2DA?style=flat-square&logo=fedora&logoColor=white" />
<img src="https://img.shields.io/badge/SSH_%2F_LVM-333333?style=flat-square" />
<img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white" />
<img src="https://img.shields.io/badge/Packet_Tracer-1BA0D7?style=flat-square&logo=cisco&logoColor=white" />

</td>
<td width="50%" valign="top">

### Forensics Coursework &amp; Encrypted Storage
*University Coursework &amp; Local Security Architecture*

Focused labs covering binary inspection discipline and local credential encryption.

- **CTINASSL Crypto &amp; Steganography Lab *(Coursework Prep)*:** Isolated forensic analysis toolkit (`CyberChef`, `dCode`, `BinText`, `StegDetect`) enforcing magic-byte file-signature checks (`PNG` vs `JPEG`) before analysis rather than trusting file extensions.
- **Encrypted Local Credential Store *(Local Architecture)*:** Versioned **`AES-256-GCM`** encrypted `node:sqlite` secrets storage paired with a weighted FIFO `TokenBucketRateLimiter` over localhost WebSocket IPC.

<img src="https://img.shields.io/badge/AES--256--GCM-2C3E50?style=flat-square" />
<img src="https://img.shields.io/badge/CyberChef-4A5568?style=flat-square" />
<img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" />
<img src="https://img.shields.io/badge/Magic_Bytes-333333?style=flat-square" />

</td>
</tr>
</table>

<sub>Everything listed above accurately reflects verified public repos, private builds, and active labs. Non-security exploratory projects are intentionally omitted here to keep this portfolio focused.</sub>

---

## AI in Security &amp; Automations

| Focus Area | Priority | What It Solves | Current Proof &amp; 2027 Lab Plan |
| :--- | :--- | :--- | :--- |
| **AI *for* Security (`AI SecOps / SOAR`)** | **Primary Edge** | Automating SIEM alert triage, log summarization, and MITRE ATT&amp;CK enrichment to reduce analyst fatigue. | *Planned (Phase 2):* `homelab1` pipeline — **Wazuh Alert → `n8n` Webhook → Gemini / Claude** triage &amp; containment brief → **Discord Triage Card**. |
| **Security *for* AI (`Cloud AI / LLM Security`)** | **Primary Edge** | Hardening LLM apps and cloud AI APIs against prompt injection, data leaks, excessive agency, and quota/cost abuse. | *Built:* `AiUsageLog` spend kill-switch &amp; schema validation. *Studying:* **OWASP Top 10 for LLMs**, Lakera Gandalf, PortSwigger Academy, and AWS IAM/CloudTrail. |
| **AI &amp; Workflow Automations** | **Secondary Focus** | Connecting LLM APIs and structured workflows to automate repetitive extraction, validation, and reporting cleanly. | *Built:* **Google Gemini API** multimodal receipt OCR, deterministic fallbacks, and verified prompt-engineered pipelines (`ChatGPT`, `Gemini`, `Claude`). |

---

## 2027–2028 Security &amp; AI Roadmap

Networking and general cloud are treated strictly as **supporting infrastructure fundamentals** for Cybersecurity, Cloud Security, and AI in Security. No certification below is claimed as earned until verified.

| Phase | Timeline | Focus &amp; Milestones |
| :--- | :--- | :--- |
| **Phase 1** | Jan – Mar 2027 | Free verifiable security fundamentals badges (Cisco NetAcad *Intro to Cybersecurity* &amp; *Endpoint Security*, Fortinet *NSE 1 &amp; 2*, Qualys *VMDR*) + ongoing **core networking fundamentals** (TCP/IP, subnetting/CIDR, DNS, HTTP/TLS, VLANs, routing). |
| **Phase 2** | Apr – Aug 2027 | Expand `homelab1` with **Docker + Wazuh SIEM/EDR + OPNsense** + **Portfolio #1: `n8n` AI SecOps Alert-Triage Lab** + OWASP Top 10 for LLMs / Lakera Gandalf / PortSwigger Web Security Academy + optional **Microsoft SC-900**. |
| **Phase 3** | Sep 2027 – Jan 2028 | **CompTIA Security+ (`SY0-701`)** + **AWS Security Core** labs (IAM least-privilege, VPC Security Groups/NACLs, CloudTrail, GuardDuty, S3 policies, KMS) + **Portfolio #2: Hardened Cloud AI / AppSec Deployment** + **Security OJT hunt**. |
| **Phase 4** | Feb – May 2028 | Security OJT execution, public incident/architecture write-ups, **May 2028 graduation** → remote junior Cybersecurity / Cloud Security launch. |

---

## Verified Technical Stack

<p>
  <img src="https://img.shields.io/badge/PostgreSQL_RLS-3FCF8E?style=flat-square&logo=supabase&logoColor=white" />
  <img src="https://img.shields.io/badge/JWT_%2F_JWKS-4A5568?style=flat-square" />
  <img src="https://img.shields.io/badge/HttpOnly_Cookies-2C3E50?style=flat-square" />
  <img src="https://img.shields.io/badge/RBAC-2C3E50?style=flat-square" />
  <img src="https://img.shields.io/badge/Helmet-4A5568?style=flat-square" />
  <img src="https://img.shields.io/badge/AES--256--GCM-2C3E50?style=flat-square" />
  <img src="https://img.shields.io/badge/Rate_Limiting-4A5568?style=flat-square" />
  <img src="https://img.shields.io/badge/Audit_Logging-333333?style=flat-square" />
</p>
<p>
  <img src="https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" />
  <img src="https://img.shields.io/badge/Prompt_Engineering-6B46C1?style=flat-square" />
  <img src="https://img.shields.io/badge/ChatGPT_%2F_Gemini_%2F_Claude-6B46C1?style=flat-square" />
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" />
  <img src="https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white" />
  <img src="https://img.shields.io/badge/bun_test-000000?style=flat-square&logo=bun&logoColor=white" />
</p>
<p>
  <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white" />
  <img src="https://img.shields.io/badge/MongoDB_Atlas-47A248?style=flat-square&logo=mongodb&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Express_5-000000?style=flat-square&logo=express&logoColor=white" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" />
</p>
<p>
  <img src="https://img.shields.io/badge/Ubuntu_Server-E95420?style=flat-square&logo=ubuntu&logoColor=white" />
  <img src="https://img.shields.io/badge/Fedora_Linux-51A2DA?style=flat-square&logo=fedora&logoColor=white" />
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white" />
  <img src="https://img.shields.io/badge/SSH_%2F_LVM-333333?style=flat-square" />
  <img src="https://img.shields.io/badge/Cisco_Packet_Tracer-1BA0D7?style=flat-square&logo=cisco&logoColor=white" />
  <img src="https://img.shields.io/badge/TCP%2FIP_%26_VLANs-1BA0D7?style=flat-square" />
  <img src="https://img.shields.io/badge/CyberChef-4A5568?style=flat-square" />
</p>

<sub><b>Next on the 2027–2028 study roadmap (planned / not yet earned or deployed):</b> Wazuh SIEM · OPNsense · Docker · n8n · OWASP LLM Top 10 · AWS Security (IAM, VPC, CloudTrail, GuardDuty, S3, KMS) · Microsoft SC-900 · CompTIA Security+ (SY0-701)</sub>

---

## Contact &amp; Opportunities

<p>
  <a href="https://www.linkedin.com/in/cesarjondiziii/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" />
  </a>
  &nbsp;
  <a href="mailto:cjondiziii@gmail.com">
    <img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" />
  </a>
</p>

- **Primary target roles (2027–2028 OJT &amp; May 2028 grad):** Cybersecurity / SOC Analyst Intern, Cloud Security Intern, Application Security (AppSec) Intern, Security Automation (`AI SecOps`) Intern, or IT Security &amp; GRC Intern *(remote or hybrid — Metro Manila)*.
- **Secondary interest:** AI &amp; workflow automation projects and collaborations.

---

<div align="center">
  <sub><i>Transparent about how I build — focused on securing systems, cloud infrastructure, and AI workflows.</i></sub>
</div>
