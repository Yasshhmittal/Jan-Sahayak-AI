<div align="center">

# 🇮🇳 AI-Powered Public Access Infrastructure for Bharat

### ✨ Offline-First Local Language AI Scheme & Skill Navigator ✨

[![Version](https://img.shields.io/badge/Version-2.0-FF9933?style=for-the-badge)](.) [![Status](https://img.shields.io/badge/Status-Active-10B981?style=for-the-badge)](.) [![License](https://img.shields.io/badge/Made_For-Bharat-138808?style=for-the-badge)](.)

**Helping 800M+ Indians access government schemes through voice-first AI**

</div>

---

## 🚀 Executive Summary

India has **700+ government schemes** designed to uplift its citizens — yet **millions never receive their entitled benefits.** The gap isn't policy — it's **access, awareness, and exploitation.**

Current systems fail because they assume digital literacy, internet access, and English proficiency. A farmer in rural Bihar shouldn't need to navigate 15 government websites to discover he qualifies for PM-KISAN, crop insurance, *and* a subsidized housing loan — all at once.

**Jan Sahayak AI** is a voice-first, multilingual, offline-capable AI assistant that transforms scheme discovery from a weeks-long bureaucratic ordeal into a **10-minute voice conversation.** It doesn't just recommend schemes — it **scores eligibility (0–100%), detects missing documents with remediation steps, auto-fills government forms, and protects users from fraud** — all while working without internet connectivity.

> [!IMPORTANT]
> **This is not an information tool. It's an intelligent, actionable, self-improving public access infrastructure.**

---

## 👤 Meet Ramesh — A Real User Story

```
╔══════════════════════════════════════════════════════════════════════════════╗
║   👤 RAMESH KUMAR                                                          ║
║   Age: 19  │  Education: 12th Pass  │  Location: Village, UP              ║
║   Family Income: ₹2,00,000/year     │  Goal: Learn a skill & earn         ║
╠══════════════════════════════════════════════════════════════════════════════╣
║                                                                            ║
║   ❌ WITHOUT THIS SYSTEM               ✅ WITH JAN SAHAYAK AI              ║
║   ─────────────────────────            ─────────────────────────           ║
║   • 5 office visits                    • 1 voice session (10 min)         ║
║   • 15 days of confusion              • Instant 92% eligibility score     ║
║   • Paid ₹2,000 to fake agent         • Zero fees, zero exploitation     ║
║   • Enrolled in wrong scheme           • 4 matching schemes ranked        ║
║   • Never got certificate              • Pre-filled PDF downloaded        ║
║                                                                            ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

> *"Main 12th pass hoon, 19 saal ka, gaon mein rehta hoon, koi skill training hai kya?"*
> — Ramesh speaks. AI understands. Life changes. 🎤

---

## 💡 Six Core Capabilities

| # | Capability | What It Does |
|---|-----------|--------------|
| 🎯 | **Eligibility Score Engine (0–100%)** | Dynamic weighted scoring per scheme |
| 📄 | **Document Gap Detection** | Missing docs + how/where to get them |
| 📝 | **Voice → Form → PDF Auto Fill** | Speak → extract → fill → download |
| 🛡️ | **Trust & Fraud Protection** | Verified badges, fraud alerts, ratings |
| 📴 | **Offline-First Architecture** | Works without internet, smart sync |
| 📊 | **Impact Dashboard** | Analytics for NGOs & policy officers |

---

## 🏗️ System Architecture — Complete 8-Layer Design

> [!TIP]
> 📎 Open [`architecture-diagram.html`](file:///d:/AI%20Bharat%20Hackathon/docs/architecture-diagram.html) in a browser for the **interactive animated version** with live demo simulation.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  ╔═══════════════════════════════════════════════════════════════════════╗   │
│  ║  LAYER 1  📱 USER ACCESS LAYER                                      ║   │
│  ║                                                                      ║   │
│  ║  ┌──────────┐ ┌──────┐ ┌──────────┐ ┌───────────┐ ┌──────────────┐  ║   │
│  ║  │ Android  │ │ PWA  │ │ IVR/Call │ │ CSC/NGO   │ │ Admin Panel  │  ║   │
│  ║  │ App      │ │      │ │ Access   │ │ Dashboard │ │              │  ║   │
│  ║  └────┬─────┘ └──┬───┘ └────┬─────┘ └─────┬─────┘ └──────┬───────┘  ║   │
│  ║       └──────────┴──────────┴──────────────┴──────────────┘          ║   │
│  ║            🎤 Voice-First │ 🌐 Hindi + Regional │ 📴 Offline        ║   │
│  ╚══════════════════════════════╤════════════════════════════════════════╝   │
│                                 │                                           │
│                                 ▼                                           │
│  ╔══════════════════════════════════════════════════════════════════════╗    │
│  ║  LAYER 2  🧠 AI INTERACTION PIPELINE                                ║    │
│  ║                                                                      ║    │
│  ║  🎤 Voice ──▶ [STT] ──▶ [NLU] ──▶ [Conv Mgr] ──▶ [Resp] ──▶ 🔊   ║    │
│  ║                          │                                           ║    │
│  ║                Extract: Age│Education│Income│Location│Gender         ║    │
│  ╚══════════════════════════════╤═══════════════════════════════════════╝    │
│                                 │                                           │
│                                 ▼                                           │
│  ╔══════════════════════════════════════════════════════════════════════╗    │
│  ║  LAYER 3  ⚙️ INTELLIGENCE LAYER (CORE AI ENGINE)                    ║    │
│  ║                                                                      ║    │
│  ║  ┌────────────────┐  ┌─────────────────┐  ┌────────────────────┐    ║    │
│  ║  │ 🎯 Eligibility │  │ 📄 Document Gap │  │ 💡 Scheme          │    ║    │
│  ║  │ Score Engine    │  │ Detection       │  │ Recommender        │    ║    │
│  ║  │ (0-100%)       │  │ + Remediation   │  │ (AI + Rules)       │    ║    │
│  ║  └────────────────┘  └─────────────────┘  └────────────────────┘    ║    │
│  ║                                                                      ║    │
│  ║  ┌────────────────┐  ┌─────────────────┐  ┌────────────────────┐    ║    │
│  ║  │ 📝 Auto Form   │  │ 📤 PDF/WhatsApp │  │ 🛡️ Fraud & Trust  │    ║    │
│  ║  │ Fill Generator │  │ Summary Builder │  │ Verification       │    ║    │
│  ║  └────────────────┘  └─────────────────┘  └────────────────────┘    ║    │
│  ║                                                                      ║    │
│  ║  ⚡ Powered by: NLP │ RAG │ Rule Engine │ ML Classification         ║    │
│  ╚══════════════════════════════╤═══════════════════════════════════════╝    │
│                                 │                                           │
│                                 ▼                                           │
│  ╔══════════════════════════════════════════════════════════════════════╗    │
│  ║  LAYER 4  💾 DATA LAYER                                             ║    │
│  ║                                                                      ║    │
│  ║  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐  ║    │
│  ║  │ 🏛️ Gov   │ │ 🎓 Skill │ │ 🏦 MSME  │ │ 👤 User  │ │ 📋 Docs  │  ║    │
│  ║  │ Schemes  │ │ Programs │ │ Loans    │ │ Profiles │ │ Require  │  ║    │
│  ║  └──────────┘ └──────────┘ └──────────┘ └──────────┘ └──────────┘  ║    │
│  ║                                                                      ║    │
│  ║          ┌─────────────────────────────────────────┐                 ║    │
│  ║          │  📴 OFFLINE CACHE  ◄════►  ☁️ CLOUD DB  │                 ║    │
│  ║          │     (~2MB local)      Sync when online  │                 ║    │
│  ║          └─────────────────────────────────────────┘                 ║    │
│  ╚══════════════════════════════╤═══════════════════════════════════════╝    │
│                                 │                                           │
│                    ┌────────────┴────────────┐                              │
│                    ▼                         ▼                              │
│  ╔═════════════════════════╗  ╔═════════════════════════════╗               │
│  ║ LAYER 5  🤝 COMMUNITY   ║  ║ LAYER 6  📊 IMPACT          ║               │
│  ║                         ║  ║ DASHBOARD                    ║               │
│  ║ • Volunteer Portal      ║  ║                              ║               │
│  ║ • Scheme Verification   ║  ║ • Demand Trends              ║               │
│  ║ • Ratings & Reviews     ║  ║ • Missing Docs Analysis      ║               │
│  ║ • Ground-level Feed     ║  ║ • Regional Heatmap           ║               │
│  ║                         ║  ║ • Beneficiary Insights       ║               │
│  ║ Updates→Validate→DB     ║  ║                              ║               │
│  ╚═════════════════════════╝  ║ For NGOs & Officers          ║               │
│                                ╚═════════════════════════════╝               │
│                                 │                                           │
│                                 ▼                                           │
│  ╔══════════════════════════════════════════════════════════════════════╗    │
│  ║  LAYER 7  🔧 INFRASTRUCTURE                                         ║    │
│  ║                                                                      ║    │
│  ║  ☁️ Cloud (AWS/Azure) │ 🔌 API Gateway │ 🔐 Auth (Aadhaar eKYC)    ║    │
│  ║  🗄️ Secure Storage   │ ⚡ Microservices │ 🔄 Sync Engine            ║    │
│  ║                                                                      ║    │
│  ║  ✅ Low bandwidth │ ✅ Offline-first │ ✅ Privacy │ ✅ Scalable      ║    │
│  ╚══════════════════════════════════════════════════════════════════════╝    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 🔬 Core Intelligence Walkthrough

### 🔄 User Flow

```
  🎤 User Speaks Hindi
       │
       ▼
  ┌─────────────┐    ┌─────────────┐    ┌─────────────────────────────┐
  │ Speech-to-  │───▶│ NLU Engine  │───▶│ Extract Profile:            │
  │ Text (STT)  │    │             │    │ Age=19, Edu=12th,           │
  │             │    │             │    │ Location=Rural, Income=₹2L  │
  └─────────────┘    └─────────────┘    └──────────────┬──────────────┘
                                                        │
                              ┌─────────────────────────┘
                              ▼
                   ⚙️ INTELLIGENCE ENGINE
                   (Eligibility → Doc Gap → Form Fill → Output)
                              │
                              ▼
  ┌────────────────┐    ┌──────────────────────────────────────────────┐
  │ 🔊 Text-to-   │◀───│ 📱 Output to User:                          │
  │ Speech (TTS)   │    │ Voice response + Visual cards + PDF download │
  └────────────────┘    └──────────────────────────────────────────────┘
```

### 🎯 Eligibility Scoring (0–100%)

```
  User Profile                    Scheme Criteria (PMKVY)
  ┌────────────────┐              ┌────────────────┐
  │ Age: 19        │─────┐        │ Age: 15-45     │
  │ Edu: 12th Pass │─────┤  MATCH │ Edu: 10th+     │
  │ Income: ₹2L    │─────┼───────▶│ Income: <₹5L   │
  │ Location: Rural│─────┤        │ Location: All  │
  │ Gender: Male   │─────┘        └────────┬───────┘
  └────────────────┘                       │
                                           ▼
           ┌───────────────────────────────────────────┐
           │        WEIGHTED SCORE CALCULATION          │
           ├───────────────────────────────────────────┤
           │  ✅ Age Match (19 ∈ 15-45)     +25/25     │
           │  ✅ Education (12th ∈ 10th+)   +25/25     │
           │  ✅ Income (₹2L ≤ ₹5L)        +20/20     │
           │  ✅ Rural Priority             +15/15     │
           │  ❌ Missing Bank Account        -8/15     │
           ├───────────────────────────────────────────┤
           │         FINAL SCORE: 92/100  🟢           │
           └───────────────────────────────────────────┘

  🟢 PMKVY            ████████████████████████████████░░  92%
  🟢 DDU-GKY          ██████████████████████████████░░░░  88%
  🟡 Mudra Loan       ████████████████████████░░░░░░░░░░  75%
  🟡 Natl Scholarship ██████████████████████░░░░░░░░░░░░  68%
  🔴 Startup India    ██████████░░░░░░░░░░░░░░░░░░░░░░░░  32%
```

### 📄 Document Gap Detection

```
  Required Documents          User Has?     Status
  ─────────────────────────   ──────────    ──────
  ✅ Aadhaar Card              Yes          READY
  ✅ Passport Photo            Yes          READY
  ⚠️ Income Certificate       No           MISSING
  ⚠️ Bank Account (Linked)    No           MISSING
  ✅ Education Certificate     Yes          READY
  ⚠️ Address Proof            No           MISSING

  Document Readiness: ████████████░░░░░░░░  50% (3/6)
```

**⚠️ Remediation for Missing Documents:**

| # | Document | Where | How | Time | Cost |
|---|----------|-------|-----|------|------|
| 1 | Income Certificate | Tehsildar / SDM / CSC | State e-district portal or office visit | 7–21 days | ₹10–50 |
| 2 | Bank Account (Aadhaar Linked) | Nearest bank branch | Visit with Aadhaar + 1 photo (Jan Dhan) | Same day–3 days | FREE |
| 3 | Address Proof | Use existing Aadhaar | Aadhaar / Voter ID / Ration Card | Immediate | Free |

### 📝 Voice → Form → PDF

```
  🎤 USER SPEAKS                📋 FORM AUTO-FILLED           📄 PDF READY
  ─────────────                 ───────────────────            ──────────

  "Main Ramesh,           ┌─────────────────────────┐    ┌─────────────┐
   19 saal,               │ Name: Ramesh Kumar      │    │  📄 Download │
   12th pass,       ──▶   │ Age: 19                 │──▶ │     PDF      │
   gaon se,               │ Education: 12th Pass    │    │             │
   2 lakh income"         │ Location: Rural, UP     │    │  📤 Share on │
                          │ Income: ₹2,00,000       │    │   WhatsApp   │
                          │ Scheme: PMKVY           │    │             │
                          │ Status: 92% Eligible    │    └─────────────┘
                          └─────────────────────────┘
```

---

## 🛡️ Trust & Fraud Protection Layer

| Feature | Description |
|---------|-------------|
| ✅ **Verified Scheme Badges** | Official government confirmation, data source validated |
| ⭐ **Community Ratings** | Real beneficiary experiences, star ratings + text reviews |
| 🚨 **Fraud Alerts** | Known scam patterns detected, warning before user proceeds |
| 📢 **Report Fraud** | Community-powered scam reporting, admin review → DB update |

> ⚠️ **Real Problem:** Fake agents charge ₹2,000–₹5,000 for FREE schemes like PMKVY and Mudra Loans. Our trust layer stops this exploitation.

---

## 🔁 Self-Improving Feedback Loop

```
            ┌──────────────────────────────────────┐
            │                                      │
            ▼                                      │
   ┌─────────────────┐                             │
   │  📊 User Outcome │                             │
   │  (Applied?       │                             │
   │   Received?)     │                             │
   └────────┬────────┘                             │
            │                                      │
            ▼                                      │
   ┌─────────────────┐                             │
   │  🧠 Feedback     │  ◀── Collects success/      │
   │  Engine          │      failure data            │
   └────────┬────────┘                             │
            │                                      │
            ▼                                      │
   ┌─────────────────┐                             │
   │  ⚖️ Weight       │  ◀── Updates scoring         │
   │  Adjustment      │      parameters              │
   └────────┬────────┘                             │
            │                                      │
            ▼                                      │
   ┌─────────────────┐                             │
   │  🎯 Improved     │─────────────────────────────┘
   │  Eligibility     │     Continuously better
   │  Scores          │
   └─────────────────┘
```

> [!NOTE]
> The AI learns from real outcomes to improve scoring accuracy over time. Scheme data stays current via an **auto-scraper + diff engine + admin validation** pipeline — no manual intervention needed.

---

## 🔒 Privacy & Data Protection

- 🔐 **AES-256 Encrypted Storage** — all user data encrypted at rest and in transit
- 🛡️ **Role-Based Access Control (RBAC)** — strict access policies per user type
- 📊 **Anonymized Analytics** — aggregate insights only, no PII exposed
- ✅ **Aadhaar NEVER stored** — real-time verification only
- ✅ **GDPR + IT Act compliant** — zero-knowledge design

---

## 📴 Offline-First Strategy

```
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  📱 ON-DEVICE (Always Available)      ☁️ CLOUD (When Online)       │
│  ──────────────────────────────       ─────────────────────        │
│                                                                     │
│  ✅ Whisper-tiny STT (~75MB)          🔄 Full Whisper model        │
│  ✅ Rule-based NLU engine             🔄 Advanced RAG engine       │
│  ✅ Top 100 schemes (~2MB)            🔄 Full 700+ schemes         │
│  ✅ Document requirements             🔄 Community feedback         │
│  ✅ Last 50 cached responses          🔄 Analytics upload           │
│                                                                     │
│              ◄══════════════════════════►                           │
│                  🔄 Smart Delta Sync                                │
│                  (Every 24h when online)                             │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

> [!TIP]
> Not "fully offline" (impractical) — instead, **smart offline with intelligent sync.** This is technically thoughtful and realistic.

---

## 🛠️ Technology Stack

| Layer | Technology | Why This Choice |
|-------|-----------|-----------------| 
| **Frontend** | React + Vite (PWA) | Fast, installable, offline-capable |
| **Mobile** | React Native / Capacitor | Single codebase, Android-first |
| **STT** | Web Speech API + Whisper | On-device + cloud fallback |
| **NLU** | Custom rules + spaCy | Lightweight, Hindi-capable |
| **AI/ML** | RAG (LangChain + FAISS) | Accurate, source-grounded |
| **Backend** | Node.js + Express | Fast, lightweight microservices |
| **Database** | PostgreSQL + Redis | Relational + fast cache |
| **Offline DB** | IndexedDB / SQLite | On-device structured storage |
| **PDF Gen** | jsPDF | Client-side PDF generation |
| **Cloud** | AWS / Azure | Scalable, India regions available |
| **Auth** | Aadhaar eKYC / OTP | India-native authentication |
| **Analytics** | Recharts + custom | Real-time dashboard |

---

## 📈 Scalability Strategy

| Dimension | Approach |
|-----------|---------|
| **Users** | Microservices + auto-scaling containers |
| **Schemes** | Pluggable database — add state schemes via config |
| **Languages** | Modular STT/TTS — add languages without code changes |
| **Geography** | Multi-region cloud deployment |
| **Countries** | Adaptable framework — applicable beyond India |

---

## ⚠️ Risks & Mitigation

| Risk | Severity | Mitigation |
|------|----------|-----------|
| STT accuracy in noisy environments | Medium | Noise cancellation + text input fallback |
| Scheme data becomes outdated | High | Auto scraper + community verification loop |
| Users distrust AI recommendations | Medium | Explainable scoring + verified badges |
| Privacy concerns with Aadhaar | High | Never store Aadhaar — real-time verify only |
| Low adoption in rural areas | High | CSC/NGO operator mode + IVR phone access |
| Fake community feedback | Medium | Admin validation queue before DB update |
| No internet for long periods | High | 2MB offline cache covers 80% use cases |

---

## 🌍 Projected Impact (Year 1)

- 🧑‍🤝‍🧑 **10 Lakh+** Users Reached
- 🎯 **50 Lakh+** Schemes Matched
- 📄 **1 Crore+** Documents Identified
- 🚨 **10,000+** Fraud Alerts Triggered
- 🌐 **8+** Languages Supported
- 📴 **40%** Offline Queries
- 💰 **₹50 Crore+** Agent Fees Saved

---

## 🏆 Why This Wins

| Others ❌ | Our System ✅ |
|-----------|---------------|
| Static scheme lists | Dynamic 0–100% Eligibility |
| "Here are your documents" | "You're missing X — here's how" |
| Text-only, English-only | Voice-first, 8+ languages |
| Online-only | Offline-first + smart sync |
| No fraud protection | Trust layer + verified badges |
| Individual tool only | Individual + Policy Dashboard |
| Black-box AI | Explainable scoring |
| Static data | Self-improving via feedback |

> [!IMPORTANT]
> **This is not just a tool. It's a public access infrastructure — for individuals AND governance.**

---

<div align="center">

### Built with ❤️ for Bharat

*Jan Sahayak AI — Because every citizen deserves access to their rights.*

**AI Bharat Hackathon 2026**

</div>
