<div align="center">

# Cesar S. Jondiz III

<p>
  <code>Cybersecurity &amp; Cloud Learner</code> &nbsp;·&nbsp; <code>Networking</code> &nbsp;·&nbsp; <code>AI-Assisted Builder</code> &nbsp;·&nbsp; <code>BSCS — Machine Learning</code>
</p>

<p>
  3rd Year @ National University — Manila &nbsp;·&nbsp; Expected July 2028
</p>

<br/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=400&size=16&duration=3500&pause=1500&color=7C8590&center=true&vCenter=true&repeat=true&width=580&height=28&lines=mostly+vibecoded.+always+honest.+still+learning.;aiming+for+networking%2C+cloud+%26+cybersecurity;curious+about+AI+in+cloud+%26+cyber+defense" alt="Typing SVG" />

</div>

---

Hi! I'm Cesar, a BSCS (Machine Learning) student who is upfront about one thing: **I'm not a traditional, write-every-line-from-scratch programmer.** Most of the code in my projects is built with AI — a lot of it **vibecoded**, and some of it more carefully **prompt-engineered** around system structure, databases, and security controls. I think being honest about how I build matters, and steering AI tools to plan, debug, test, and actually ship working apps has still added a ton to my hands-on experience.

Where I really want to go deeper is the infrastructure and defense side of tech: **cybersecurity, cloud, cloud security, networking, network engineering, network security, and AI in cybersecurity / cloud security**. Right now I'm focused on building strong fundamentals first — starting with Cisco CCNA, Linux CLI, and my bare-metal homelab — so I understand what's actually happening under the hood, not just what gets generated.

---

## Things I've built

<table>
<tr>
<td width="50%" valign="top">

### Homelab (`homelab1`) &amp; Packet Tracer LAN
*Active Lab · Bare-Metal Linux &amp; Networking*

The most hands-on way for me to learn networking and server administration is to break real hardware and fix it myself.

**What I've done:** Diagnosed and rebuilt a decommissioned HP Compaq Elite desktop (isolated faulty DDR3 sticks down to `14 GB` stable, worked around HP `515` BIOS quirks), installed Ubuntu Server `26.04.1 LTS` with LVM and SSH, and routed internet to it via Fedora NetworkManager NAT/DHCP sharing. On the simulated side, built a Cisco Packet Tracer shop LAN with VLANs, DHCP pools, static routing, and DNS/HTTP.

**Next:** Virtualizing it into **Proxmox VE + OPNsense + Docker + Wazuh SIEM** and documenting it publicly.

<img src="https://img.shields.io/badge/Ubuntu_Server-E95420?style=flat-square&logo=ubuntu&logoColor=white" />
<img src="https://img.shields.io/badge/Fedora-51A2DA?style=flat-square&logo=fedora&logoColor=white" />
<img src="https://img.shields.io/badge/Cisco_Packet_Tracer-1BA0D7?style=flat-square&logo=cisco&logoColor=white" />
<img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white" />
<img src="https://img.shields.io/badge/LVM_%26_SSH-333333?style=flat-square" />

</td>
<td width="50%" valign="top">

### [Hardened Auth API *(WIP)*](https://github.com/itzthirdy/hardened_auth_api)
*Public Repo · Security-First FastAPI Starter*

An early sandbox project where I'm practicing backend hardening patterns and security defaults with Python instead of just building features.

**What's in it so far:** A FastAPI setup wired with `slowapi` rate limiting on `/health`, strict HTTP security response headers (`HSTS`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Cache-Control: no-store`), environment-gated docs, and dependencies ready for Argon2 password hashing (`pwdlib`), `PyJWT`, SQLAlchemy, and `pytest` security tests.

*Still a work in progress — building it step by step as I learn auth and API security properly.*

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
<img src="https://img.shields.io/badge/Argon2-2C3E50?style=flat-square" />
<img src="https://img.shields.io/badge/PyJWT-000000?style=flat-square" />
<img src="https://img.shields.io/badge/HTTP_Headers-4A5568?style=flat-square" />

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Sole Purpose (`CTINASSL_Activity`)](https://github.com/itzthirdy/CTINASSL_Activity)
*Public Repo · Information Assurance &amp; Security*

A full-stack sneaker storefront built with AI assistance for coursework, with a heavier focus on how web security controls fit together.

**What it has:** A 6-collection Mongoose schema (`users`, `products`, `baskets`, `reviews`, `orders`, `audit_logs`) protected by `helmet`, rate limiters, recursive in-place NoSQL payload sanitization, and `HttpOnly` JWT cookies — plus a `<canvas>` 3D hero and 4-border BFS cutout.

<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
<img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" />
<img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" />
<img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" />
<img src="https://img.shields.io/badge/Helmet_%26_JWT-4A5568?style=flat-square" />

</td>
<td width="50%" valign="top">

### Financial Tracking (`FARS &amp; Party PWA`)
*Private Repo · AI-Assisted Build &amp; Supabase RLS*

A personal payday-splitting and Splitwise-style group finance app — mostly built through prompt engineering and iterative AI workflows, then tightened around data rules and sync behavior.

**What I focused on:** Offline-first React 19 + Dexie.js sync against 8 Supabase PostgreSQL RLS migrations (`SECURITY DEFINER` helpers, server triggers), integer-cent debt simplification, a zero-`eval` AST calculator, Gemini receipt OCR, and `34` automated tests (`Vitest`/`RTL` + `tsx --test`).

<img src="https://img.shields.io/badge/React_19-61DAFB?style=flat-square&logo=react&logoColor=black" />
<img src="https://img.shields.io/badge/Supabase_RLS-3FCF8E?style=flat-square&logo=supabase&logoColor=white" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
<img src="https://img.shields.io/badge/Express_5-000000?style=flat-square&logo=express&logoColor=white" />
<img src="https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" />

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Roadmap OS
*Local Build · Personal CCNA &amp; Career Study App*

I vibecoded my own `roadmap.sh`-style skill tree to keep my networking and cloud security studies structured instead of jumping between random tutorials.

**What's inside:** React 19 + Convex (`15` tables) tracking all `34/34` Cisco CCNA 200-301 v2.0 objectives, `224` SM-2 spaced-repetition flashcards, and `6` graded Cisco IOS CLI labs &amp; exam simulations (`15/15` tests).

<img src="https://img.shields.io/badge/React_19-61DAFB?style=flat-square&logo=react&logoColor=black" />
<img src="https://img.shields.io/badge/Convex-EE342F?style=flat-square" />
<img src="https://img.shields.io/badge/CCNA_200--301-1BA0D7?style=flat-square&logo=cisco&logoColor=white" />
<img src="https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white" />

</td>
<td width="50%" valign="top">

### [Unsupervised ML Pipeline](https://github.com/itzthirdy/Advanced_Machine_Learning)
*Public Repo · Advanced Machine Learning*

Customer segmentation notebook on `9,994` order rows — useful practice for understanding data preprocessing, feature scaling, and anomaly-friendly ML basics.

**Pipeline:** RFM, cyclical month (`sin`/`cos`), state-frequency, and shipping-speed features cleaned with `np.log1p`, scaled with `StandardScaler`, correlation-pruned (`> 0.8`), compressed via PCA (`80%` variance), and clustered with K-Means.

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" />
<img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" />
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" />

</td>
</tr>
<tr>
<td width="50%" valign="top">

### TrackMe (`v1` → `2.0` Life-OS)
*Private Repos · AI-Assisted Full-Stack &amp; Offline Sync*

A productivity app I iterated on through AI-assisted builds — evolving from Next.js 16 + Express 5 + MongoDB (JWT `tokenVersion` revocation, scoped read-only admin impersonation, `AiUsageLog` spend kill-switch, `31` `bun test` specs) into an offline-first Dexie.js + Supabase iOS PWA (`5` `node --test` suites).

<img src="https://img.shields.io/badge/Next.js_16-000000?style=flat-square&logo=nextdotjs&logoColor=white" />
<img src="https://img.shields.io/badge/Bun-000000?style=flat-square&logo=bun&logoColor=white" />
<img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white" />
<img src="https://img.shields.io/badge/Dexie.js-4A5568?style=flat-square" />

</td>
<td width="50%" valign="top">

### More

- **HandMeDown** *(Private)* — Campus marketplace built with FastAPI, React 19, and Supabase Realtime (`HS256` + cached `ES256`/`RS256` JWKS auth).
- **JP–EN Live Voice Translator** *(Local)* — C# Win11 WASAPI Process Loopback + CPU-only ONNX `whisper-small` &amp; `nllb-200` (`0 MB` VRAM) with a Steam overlay HUD.
- **Clan Rust+ Bot &amp; Stream Deck** *(Local)* — Fastify + WebSocket IPC bridge with AES-256-GCM encrypted `node:sqlite` storage and rate limiting.
- **Android Studio Labs** — [`CTAPDEVL_Activity`](https://github.com/itzthirdy/CTAPDEVL_Activity) (Java `11` + XML coursework &amp; Logcat debugging).
- **Kitchen Rush** *(Private)* — Co-developed Luau/Rojo + Blender 3D Roblox game (`56/56` tests).

</td>
</tr>
</table>

<sub>Everything above was built honestly with varying mixes of AI-assisted coding, prompt engineering, debugging, testing, and hands-on lab work.</sub>

---

## What I'm learning &amp; aiming for

My goal is to transition from *"building apps with AI"* to genuinely understanding and securing **networks, cloud infrastructure, and AI-powered systems**.

- **Networking &amp; Network Security** — Currently studying **Cisco CCNA (200-301 v2.0)** (Jeremy's IT Lab + Anki + Packet Tracer) and building daily **Fedora Linux CLI** habits.
- **Homelab &amp; Defensive Ops** — Planning to expand `homelab1` into **Proxmox VE + OPNsense/pfSense + Docker + Wazuh SIEM** and document every lab publicly on GitHub.
- **Cloud &amp; Cloud Security** — Moving into **AWS** fundamentals (VPC, IAM, EC2, S3) and cloud security architecture, then **CompTIA Security+** and **AWS Solutions Architect – Associate**.
- **AI in Security / Cloud Security** — Exploring how AI fits into security workflows (log triage, threat detection, automation, and securing AI apps/pipelines themselves).
- **Target roles (2028 OJT / Internships):** Cybersecurity, Network Operations (NOC), Network Engineering, or Cloud Engineering *(Metro Manila · open to remote &amp; relocation)*.

---

## Tools I work with (and what's next)

<p>
  <img src="https://img.shields.io/badge/Fedora_Linux-51A2DA?style=flat-square&logo=fedora&logoColor=white" />
  <img src="https://img.shields.io/badge/Ubuntu_Server-E95420?style=flat-square&logo=ubuntu&logoColor=white" />
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white" />
  <img src="https://img.shields.io/badge/Cisco_Packet_Tracer-1BA0D7?style=flat-square&logo=cisco&logoColor=white" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" />
  <img src="https://img.shields.io/badge/SSH_%2F_LVM-333333?style=flat-square" />
</p>
<p>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Supabase_RLS-3FCF8E?style=flat-square&logo=supabase&logoColor=white" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" />
  <img src="https://img.shields.io/badge/JWT_%2F_Argon2-4A5568?style=flat-square" />
  <img src="https://img.shields.io/badge/AES--256--GCM-2C3E50?style=flat-square" />
</p>
<p>
  <img src="https://img.shields.io/badge/Prompt_Engineering-6B46C1?style=flat-square" />
  <img src="https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" />
  <img src="https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat-square&logo=onnx&logoColor=white" />
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
</p>
<p>
  <img src="https://img.shields.io/badge/React_19-61DAFB?style=flat-square&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" />
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white" />
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" />
</p>

<sub><b>Actively studying / next on the roadmap:</b> Cisco CCNA (200-301 v2.0) · Proxmox VE · OPNsense · Docker · Wazuh SIEM · AWS Cloud &amp; Cloud Security · CompTIA Security+ · Network Security · AI in Cybersecurity · Terraform / Ansible</sub>

---

## Contact

<p>
  <a href="https://www.linkedin.com/in/cesarjondiziii/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" />
  </a>
  &nbsp;
  <a href="mailto:cjondiziii@gmail.com">
    <img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" />
  </a>
</p>

Open to internships, OJT, collaborations, study groups, and advice from anyone working in cybersecurity, cloud security, or networking. Feel free to reach out.

---

<div align="center">
  <sub><i>"I'd rather be honest about how I build — and keep learning how everything works under the hood."</i></sub>
</div>
