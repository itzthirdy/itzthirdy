# Cesar S. Jondiz III

**BS Computer Science (Machine Learning)** · National University — Manila *(Expected July 2028)*  
Full-Stack & Systems Builder · Aspiring **Cloud Security & Network Engineer**  

[LinkedIn](https://www.linkedin.com/in/cesarjondiziii/) · [Email](mailto:cjondiziii@gmail.com) · [Projects](#selected-projects) · [Skills](#technical-competencies) · [Roadmap](#certifications--roadmap)

> [!NOTE]
> **Current Focus (Networking-First Track):** Studying for **Cisco CCNA (200-301 v2.0)** alongside **Fedora Linux CLI**, **Bash/Python scripting**, and bare-metal **Ubuntu Server (`homelab1`)** administration before expanding into **Proxmox + OPNsense + Wazuh SIEM** and **AWS Cloud Security**. Targeting **2028 OJT / Internships** in **Cybersecurity, Network Operations (NOC), or Cloud Engineering** *(Metro Manila · open to remote & relocation)*.

---

### System Snapshot — Flagship Architecture (`FARS Financial PWA`)

*Hover the diagram below to pan, zoom, or inspect the offline-first multi-user sync and security flow:*

```mermaid
flowchart LR
  UI["React 19 PWA + Dexie.js<br/>Offline-First IndexedDB"] -->|15s Sync Mutex| DB[("Supabase PostgreSQL<br/>8 RLS Migrations + Triggers")]
  UI -->|Bearer JWT| API["Express 5 Gateway<br/>RBAC + Schema Guards"]
  API --> AI["Gemini Interactions API<br/>Multimodal OCR + Coach"]
```

---

### Selected Projects

| Project | Domain | Summary & Verification | Link |
| :--- | :--- | :--- | :--- |
| **Sole Purpose (`CTINASSL_Activity`)** | Full-Stack & AppSec | MERN + TypeScript sneaker storefront with 6-collection Mongoose schema, `helmet`, NoSQL sanitizer, `HttpOnly` JWTs, `AuditLog` trail, and `<canvas>` 3D hero + BFS cutout. | [Public Repo](https://github.com/itzthirdy/CTINASSL_Activity) |
| **Unsupervised ML Feature Engineering** | Machine Learning | Customer segmentation pipeline on 9,994 order lines (`pandas`, `scikit-learn`, `log1p` transform, `StandardScaler`, correlation pruning, PCA `80%` variance, K-Means). | [Public Repo](https://github.com/itzthirdy/Advanced_Machine_Learning) |
| **Android Studio Labs (`CTAPDEVL_Activity`)** | Mobile (Java + XML) | Progressive multi-module Android coursework (`AboutMe`, `Bug Hunt`, `TindahanApp`, `KapeCorner`) covering layouts, Logcat debugging, and Gradle Kotlin DSL. | [Public Repo](https://github.com/itzthirdy/CTAPDEVL_Activity) |
| **Financial Tracking (`FARS & Party PWA`)** | Offline-First PWA & RLS | Payday-splitting & Splitwise-style group finance PWA (React 19, Dexie.js, Express 5, Gemini OCR, 8 Supabase RLS migrations, `34` automated tests). | *(Private Repo)* |
| **TrackMe (`v1` → `2.0` Life-OS)** | Full-Stack & Local Sync | Productivity OS evolving from Next.js 16 + Express 5 + MongoDB (`31` tests, JWT `tokenVersion`, Gemini spend kill-switch) to an offline-first Dexie + Supabase iOS PWA (`5` suites). | *(Private Repos)* |
| **HandMeDown** | FastAPI & Realtime Auth | Campus marketplace (Python FastAPI, React 19, Supabase Realtime/Storage) with `HS256` + cached `ES256`/`RS256` JWKS verification and symmetric unique indexes (`pytest`). | *(Private Repo)* |
| **Roadmap OS** | CCNA & Career Study OS | `roadmap.sh`-style interactive skill tree on React 19 + Convex (`15` tables), CCNA 200-301 v2.0 (`34/34` objectives), `224` SM-2 flashcards, `6` Cisco IOS CLI labs & exam sims (`15/15` tests). | *(Local Build)* |
| **Japanese–English Voice Translator** | Win32 Audio & Local AI | EAC-safe Discord live translator using C# Win11 WASAPI Process Loopback, CPU-only ONNX `whisper-small` + `nllb-200` (`0 MB` VRAM), `kuromoji` Romanizer & Steam Overlay HUD (`7/7` tests). | *(Local Build)* |
| **Clan Rust+ Bot & Stream Deck** | Protocols & Hardware IPC | TypeScript monorepo bridging Rust+ Protobuf/FCM, Discord, and Elgato Stream Deck v3 over Fastify + `ws` (`127.0.0.1:31337`), AES-256-GCM `node:sqlite`, and token-bucket rate limits (`5` suites). | *(Local Build)* |
| **Homelab (`homelab1`) & Packet Tracer LAN** | Linux & Networking | Bare-metal Ubuntu Server `26.04.1 LTS` rebuild (DDR3 fault isolation, LVM, SSH, Fedora NAT/DHCP sharing) + Cisco Packet Tracer shop LAN (VLANs, DHCP, static routing, DNS/HTTP). | *(Active Lab)* |

<details>
<summary><b>🔍 Expand Engineering Internals, Security Controls & Lab Breakdowns</b></summary>
<br/>

#### 1. Full-Stack, Offline-First PWAs & AppSec
- **Sole Purpose (`CTINASSL_Activity`):** Built a 6-collection ObjectId-linked Mongoose schema (`users`, `products` with self-referencing colorways, `baskets`, `reviews`, `orders`, `audit_logs`) guarded by `helmet`, rate limiters, recursive in-place `sanitizeMongoPayload` NoSQL sanitization, and `HttpOnly` JWT cookies, paired with HTML5 `<canvas>` 4-border BFS background removal and Anime.js motion.
- **Financial Tracking (`FARS & Party PWA`):** Engineered owner-`UPSERT` vs. collaborator-`UPDATE` sync routing across 8 Supabase PostgreSQL RLS migrations (`SECURITY DEFINER` helpers, `set_updated_at()` server triggers), integer-cent Splitwise greedy debt simplification, custom pure-SVG charts, a zero-`eval` recursive-descent AST calculator, and `@google/genai` receipt OCR (`28` Vitest/RTL + `6` backend `tsx --test` tests).
- **TrackMe (`v1` & `2.0`):** Progressed from a Next.js 16 + Bun + Express 5 + MongoDB monorepo (`tokenVersion` revocation, scoped read-only admin impersonation, `AiUsageLog` telemetry + kill-switch, `31` `bun test` specs) to an offline-first Dexie.js iOS Safari PWA with 3-stage FK-ordered sync and `23505` natural-key reconciliation (`5` `node --test` suites via `fake-indexeddb`).
- **HandMeDown:** Implemented a layered FastAPI backend (`api/v1` → `schemas` → `services` → `db`) with multi-algorithm JWT verification (`HS256` + cached `ES256`/`RS256` JWKS), symmetric `least`/`greatest` PostgreSQL friendship indexes, and Supabase Realtime `postgres_changes` chat (`pytest` verified).

#### 2. Systems, Protocols, Local AI & Game Tooling
- **Japanese–English Live Voice Translator:** Compiled a .NET 4 C# Windows 11 `ActivateAudioInterfaceAsync` Process Loopback helper isolating `Discord.exe` without touching game processes; paired a `48 kHz` → `16 kHz` VAD pipeline with quantized CPU ONNX `whisper-small` + `nllb-200-distilled-600M` (`0 MB` VRAM), a 45-term Rust glossary, `kuromoji` particle-aware Romanization, `node:sqlite`, and a translucent `/overlay` Steam HUD (`7/7` tests).
- **Clan Rust+ Bot & Stream Deck Controller:** Built an NPM workspace monorepo combining `@liamcottle/rustplus.js` Protobuf/FCM listeners, a weighted FIFO `TokenBucketRateLimiter`, versioned AES-256-GCM encrypted `node:sqlite` credential storage, a Fastify + WebSocket IPC bridge (`127.0.0.1:31337`), and an `@elgato/streamdeck` v3 plugin (`5` Vitest suites).
- **Kitchen Rush *(Private Roblox & Blender 3D Pipeline)*:** Co-developed a `--!strict` Luau cooking & restaurant tycoon game synced via Rojo `7.7.1`, automated `selene`/`StyLua` quality gates, `29` Blender `4.2` low-poly GLBs, and `7` R15 animations (`56/56` unit tests passing).

#### 3. Machine Learning, Mobile & Infrastructure Labs
- **Unsupervised ML (`Advanced_Machine_Learning`):** Engineered customer-level RFM, cyclical month (`sin`/`cos`), state-frequency, and shipping-speed features from 9,994 order rows, correcting right-skewed distributions with `np.log1p`, scaling with `StandardScaler`, pruning features above `0.8` correlation, and compressing via PCA (`80%` retained variance) for K-Means clustering.
- **Homelab (`homelab1`) & Networking Labs:** Diagnosed and rebuilt a decommissioned HP Compaq Elite desktop (isolating faulty DDR3 sticks to `14 GB` stable, documenting HP `515` BIOS limits, provisioning Ubuntu Server `26.04.1 LTS` with LVM and `openssh-server`, and sharing internet over Fedora NetworkManager NAT/DHCP) alongside a Cisco Packet Tracer shop topology (VLANs, DHCP pools, static routing, DNS/HTTP) and **Roadmap OS**'s `6` graded Cisco IOS CLI labs (`15/15` tests).
- **Android Studio (`CTAPDEVL_Activity`):** Built progressive Java `11` + XML coursework (`AboutMe`, Logcat `Bug Hunt` crash & precedence fixes, `TindahanApp` weighted `LinearLayout` rows, and `KapeCorner` UI/Intent specs) under Gradle Kotlin DSL.

</details>

---

### Technical Competencies

| Domain | Shipped & Practical Experience |
| :--- | :--- |
| **Full-Stack & Mobile** | TypeScript, React 19, Next.js 16 (App Router), Vite (PWA / Workbox), Tailwind CSS v4, Node.js, Bun, Express 5, Python FastAPI, Java 11 (Android Studio / XML) |
| **Databases, Auth & Security** | PostgreSQL + Supabase (RLS, `SECURITY DEFINER`, triggers, Realtime), MongoDB Atlas (Mongoose), Convex, Dexie.js (IndexedDB), `node:sqlite` + AES-256-GCM, JWT (`HS256` / `ES256` JWKS), `helmet`, NoSQL sanitization, IA `AuditLog`s |
| **AI, ML & Audio/Graphics** | Google Gemini (`@google/genai` Interactions API), `scikit-learn` / `pandas` / `numpy` (PCA, K-Means), CPU ONNX (`whisper-small` + `nllb-200`), `kuromoji`, HTML5 `<canvas>` BFS segmentation, Anime.js |
| **OS, Networking & Hardware** | Fedora Linux (daily driver, Bash CLI), Ubuntu Server `26.04.1 LTS` (LVM, `openssh-server`), Cisco Packet Tracer (VLANs, DHCP, static routing, DNS/HTTP), C# .NET 4 (Win11 WASAPI Process Loopback), PC assembly & DDR3 diagnostics, RJ45 termination |
| **Testing & Tooling** | Vitest + React Testing Library + `fake-indexeddb`, `node:test`, `bun test`, `pytest`, `oxlint`, `selene` / `StyLua` / Rojo, Git & GitHub, Blender 4.2 |

---

### Certifications & Roadmap

- **Current Strategy (Networking-First):** Prioritizing **Cisco CCNA (200-301 v2.0)**, **Fedora Linux CLI / Python systems scripting**, and **bare-metal homelab (`homelab1`)** mastery before **AWS Cloud** and **CompTIA Security+**.

<details>
<summary><b>🗺️ Expand 2026–2028 Cloud Security & Network Engineering Roadmap</b></summary>
<br/>

| Phase | Domain | Planned Deliverables & Milestones |
| :--- | :--- | :--- |
| **Phase 1 (Now – Mid 2027 · 3rd Year)** | **CCNA, Linux & CLI Tooling** | Study **CCNA 200-301 v2.0** (Jeremy's IT Lab + Anki + Packet Tracer), ship **Computer Shop LAN** & a zero-AI **Python/Bash Networking CLI**, keep daily Fedora CLI habits, and align BSCS-ML thesis with security/networking |
| **Phase 2 (Mid – Late 2027 · 4th Year T1)** | **Certification & Security Homelab** | Pass **CCNA 200-301 v2.0**; expand `homelab1` into a virtualized **Proxmox VE + OPNsense/pfSense + Docker + Wazuh SIEM** homelab documented publicly on GitHub |
| **Phase 3 (Early 2028 · 4th Year T2–T3)** | **AWS Core & OJT Internship** | Complete **AWS Cloud Practitioner** fundamentals (VPC, IAM, EC2, S3) and target **Cybersecurity (Trend Micro)** / **NOC & Network Engineer** OJT internships |
| **Phase 4 (Mid 2028+ · Post-OJT)** | **Cloud Security & Automation** | Pursue **CompTIA Security+** and **AWS Solutions Architect – Associate**, **Terraform / Ansible** IaC, and security tooling in **Python / Go** |

</details>
